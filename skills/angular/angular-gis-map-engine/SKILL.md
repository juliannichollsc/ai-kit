---
name: angular-gis-map-engine
description: >
  Abstract GIS map engine pattern for Angular: InjectionToken-based provider swapping
  between Leaflet and Google Maps, drawing mode management (primary polygon vs
  subtraction overlays), GeoJSON coordinate normalization, bounds fitting, reactive
  polygon change streams, and lazy-loading the Google Maps JS API. Use when implementing
  map features, adding drawing tools, switching map providers, handling GeoJSON polygons,
  or integrating territory/area selection into an Angular app.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Angular GIS Map Engine Pattern

## Why an Abstract Engine

Tying component templates directly to Leaflet or Google Maps creates a hard vendor dependency. When the provider needs to change (licensing, features, mobile support), every component that touches the map must change too.

The engine pattern solves this by defining a shared contract (an interface) and providing the concrete implementation through Angular's DI system. Components interact only with the interface — swapping providers is a one-line change in `app.config.ts`.

---

## Engine Interface

Define the full contract that all implementations must fulfill:

```typescript
// models/gis/map-engine.interface.ts
export interface MapEngine {
  // Reactive streams — components subscribe to get polygon updates
  polygonChanges$:     Observable<GeoJsonPolygon | null>;
  subtractionPolygons$: Observable<GeoJsonPolygon[]>;

  // Lifecycle
  initializeMap(containerId: string, options?: MapInitOptions): void;
  destroyMap(): void;
  triggerResize(): void;

  // Tile / style
  setTileLayer(providerKey: string): void;

  // Drawing
  enableDrawing(): void;
  setDrawingMode(mode: 'main' | 'subtraction'): void;

  // Polygon management
  getDrawnPolygon(): GeoJsonPolygon | null;
  setPolygon(polygon: GeoJsonPolygon): void;
  addSubtractionPolygon(polygon: GeoJsonPolygon): void;
  removeSubtractionPolygonAtIndex(index: number): void;

  // Viewport
  centerMapOnCoordinates(coords: [number, number], zoom?: number): void;
  fitBoundsToPolygon(polygon: GeoJsonPolygon): void;

  // Optional: provider-specific extensions
  bindPlacesAutocomplete?(inputEl: HTMLInputElement, callback: (place: Place) => void): () => void;
}
```

Keep the interface minimal — only what components actually need. Optional methods (marked with `?`) allow one provider to offer extra capabilities without forcing the other to implement stubs.

---

## Injection Token

```typescript
// core/tokens/map-engine.token.ts
import { InjectionToken } from '@angular/core';
import { MapEngine } from '../models/gis/map-engine.interface';

export const MAP_ENGINE = new InjectionToken<MapEngine>('MAP_ENGINE');
```

Register in `app.config.ts`:

```typescript
import { LeafletMapEngine } from './core/services/gis/leaflet-map.engine';

export const appConfig: ApplicationConfig = {
  providers: [
    // Swap useClass here to change the entire app's map provider
    { provide: MAP_ENGINE, useClass: LeafletMapEngine },
  ],
};
```

Inject in components:

```typescript
@Component({ standalone: true })
export class TerritoryMapComponent implements OnDestroy {
  private engine = inject(MAP_ENGINE);

  ngAfterViewInit() {
    this.engine.initializeMap('map-container', { zoom: 10 });
    this.engine.enableDrawing();
  }

  ngOnDestroy() {
    this.engine.destroyMap();
  }
}
```

---

## Leaflet Implementation

Key patterns for the Leaflet engine:

### Initialization

```typescript
@Injectable()
export class LeafletMapEngine implements MapEngine {
  private map: L.Map | null = null;
  private drawControl: L.Control.Draw | null = null;
  private mainLayer: L.Polygon | null = null;
  private subtractionLayers: L.Polygon[] = [];
  private drawListeners: Array<() => void> = []; // for cleanup

  private polygonSubject      = new BehaviorSubject<GeoJsonPolygon | null>(null);
  private subtractionSubject  = new BehaviorSubject<GeoJsonPolygon[]>([]);

  readonly polygonChanges$     = this.polygonSubject.asObservable();
  readonly subtractionPolygons$ = this.subtractionSubject.asObservable();

  initializeMap(containerId: string, options?: MapInitOptions): void {
    this.map = L.map(containerId, {
      center: options?.center ?? [0, 0],
      zoom:   options?.zoom ?? 5,
    });

    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
      attribution: '© OpenStreetMap contributors',
    }).addTo(this.map);
  }
}
```

### Drawing Modes

Use a mode flag to determine what happens when the user finishes drawing:

```typescript
private drawingMode: 'main' | 'subtraction' = 'main';

setDrawingMode(mode: 'main' | 'subtraction'): void {
  this.drawingMode = mode;
}

enableDrawing(): void {
  const drawnItems = new L.FeatureGroup().addTo(this.map!);

  this.drawControl = new L.Control.Draw({
    draw: { polygon: true, polyline: false, circle: false, marker: false, rectangle: false },
    edit: { featureGroup: drawnItems },
  });
  this.map!.addControl(this.drawControl);

  // Register listener and track it for cleanup
  const handler = (event: L.DrawEvents.Created) => this.onDrawCreated(event);
  this.map!.on(L.Draw.Event.CREATED, handler);
  this.drawListeners.push(() => this.map?.off(L.Draw.Event.CREATED, handler));
}

private onDrawCreated(event: L.DrawEvents.Created): void {
  const layer = event.layer as L.Polygon;

  if (this.drawingMode === 'main') {
    // Replace the main polygon
    if (this.mainLayer) this.map!.removeLayer(this.mainLayer);
    this.mainLayer = layer.addTo(this.map!);
    this.polygonSubject.next(this.layerToGeoJson(layer));

  } else {
    // Accumulate subtraction overlays
    const styled = layer.setStyle({ color: '#e74c3c', fillOpacity: 0.3 });
    styled.addTo(this.map!);
    this.subtractionLayers.push(styled);
    this.subtractionSubject.next(this.subtractionLayers.map(l => this.layerToGeoJson(l)));
  }
}
```

### GeoJSON Coordinate Handling

GeoJSON uses `[longitude, latitude]`. Leaflet uses `[latitude, longitude]`. Always convert explicitly:

```typescript
// Leaflet LatLng → GeoJSON [lng, lat]
private layerToGeoJson(layer: L.Polygon): GeoJsonPolygon {
  const latLngs = layer.getLatLngs()[0] as L.LatLng[];
  const coords  = latLngs.map(ll => [ll.lng, ll.lat] as [number, number]);
  // Close the ring: first point === last point
  if (coords[0].join() !== coords[coords.length - 1].join()) {
    coords.push(coords[0]);
  }
  return {
    type: 'Polygon',
    coordinates: [coords],
  };
}

// GeoJSON [lng, lat] → Leaflet [lat, lng]
private geoJsonToLatLngs(polygon: GeoJsonPolygon): L.LatLngExpression[] {
  return polygon.coordinates[0].map(([lng, lat]) => [lat, lng]);
}
```

Always close GeoJSON rings (first coordinate === last coordinate). Turf.js and most GIS backends require this.

### Bounds Fitting

```typescript
fitBoundsToPolygon(polygon: GeoJsonPolygon): void {
  const latLngs = this.geoJsonToLatLngs(polygon);
  const bounds  = L.latLngBounds(latLngs as L.LatLng[]);
  this.map!.fitBounds(bounds, { padding: [24, 24], maxZoom: 17 });
}
```

### Cleanup

Track all event listeners in an array and remove them all on destroy:

```typescript
destroyMap(): void {
  this.drawListeners.forEach(off => off());
  this.drawListeners = [];

  this.drawControl?.remove();
  this.map?.remove();
  this.map = null;
}
```

---

## Google Maps Implementation

For Google Maps, lazy-load the JS API using the official loader to avoid blocking the app bootstrap:

```typescript
import { Loader } from '@googlemaps/js-api-loader';

@Injectable()
export class GoogleMapEngine implements MapEngine {
  private apiKey = inject(GOOGLE_MAPS_API_KEY);
  private loader = new Loader({ apiKey: this.apiKey, libraries: ['drawing', 'places'] });
  private map: google.maps.Map | null = null;

  async initializeMap(containerId: string, options?: MapInitOptions): Promise<void> {
    await this.loader.load();

    const el = document.getElementById(containerId)!;
    this.map = new google.maps.Map(el, {
      center: { lat: options?.center?.[0] ?? 0, lng: options?.center?.[1] ?? 0 },
      zoom:   options?.zoom ?? 5,
    });
  }
}
```

Inject the API key via an injection token to keep it out of the implementation code:

```typescript
export const GOOGLE_MAPS_API_KEY = new InjectionToken<string>('GOOGLE_MAPS_API_KEY');

// app.config.ts
{ provide: GOOGLE_MAPS_API_KEY, useValue: environment.GOOGLE_MAPS_API_KEY ?? '' }
```

---

## Multiple Tile Providers

Define tile providers as a constant map and let the engine switch at runtime:

```typescript
export const MAP_TILE_PROVIDERS: Record<string, string> = {
  openstreetmap: 'https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',
  satellite:     'https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}',
  topo:          'https://{s}.tile.opentopomap.org/{z}/{x}/{y}.png',
};

setTileLayer(providerKey: string): void {
  if (this.tileLayer) this.map!.removeLayer(this.tileLayer);
  const url = MAP_TILE_PROVIDERS[providerKey] ?? MAP_TILE_PROVIDERS['openstreetmap'];
  this.tileLayer = L.tileLayer(url).addTo(this.map!);
}
```

---

## Integrating Turf.js for Spatial Operations

For area calculations, intersection checks, and polygon simplification, use `@turf/turf`:

```typescript
import * as turf from '@turf/turf';

// Calculate polygon area in square kilometers
getPolygonAreaKm2(polygon: GeoJsonPolygon): number {
  const feature = turf.polygon(polygon.coordinates);
  return turf.area(feature) / 1_000_000;
}

// Check if a point is inside a polygon
isPointInPolygon(point: [number, number], polygon: GeoJsonPolygon): boolean {
  const pt  = turf.point(point);
  const poly = turf.polygon(polygon.coordinates);
  return turf.booleanPointInPolygon(pt, poly);
}
```

Keep Turf calls in the engine service or a dedicated `GisUtilsService` — never in components.

---

## Checklist: Adding a New Map Provider

1. Implement `MapEngine` interface — all required methods must be present
2. Handle the `initializeMap` / `destroyMap` lifecycle pair
3. Normalize coordinates to/from GeoJSON in both directions
4. Close GeoJSON rings (first === last point)
5. Track and remove all event listeners in `destroyMap()`
6. Register the new class via `{ provide: MAP_ENGINE, useClass: NewEngine }` in `app.config.ts`
7. If the provider requires an API key, create a new `InjectionToken` and provide it from environment config
