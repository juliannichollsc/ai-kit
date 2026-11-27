---
name: angular-canvas-data-visualization
description: >
  Canvas and data visualization patterns in Angular: raw HTML5 Canvas API with
  ngZone.runOutsideAngular for animation loops, requestAnimationFrame lifecycle
  management and cleanup, responsive Chart.js integration via ng2-charts with
  CDK BreakpointObserver, deep option merging without mutating originals,
  and D3.js tree/hierarchy rendering as an injectable service wrapper.
  Use when implementing canvas animations, particle systems, responsive bar/line/pie
  charts, org-chart or tree visualizations, or any canvas-based rendering in Angular.
  Apply when working with Chart.js, ng2-charts, D3, or the HTML5 Canvas API.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Angular Canvas & Data Visualization

## Part 1: Raw HTML5 Canvas API

### The ngZone Problem

`requestAnimationFrame` fires outside Angular's change detection cycle. If you run it inside the zone, Angular runs change detection on every frame (60fps) — a serious performance problem.

Always run animation loops outside Angular's zone:

```typescript
@Component({ standalone: true, template: `<canvas id="my-canvas"></canvas>` })
export class AnimatedCanvasComponent implements AfterViewInit, OnDestroy {
  private ngZone        = inject(NgZone);
  private animFrameId: number | null = null;
  private resizeHandler: (() => void) | null = null;

  ngAfterViewInit(): void {
    const canvas = document.getElementById('my-canvas') as HTMLCanvasElement;
    if (!canvas) return;
    const ctx = canvas.getContext('2d');
    if (!ctx) return;

    const resize = () => {
      canvas.width  = window.innerWidth;
      canvas.height = window.innerHeight;
    };
    resize();
    this.resizeHandler = resize;
    window.addEventListener('resize', resize);

    // Run animation entirely outside Angular — no change detection on each frame
    this.ngZone.runOutsideAngular(() => {
      const tick = () => {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        this.draw(ctx, canvas);
        this.animFrameId = requestAnimationFrame(tick);
      };
      this.animFrameId = requestAnimationFrame(tick);
    });
  }

  ngOnDestroy(): void {
    if (this.animFrameId !== null) {
      cancelAnimationFrame(this.animFrameId);
      this.animFrameId = null;
    }
    if (this.resizeHandler) {
      window.removeEventListener('resize', this.resizeHandler);
      this.resizeHandler = null;
    }
  }

  private draw(ctx: CanvasRenderingContext2D, canvas: HTMLCanvasElement): void {
    // Your per-frame drawing logic here
  }
}
```

If you need to push a result back into Angular (e.g., update a signal after a frame), use `this.ngZone.run(() => { ... })` for that specific update only.

---

### Particle System Pattern

A self-contained particle system demonstrates the full pattern:

```typescript
interface Particle {
  x: number; y: number;
  radius: number;
  color: string;
  speedX: number; speedY: number;
}

private initParticles(canvas: HTMLCanvasElement): Particle[] {
  return Array.from({ length: 80 }, () => ({
    x:      Math.random() * canvas.width,
    y:      Math.random() * canvas.height,
    radius: Math.random() * 3 + 0.5,
    color:  'rgba(255, 255, 255, 0.8)',
    speedX: (Math.random() - 0.5) * 2,
    speedY: (Math.random() - 0.5) * 2,
  }));
}

private drawParticles(ctx: CanvasRenderingContext2D, canvas: HTMLCanvasElement, particles: Particle[]): void {
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  for (const p of particles) {
    ctx.beginPath();
    ctx.arc(p.x, p.y, p.radius, 0, Math.PI * 2);
    ctx.fillStyle = p.color;
    ctx.fill();

    p.x += p.speedX;
    p.y += p.speedY;

    // Bounce off edges
    if (p.x < 0 || p.x > canvas.width)  p.speedX *= -1;
    if (p.y < 0 || p.y > canvas.height) p.speedY *= -1;
  }
}
```

---

## Part 2: Chart.js with ng2-charts

### Setup

Register Chart.js modules once at the component or app level:

```typescript
import { Chart, registerables } from 'chart.js';
Chart.register(...registerables);
```

Use `BaseChartDirective` from `ng2-charts` in standalone components:

```typescript
@Component({
  standalone: true,
  imports: [BaseChartDirective],
  template: `
    <canvas
      baseChart
      [data]="chartData"
      [options]="chartOptions"
      [type]="chartType"
    ></canvas>
  `,
})
export class SalesChartComponent {
  @ViewChild(BaseChartDirective) chart?: BaseChartDirective;
  chartType: ChartType = 'bar';
  chartData: ChartData<'bar'> = { labels: [], datasets: [] };
  chartOptions: ChartConfiguration<'bar'>['options'] = { responsive: true };
}
```

To force a chart re-render after data changes: `this.chart?.update()`.

---

### Responsive Chart Service

Use CDK `BreakpointObserver` to adapt chart orientation and font sizes across screen sizes without duplicating chart logic in components:

```typescript
@Injectable({ providedIn: 'root' })
export class ResponsiveChartService {
  private breakpoints = inject(BreakpointObserver);

  configure<T>(
    data: ChartDataset[],
    baseOptions: ChartConfiguration<'bar'>['options'],
    config?: ResponsiveConfig,
  ): Observable<{ isMobile: boolean; chartOptions: typeof baseOptions; chartData: ChartData<'bar'> }> {
    return this.breakpoints.observe([Breakpoints.Handset]).pipe(
      map(result => {
        const isMobile = result.matches;
        const chartOptions = this.buildOptions(baseOptions, data, isMobile, config);
        return { isMobile, chartOptions, chartData: this.buildData(data) };
      }),
    );
  }
}
```

Components subscribe and update chart options reactively:

```typescript
this.responsiveChart.configure(this.rawData, BASE_OPTIONS)
  .pipe(takeUntil(this.destroy$))
  .subscribe(({ chartOptions, chartData }) => {
    this.chartOptions = chartOptions;
    this.chartData    = chartData;
    this.chart?.update();
  });
```

---

### Safe Deep Option Merging

Chart.js options are deeply nested. Mutating `baseOptions` directly causes side effects when the same config object is reused. Always clone before modifying:

```typescript
private buildOptions(
  baseOptions: ChartConfiguration<'bar'>['options'],
  data: ChartDataset[],
  isMobile: boolean,
  config?: ResponsiveConfig,
): ChartConfiguration<'bar'>['options'] {
  // Preserve function references (tooltip callbacks) before JSON clone
  const originalCallbacks = baseOptions?.plugins?.tooltip?.callbacks;

  // Deep clone to avoid mutating the original
  const options = JSON.parse(JSON.stringify(baseOptions)) as ChartConfiguration<'bar'>['options'];

  // Restore function references that JSON.parse drops
  if (originalCallbacks && options?.plugins?.tooltip) {
    options.plugins.tooltip.callbacks = originalCallbacks;
  }

  // Adapt orientation for mobile (horizontal bars)
  if (options) {
    options.indexAxis = isMobile ? 'y' : 'x';
  }

  return options;
}
```

`JSON.parse(JSON.stringify(...))` is fast for plain config objects but drops functions — always restore callback references manually.

---

### Dynamic Y-Axis Max

Compute scale bounds from data to avoid Chart.js's default over-padding:

```typescript
const maxValue = Math.max(...data.map(d => d.value));
const yMax     = Math.ceil((maxValue * 1.2) / 100) * 100; // 20% headroom, round to 100

if (options?.scales?.['y']) {
  options.scales['y'].max = yMax;
}
```

---

### Axis Label Wrapping

Long label strings need manual line breaks for readability — Chart.js accepts string arrays as multi-line labels:

```typescript
function wrapLabel(text: string, maxChars = 8): string | string[] {
  if (text.length <= maxChars) return text;

  const words = text.split(' ');
  if (words.length > 1) {
    const mid = Math.ceil(words.length / 2);
    return [words.slice(0, mid).join(' '), words.slice(mid).join(' ')];
  }

  // Single long word — split at midpoint
  const mid = Math.ceil(text.length / 2);
  return [text.slice(0, mid), text.slice(mid)];
}

// In tick callback
options.scales['x']!.ticks!.callback = (_, index) => {
  const label = labels[index];
  return label ? wrapLabel(label) : '';
};
```

---

## Part 3: D3.js for Tree & Hierarchy Visualization

### Injectable D3 Wrapper

Wrap D3 in a service to enable mocking in tests and avoid direct `import * as d3` in components:

```typescript
// core/services/d3.service.ts
@Injectable({ providedIn: 'root' })
export class D3Service {
  get d3() { return d3; }
}
```

Components inject `D3Service` and access D3 via `this.d3.d3.*`. This also makes the dependency explicit and treeshakeable.

---

### Tree Visualization Pattern

D3 hierarchy trees require careful lifecycle management in Angular:

```typescript
@Component({
  standalone: true,
  template: `<div #treeContainer></div>`,
})
export class HierarchyTreeComponent implements AfterViewInit, OnDestroy, OnChanges {
  @ViewChild('treeContainer', { static: false }) container!: ElementRef<HTMLDivElement>;
  @Input() data!: HierarchyNode;

  private d3svc    = inject(D3Service);
  private cdr      = inject(ChangeDetectorRef);
  private resizeOb!: ResizeObserver;
  private svg: d3.Selection<SVGSVGElement, unknown, null, undefined> | null = null;

  ngAfterViewInit(): void {
    this.render();

    this.resizeOb = new ResizeObserver(() => {
      this.render(); // re-render on container resize
    });
    this.resizeOb.observe(this.container.nativeElement);
  }

  ngOnChanges(changes: SimpleChanges): void {
    if (changes['data'] && this.container) {
      this.render();
    }
  }

  ngOnDestroy(): void {
    this.resizeOb?.disconnect();
    this.svg?.remove();
  }

  private render(): void {
    const d3 = this.d3svc.d3;
    const el = this.container.nativeElement;

    // Clear previous render
    d3.select(el).selectAll('*').remove();

    const width  = el.clientWidth;
    const height = el.clientHeight || 500;

    this.svg = d3.select(el)
      .append('svg')
      .attr('width', width)
      .attr('height', height);

    const root = d3.hierarchy(this.data);
    const treeLayout = d3.tree<HierarchyNode>().size([width - 40, height - 80]);
    treeLayout(root);

    // Draw links
    this.svg.selectAll('.link')
      .data(root.links())
      .enter()
      .append('path')
      .attr('class', 'link')
      .attr('d', d3.linkVertical<d3.HierarchyLink<HierarchyNode>, d3.HierarchyPointNode<HierarchyNode>>()
        .x(n => n.x)
        .y(n => n.y)
      );

    // Draw nodes
    const nodes = this.svg.selectAll('.node')
      .data(root.descendants())
      .enter()
      .append('g')
      .attr('class', 'node')
      .attr('transform', n => `translate(${n.x},${n.y})`);

    nodes.append('circle').attr('r', 20);
    nodes.append('text')
      .attr('dy', '0.35em')
      .attr('text-anchor', 'middle')
      .text(n => n.data.name ?? '');
  }
}
```

Key points:
- Call `d3.select(el).selectAll('*').remove()` before each render to avoid ghost SVG elements.
- Use `ResizeObserver` instead of `window.resize` — it fires on container size changes, not just viewport changes.
- Disconnect `ResizeObserver` in `ngOnDestroy` to prevent memory leaks.

---

## Cleanup Checklist

| Resource | Cleanup mechanism |
|---|---|
| `requestAnimationFrame` | `cancelAnimationFrame(id)` in `ngOnDestroy` |
| `window.addEventListener('resize', handler)` | `window.removeEventListener('resize', handler)` in `ngOnDestroy` |
| D3 `ResizeObserver` | `observer.disconnect()` in `ngOnDestroy` |
| RxJS subscriptions | `takeUntil(this.destroy$)` + `destroy$.next()` in `ngOnDestroy` |
| D3 SVG nodes | `d3.select(el).selectAll('*').remove()` before each re-render |

Missing any of these causes memory leaks and ghost animation loops when the component is destroyed and re-created (e.g., during route navigation).
