---
name: odoo-owl-js
description: >
  Patterns for Odoo 18 OWL (Owl Web Library) components, vanilla JS portal
  customizations, theme switching with CSS variables, user menu extensions,
  portal chatter JS, and multi-step form UX with AJAX submission. Covers:
  OWL component registration, service injection, patch system for extending
  existing components, localStorage persistence, and static asset
  declaration in __manifest__. Use when building any frontend JS/OWL
  component, portal page script, or theme customization in a custom addon.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
  globs: "**/{static,js,owl,xml,scss}*.{js,xml,scss}"
---
# Odoo OWL & Frontend JS

## Quick Reference

| Pattern | Location | When to Use |
|---------|----------|-------------|
| OWL component registration | this file | New OWL UI widget |
| Patch existing component | this file | Extend UserMenu, Navbar, etc. |
| Service injection | this file | Use notification, dialog, rpc services |
| CSS variable theme | this file | Dark/light mode or brand theming |
| localStorage persistence | this file | Persist user UI preference |
| Vanilla JS portal form | `docs/portal-form-js.md` | Multi-step form, file validation, AJAX |
| Static manifest declaration | this file | Register JS/XML/SCSS assets |

## 1. OWL Component (Odoo 18 syntax)

```javascript
/** @odoo-module **/
import { Component, useState, onMounted } from "@odoo/owl";
import { registry } from "@web/core/registry";
import { useService } from "@web/core/utils/hooks";

export class MyWidget extends Component {
    static template = "my_module.MyWidget";
    static props = {
        record: { type: Object },
        readonly: { type: Boolean, optional: true },
    };

    setup() {
        this.notification = useService("notification");
        this.state = useState({ loading: false, value: "" });
        onMounted(() => this._init());
    }

    _init() {
        this.state.value = this.props.record.data.my_field || "";
    }

    async onSave() {
        this.state.loading = true;
        try {
            await this.props.record.save();
            this.notification.add("Saved!", { type: "success" });
        } finally {
            this.state.loading = false;
        }
    }
}

registry.category("fields").add("my_widget", { component: MyWidget });
```

## 2. OWL Template (XML)

```xml
<!-- static/src/xml/my_widget.xml -->
<templates>
  <t t-name="my_module.MyWidget">
    <div class="my-widget">
      <t t-if="state.loading">
        <span class="fa fa-spin fa-spinner"/>
      </t>
      <t t-else="">
        <input t-model="state.value" class="o_input"/>
        <button t-on-click="onSave" class="btn btn-primary">Save</button>
      </t>
    </div>
  </t>
</templates>
```

## 3. Patching an Existing Component (User Menu)

```javascript
/** @odoo-module **/
import { patch } from "@web/core/utils/patch";
import { UserMenu } from "@web/webclient/user_menu/user_menu";

patch(UserMenu.prototype, {
    setup() {
        super.setup(...arguments);
        // Add custom items or services
    },

    getItems() {
        const items = super.getItems(...arguments);
        items.push({
            type: "item",
            id: "my_custom_action",
            description: "My Custom Action",
            callback: () => this._onMyCustomAction(),
            sequence: 99,
        });
        return items;
    },

    _onMyCustomAction() {
        // Handle action
    },
});
```

## 4. CSS Variable Theme Switcher

```javascript
/** @odoo-module **/

const THEMES = {
    light: {
        '--theme-bg-primary': '#ffffff',
        '--theme-text-primary': '#212529',
        '--theme-surface': '#f8f9fa',
        '--theme-accent': '#0d6efd',
    },
    dark: {
        '--theme-bg-primary': '#1a1a2e',
        '--theme-text-primary': '#e0e0e0',
        '--theme-surface': '#16213e',
        '--theme-accent': '#4fc3f7',
    },
};

const STORAGE_KEY = 'odoo_theme_mode';

function applyTheme(mode) {
    const vars = THEMES[mode] || THEMES.light;
    const root = document.documentElement;
    Object.entries(vars).forEach(([k, v]) => root.style.setProperty(k, v));
    document.body.dataset.themeMode = mode;
    localStorage.setItem(STORAGE_KEY, mode);
}

function toggleTheme() {
    const current = localStorage.getItem(STORAGE_KEY) || 'light';
    applyTheme(current === 'light' ? 'dark' : 'light');
}

document.addEventListener('DOMContentLoaded', () => {
    applyTheme(localStorage.getItem(STORAGE_KEY) || 'light');
});

export { applyTheme, toggleTheme };
```

## 5. Static Asset Declaration in __manifest__

```python
# __manifest__.py
'assets': {
    # Backend assets (OWL components, field widgets)
    'web.assets_backend': [
        'my_module/static/src/js/my_widget.js',
        'my_module/static/src/xml/my_widget.xml',
        'my_module/static/src/scss/theme.scss',
    ],
    # Website / portal assets
    'web.assets_frontend': [
        'my_module/static/src/js/portal_form.js',
        'my_module/static/src/scss/portal_form.scss',
    ],
},
```

## Anti-Patterns

| Anti-Pattern | Correct |
|---|---|
| `odoo.define(...)` (legacy) | `/** @odoo-module **/` with ES imports |
| Direct DOM in OWL | Use `useState`, `useRef` |
| `localStorage` without prefix | `odoo_<module>_<setting>` |
| CSS in XML `<style>` tags | SCSS files in assets |
| Patch without `super.setup()` | Always call `super.setup(...arguments)` |

## See Also

- `docs/portal-form-js.md` — multi-step form, file validation, AJAX
- `odoo-website-forms` skill — Python controller for AJAX submit
- `odoo-18` skill: `odoo-18-owl-guide.md` — full OWL reference
