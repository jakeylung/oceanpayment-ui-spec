---
name: oceanpayment-ui-spec
description: "Oceanpayment UI design system and component interaction specifications for admin dashboards (Vue3 / React / vanilla HTML). Enforces design tokens (colors, spacing, typography, shadows, z-index), page layout rules, icon standards (inline SVG), i18n (CN/EN), form/table/button standards, and component interaction behaviors (states, feedback, animation, accessibility). Use when writing frontend code for Oceanpayment projects, reviewing UI-related PRs, or querying Oceanpayment design standards. Trigger terms: Oceanpayment, OP UI, design tokens, page layout spec, component interaction."
name_zh: "Oceanpayment UI 设计规范"
---

# Oceanpayment UI Design System

This skill enforces the Oceanpayment UI design system for PC admin dashboards. It is framework-agnostic (Vue3, React, or vanilla HTML/JS). It covers three areas: visual design tokens (what things look like), interaction behaviors (how things respond to users), and i18n/internationalization (CN/EN language support).

## Core Design Tokens

### Colors

Primary color is green `#02993B`. All colors must use CSS variables, never hardcode hex values.

| Token | CSS Variable | Value |
|-------|-------------|-------|
| Primary | `--op-color-primary` | `#02993B` |
| Primary hover | `--op-color-primary-hover` | `#35AD62` |
| Primary active | `--op-color-primary-active` | `#028433` |
| Primary disabled | `--op-color-primary-disabled` | `#CCEBD8` |
| Primary bg | `--op-color-primary-bg` | `rgba(2,153,59,0.08)` |
| Info (middle) | `--op-color-info` | `#497CE2` |
| Warning | `--op-color-warning` | `#FF8C00` |
| Error/Danger | `--op-color-error` | `#F73411` |
| Success | `--op-color-success` | `#02993B` |

Semantic background colors (for alerts, validation, status tags):

| Token | CSS Variable | Value |
|-------|-------------|-------|
| Error bg | `--op-color-error-bg` | `rgba(247,52,17,0.08)` |
| Warning bg | `--op-color-warning-bg` | `rgba(255,140,0,0.08)` |
| Info bg | `--op-color-info-bg` | `rgba(73,124,226,0.08)` |

Text colors by hierarchy:

| Token | CSS Variable | Value |
|-------|-------------|-------|
| Title text | `--op-text-primary` | `#222222` |
| Regular text | `--op-text-regular` | `#333333` |
| Regular hover | `--op-text-regular-hover` | `#555555` |
| Body text | `--op-text-secondary` | `#606266` |
| Tertiary | `--op-text-tertiary` | `#A6A8A9` |
| Disabled | `--op-text-disabled` | `#DBDCDD` |
| Inverse (white) | `--op-text-inverse` | `#FFFFFF` |
| Links / clickable | `--op-color-primary-link` | `#32C770` |

Background & border:

| Token | CSS Variable | Value |
|-------|-------------|-------|
| Page bg | `--op-bg-base` | `#EDEFF3` |
| Container bg | `--op-bg-container` | `#FFFFFF` |
| Disabled bg | `--op-bg-disabled` | `#F4F4F4` |
| Border | `--op-border-base` | `#D9D9D9` |
| Split border | `--op-border-split` | `#EDEDED` |

For complete color variable reference, read [design-tokens.md](design-tokens.md).

### Spacing System

All spacing must be multiples of 4px. Base unit is 4px.

| Name | Variable | Value | Usage |
|------|----------|-------|-------|
| xxs | `@spacing-xxs` | 4px | Tightly related elements (icon + text) |
| xs | `@spacing-xs` | 8px | Closely related elements (button group) |
| sm | `@spacing-sm` | 16px | Standard element gap (form items, buttons) |
| md | `@spacing-md` | 24px | Section inner padding (card padding) |
| lg | `@spacing-lg` | 32px | Section separators |
| xl | `@spacing-xl` | 48px | Major block separators |

Key spacing values to remember:

- Main content area padding: **16px**
- Card inner padding: **16px** (24px for elevated cards)
- Form item gap: **16px**
- Button group gap: **8px** (primary/secondary: 16px)
- Table outer margin: **16px**
- Query form to table gap: **24px**
- Sidebar inner padding: **12px**
- Copyright footer height: **48px** (text gap 15px). Text: `Copyright Oceanpayment (c) 2014-{currentYear}`. In code, use `new Date().getFullYear()` for the year value.

For detailed layout specifications with annotated screenshots, read [layout-spec.md](layout-spec.md).

### Typography

| Scenario | Size | Weight | Line Height |
|----------|------|--------|-------------|
| Large title | 20px | 600 | 28px |
| Section title | 16px | 600 | 24px |
| Small title | 14px | 600 | 22px |
| Body text | 14px | 400 | 22px |
| Auxiliary text | 12px | 400 | 20px |
| Large numbers | 24px | 600 | 32px |

Base font size: **14px**. Default font family: system font stack (no custom decorative fonts).

### Component Sizes

| Component | Height |
|-----------|--------|
| Input / Select / default Button | 32px |
| Large Button | 40px |
| Small Button | 24px |
| Table header row | 48px |
| Table data row | 48px |

Form label: default width **80px**, right-aligned, required mark (red `*`) placed to the left of label.

### Switch Component

| Property | Value |
|----------|-------|
| Track width | 44px |
| Track height | 22px |
| Track border-radius | 11px |
| Knob size | 18px |
| Knob offset | 2px from track edge |
| Off state track | `var(--op-border-base)` |
| On state track | `var(--op-color-primary)` |
| Knob color | `var(--op-text-inverse)` |
| Disabled opacity | 0.4 |
| Transition | 200ms ease-out |

### Card Component

| Property | Standard | Elevated |
|----------|----------|----------|
| Padding | 16px | 24px |
| Border radius | 4px | 4px |
| Background | `var(--op-bg-container)` | `var(--op-bg-container)` |
| Shadow | `var(--op-shadow-light)` | `var(--op-shadow-standard)` |
| Title height | 24px (16px/600 font) | 24px |
| Title bottom border | 1px split | 1px split |
| Title to content gap | 24px | 24px |

### Table Tokens

| Token | CSS Variable | Value |
|-------|-------------|-------|
| Header bg | `--op-table-header-bg` | `#F0F0F0` |
| Border | `--op-table-border` | `#F0F0F0` |
| Hover bg | `--op-table-hover-bg` | `#F9F9F9` |
| Active bg | `--op-table-active-bg` | `#F5F5F5` |
| Stripe bg | `--op-table-stripe-bg` | `#FAFAFA` |
| Selected bg | `--op-table-selected-bg` | `rgba(2,153,59,0.06)` |

### Border Radius

Default: **4px** for buttons, cards, inputs, etc.

### Shadows

| Level | CSS Variable | CSS Value | Usage |
|-------|-------------|-----------|-------|
| None | `--op-shadow-none` | `none` | Normal content areas |
| Light | `--op-shadow-light` | `2px 2px 10px rgba(0,0,0,0.08)` | Cards, popovers |
| Standard | `--op-shadow-standard` | `0 2px 6px rgba(0,0,0,0.1)` | Dropdowns, tooltips |
| Deep | `--op-shadow-deep` | `-10px 0 20px rgba(0,0,0,0.08)` | Modals, drawers |

### Z-index Scale

**Never hardcode z-index values.** Use SCSS variables:

```scss
$z-index-normal: 1;
$z-index-fixed-nav: 100;
$z-index-dropdown: 1000;
$z-index-tooltip: 1050;
$z-index-modal: 1060;
$z-index-message: 1070;
$z-index-loading: 1080;
```

### Animation

| Type | Duration | Usage |
|------|----------|-------|
| Ultra-fast | 100ms | Color changes, simple state toggles |
| Fast | 200ms | Button hover, dropdown open |
| Standard | 300ms | Modal/drawer show/hide |
| Slow | 500ms | Page transitions |

Easing rules — must respect `prefers-reduced-motion`:

- Single-direction transitions (hover, focus): use `ease-out`
- Enter/appear animations: use `ease-out` (fast start, decelerate)
- Leave/disappear animations: use `ease-in` (accelerate away)
- Bidirectional toggles (switch, sidebar collapse): use `ease-in-out`
- Continuous animations (spinners): use `linear`

### Icons

All icons must use **inline SVG** with consistent line-style rendering. **Never use emoji characters or text symbols as icons.**

| Property | Value |
|----------|-------|
| Format | Inline `<svg>` element |
| Style | Line-style / outline (stroke only, no fill), consistent with Lucide icon set |
| Stroke width | 1.5 |
| Stroke color | `currentColor` (inherits from parent text color) |
| Fill | `none` |
| Stroke caps | `round` |
| Stroke joins | `round` |
| Alignment | Vertical center with adjacent text via flexbox `align-items: center` |

**Standard sizes:**

| Size | Usage |
|------|-------|
| 14px | Inline text, button inline icon, tag icons |
| 16px | Default UI icons (buttons, inputs, pagination) |
| 18px | Sidebar icons (inside 20px container), toolbar icons (inside 32px button) |
| 20px | Section headers, sidebar menu icons |
| 24px | Large action icons, empty state |
| 8px | Sort arrow (stroke-width 2) |

Icon CSS must set: `stroke: currentColor; fill: none; stroke-width: 1.5; stroke-linecap: round; stroke-linejoin: round;`

**No filled/solid style** unless explicitly required for status indicators (dots, badges).

Icon buttons: ensure 32px × 32px minimum touch target (add padding if needed).

Standard sidebar icons (SVG templates):

- **Dashboard / Overview**: 4 rectangles forming a 2×2 grid
- **Onboarding / Document+**: Document outline with plus symbol
- **Merchant Management**: Building/briefcase icon
- **Transaction Management**: Clock face with hands
- **Business Management**: Folder icon

Standard toolbar icons: Plus (+), Download (↓), Search (magnifying glass SVG), Reset (↺ circular arrow), Refresh (↻ circular arrow), Settings (sliders).

### Responsive Breakpoints

| Name | Width | Device |
|------|-------|--------|
| xs | < 576px | Phone portrait |
| sm | >= 576px | Phone landscape |
| md | >= 768px | Tablet |
| lg | >= 992px | Laptop |
| xl | >= 1200px | Desktop |
| xxl | >= 1600px | Large desktop |

### Empty State

- Illustration: 120x120px centered, grayscale
- Title: 16px/600, `var(--op-text-secondary)`, centered, 16px below illustration
- Description: 14px/400, `var(--op-text-tertiary)`, centered, 8px below title
- Action button (optional): Primary style, 16px below description

### Skeleton Loading

- Block height: matches target content (32px for inputs, 48px for table rows)
- Block color: `var(--op-bg-disabled)` with shimmer animation
- Shimmer: linear-gradient 90deg, `var(--op-bg-disabled)` → `var(--op-bg-disabled-gray)` → `var(--op-bg-disabled)`, 1.5s infinite linear
- Border radius: 4px (same as target components)

### Loading Spinner

- Small (inline): 14px diameter, 2px border
- Medium (button): 16px diameter, 2px border
- Large (page): 32px diameter, 3px border
- Track color: `var(--op-spinner-track, rgba(255,255,255,0.3))` on colored bg, `var(--op-border-base)` on white bg
- Active color: `var(--op-text-inverse)` on colored bg, `var(--op-color-primary)` on white bg
- Animation: rotate 0.6s linear infinite

---

## Interaction Rules

### Global Element States

Every interactive element must define 6 states:

1. **Normal** — default idle appearance
2. **Hover** — mouse enter: brightness increase / shadow / bg change (desktop only)
3. **Active** — mousedown: brightness decrease / inner shadow / `scale(0.98)`
4. **Focus** — keyboard tab or input active: must show focus ring (outline/glow)
5. **Disabled** — `opacity: 0.3-0.5`, `cursor: not-allowed`, ignores all events
6. **Loading** — show spinner, auto-enter disabled state to prevent double-submit

### Button Rules

- Click debounce: **300-500ms** throttle/debounce to prevent duplicate API calls
- If request takes > 200ms, button must enter Loading state (text changes to "提交中..." or shows spinner)
- Button types: Primary (green bg, white text) for main actions; Default (white bg, border) for secondary; Danger (red bg) for delete/clear; Text (no bg) for table row actions; Icon-only for utility actions

### Form Rules

- Format validation (email, phone): trigger on `onBlur`
- Real-time awareness (password strength): trigger on `onChange`
- Submit validation: full validation on submit button click
- On submit error: **auto-scroll** to first error field and set focus
- Mobile: show clear (X) button on input right when focused and has content

### Modal & Dialog Rules

- When modal appears: `body` must have `overflow: hidden` (scroll lock)
- Must have close (X) button in top-right corner
- Normal modal: clicking backdrop (overlay) is allowed to close
- Important operations / forms with unsaved data: clicking backdrop is **NOT allowed** to close
- Layer order: Toast > Dialog > Drawer > Page Content

### Dropdown / Select Rules

- Click select box to open, click outside to close
- On mobile: convert to Action Sheet (bottom slide-up) or Picker

### Feedback System

| Type | Duration | Blocking? | Usage |
|------|----------|-----------|-------|
| Toast | 2-4s auto | No | Operation success, minor warnings |
| Message | Auto/manual | Partial | System notifications, longer text |
| Modal | Until dismissed | Yes | Confirm delete, critical decisions |
| Skeleton | Until loaded | No | First page load, major content switch |
| Popover | Manual | No | Supplementary info, filters |

### Keyboard Accessibility

All interactive elements must be reachable via `Tab` key in logical order.

| Key | Action |
|-----|--------|
| Enter | Trigger button, submit form |
| Esc | Close dialog, cancel selection, close dropdown |
| Space | Toggle Checkbox / Radio |
| Arrow keys | Navigate Select, Slider, Tabs |

### Mouse & Touch

- Mobile minimum touch target: **44px x 44px** (expand via padding if icon is small)
- Desktop button minimum height: **32px**
- Trigger on `mouseup` / `touchend` (user can cancel by dragging out after press)

For complete interaction specifications, read [component-interaction.md](component-interaction.md).

---

## Page Layout Standard

A standard list page follows this structure (top to bottom):

```
┌─────────────────────────────────────────┐
│ Header Bar (56px height, green bg)      │
├──────┬──────────────────────────────────┤
│      │ Breadcrumb                       │
│ Side │ ┌────────────────────────────┐   │
│ bar  │ │ Filter / Query Form        │   │
│ 12px │ │ (16px item gap)            │   │
│ pad  │ └────────────────────────────┘   │
│      │ [Reset] [Search]     (16px gap)  │
│      │                                  │
│      │ [+ Add] [Download]   (16px gap)  │
│      │ ┌────────────────────────────┐   │
│      │ │ Data Table                 │   │
│      │ │ Header 48px / Row 48px     │   │
│      │ └────────────────────────────┘   │
│      │ Total: xxx  [10/page] <1 2 3>   │
│      │                                  │
│      │ Copyright footer (48px)          │
└──────┴──────────────────────────────────┘
```

Query form to table gap: **24px**. All other gaps: **16px**.

### Sidebar States

| State | Width | Menu Display |
|-------|-------|-------------|
| Expanded | 240px | Icon + label, sub-items visible when expanded |
| Collapsed | 64px | Icon only, hover shows tooltip with label |

- Toggle button: centered chevron icon at sidebar bottom
- Transition: 300ms ease-out width change
- Collapsed sub-menus: appear as fly-out popover on hover

For detailed annotated screenshots, read [layout-spec.md](layout-spec.md) and view the assets folder.

### Form Create/Edit Page

```
┌─────────────────────────────────────────┐
│ Header Bar (56px)                        │
├──────┬──────────────────────────────────┤
│      │ Breadcrumb                       │
│ Side │ Page Title (20px/600)            │
│ bar  │ ┌────────────────────────────┐   │
│      │ │ Section 1: Card             │   │
│      │ │ Section Title (16px/600)    │   │
│      │ │ 2-col form grid (16px gap)  │   │
│      │ │ Full-width fields below     │   │
│      │ └────────────────────────────┘   │
│      │ ┌────────────────────────────┐   │
│      │ │ Section 2: Card             │   │
│      │ └────────────────────────────┘   │
│      │ ┌────────────────────────────┐   │
│      │ │ Action Bar Card             │   │
│      │ │ [Back] [Save Draft] [Submit]│   │
│      │ └────────────────────────────┘   │
│      │ Copyright footer (48px)          │
└──────┴──────────────────────────────────┘
```

Card gap: 16px. Form action buttons right-aligned, gap 16px.

### Detail/View Page

```
┌─────────────────────────────────────────┐
│ Header Bar (56px)                        │
├──────┬──────────────────────────────────┤
│      │ Breadcrumb                       │
│ Side │ Page Title + [Edit] [Delete]     │
│ bar  │ ┌────────────────────────────┐   │
│      │ │ Info Card: label: value     │   │
│      │ │ 2-col grid, read-only       │   │
│      │ └────────────────────────────┘   │
│      │ ┌────────────────────────────┐   │
│      │ │ Related Data Table          │   │
│      │ └────────────────────────────┘   │
│      │ Copyright footer                 │
└──────┴──────────────────────────────────┘
```

Title and action buttons on same row. Label width 120px for detail pages.

### Dashboard/Overview Page

```
┌─────────────────────────────────────────┐
│ Header Bar (56px)                        │
├──────┬──────────────────────────────────┤
│      │ Page Title                       │
│ Side │ ┌──────┐ ┌──────┐ ┌──────┐      │
│ bar  │ │Stat 1│ │Stat 2│ │Stat 3│      │
│      │ └──────┘ └──────┘ └──────┘      │
│      │ ┌────────────────────────────┐   │
│      │ │ Chart / Graph Area          │   │
│      │ └────────────────────────────┘   │
│      │ ┌───────────┐ ┌─────────────┐   │
│      │ │ Table/List │ │ Activity    │   │
│      │ └───────────┘ └─────────────┘   │
│      │ Copyright footer                 │
└──────┴──────────────────────────────────┘
```

Stat cards: 3-4 per row, 16px gap, 24px inner padding, large number (24px/600).

---

## Internationalization (i18n)

Oceanpayment is a global payment platform. All admin pages must support **Chinese (CN) and English (EN)** language switching.

### Architecture

Use the `data-i18n` attribute + JS dictionary approach:

```html
<!-- Static text: use data-i18n attribute -->
<h1 data-i18n="listTitle">商户列表</h1>
<button data-i18n="btn.search">查询</button>

<!-- Placeholders: use data-i18n-ph attribute -->
<input data-i18n-ph="ph.merchantName" placeholder="请输入商户名称">
```

```javascript
// Translation dictionary
const i18n = {
  cn: { 'listTitle': '商户列表', 'btn.search': '查询', /* ... */ },
  en: { 'listTitle': 'Merchant List', 'btn.search': 'Search', /* ... */ }
};

// Helper for dynamic content (toasts, modals, table rendering)
function t(key, params) {
  let str = i18n[currentLang][key] || key;
  if (params) Object.keys(params).forEach(k => {
    str = str.replace(new RegExp('\\{' + k + '\\}', 'g'), params[k]);
  });
  return str;
}

// Switch language: iterate all [data-i18n] and [data-i18n-ph] elements
function switchLang(lang) {
  currentLang = lang;
  document.querySelectorAll('[data-i18n]').forEach(el => {
    const val = i18n[lang][el.getAttribute('data-i18n')];
    if (val !== undefined) el.innerHTML = val;
  });
  document.querySelectorAll('[data-i18n-ph]').forEach(el => {
    const val = i18n[lang][el.getAttribute('data-i18n-ph')];
    if (val !== undefined) el.placeholder = val;
  });
  // Re-render dynamic content (table rows, pagination, etc.)
}
```

### Key Naming Convention

Format: `{module}.{feature}` — examples:

| Category | Key Pattern | Example |
|----------|-------------|---------|
| Navigation | `nav.*` | `nav.merchantList`, `nav.txnMgmt` |
| Page title | `listTitle`, `formTitle` | `listTitle` = "商户列表" |
| Filter labels | `f.*` | `f.merchantName`, `f.status` |
| Button text | `btn.*` | `btn.search`, `btn.submit`, `btn.delete` |
| Table headers | `th.*` | `th.name`, `th.status`, `th.actions` |
| Form labels | `form.*` | `form.merchantName`, `form.section1` |
| Placeholders | `ph.*` | `ph.merchantName`, `ph.contactPhone` |
| Options | `opt.*`, `status.*`, `cat.*`, `country.*` | `status.active`, `cat.ecommerce` |
| Toast messages | `toast.*` | `toast.searchResult`, `toast.deleted` |
| Validation | `val.*` | `val.required`, `val.email` |
| Modal content | `modal.*` | `modal.deleteTitle`, `modal.deleteBody` |

### Rules

- **All visible text** must use `data-i18n` or `t()` — never hardcode Chinese/English strings
- **Dynamic content** (table rows, toast messages, modal bodies) must use `t(key, params)` with parameter substitution like `{name}`, `{n}`
- **Language toggle** must be in the header bar (CN / EN buttons with `.active` class styling)
- **`cn` and `en` dictionaries** must have exactly the same keys — no missing translations
- **`<html lang>`** must update to `zh-CN` or `en` when switching
- **`document.title`** must use `t('pageTitle')`

### Select / Option Translation

`<option>` elements use `data-i18n` on each option:

```html
<select>
  <option value="" data-i18n="opt.all">全部</option>
  <option value="active" data-i18n="status.active">正常</option>
</select>
```

For dynamic table content, use i18n keys in data objects (e.g., `catKey: 'mock.cat.ecommerce'`) and resolve via `t(row.catKey)` at render time.

---

## Code Generation Checklist

When generating Oceanpayment frontend code, verify:

- [ ] Colors use CSS variables (`var(--op-color-*)`), never hardcoded hex
- [ ] All spacing values are multiples of 4px
- [ ] Form components use standard heights (32px default)
- [ ] Table header/row heights are 48px
- [ ] Table uses table-specific tokens (`--op-table-header-bg`, `--op-table-border`, etc.)
- [ ] z-index uses SCSS variables, never hardcoded numbers
- [ ] Buttons have debounce logic (300-500ms)
- [ ] Loading state is shown for async operations > 200ms
- [ ] Modal opens with `overflow: hidden` on body
- [ ] Form validation timing follows onBlur/onSubmit pattern
- [ ] All interactive elements define 6 states (normal/hover/active/focus/disabled/loading)
- [ ] Keyboard navigation is supported (Tab, Enter, Esc, Space, Arrows)
- [ ] `prefers-reduced-motion` is respected
- [ ] Animation easing matches direction (ease-out for enter, ease-in for leave)
- [ ] **Icons use inline SVG** (line-style, stroke-width 1.5, stroke currentColor, fill none) — no emoji or text symbols
- [ ] **All visible text uses `data-i18n`** attributes or `t()` function — no hardcoded language strings
- [ ] **i18n dictionaries** for both `cn` and `en` exist with matching key sets
- [ ] Semantic background colors use tokens (`--op-color-error-bg`, `--op-color-warning-bg`, `--op-color-info-bg`)
- [ ] Table colors use CSS variables (`var(--op-table-*)`), never hardcoded hex
- [ ] Switch components follow the 44x22px spec with proper transition
- [ ] Empty state / skeleton loading are implemented for data-dependent areas
- [ ] Table selected/checked rows use `--op-table-selected-bg` token
- [ ] Copyright year uses `new Date().getFullYear()`
- [ ] Ant Design theme variables are overridden to match Ocean tokens
- [ ] **Header bar** follows 3-column layout (left: logo+greeting, center: tools, right: lang+user)
- [ ] **Tab navigation** uses underline-style active indicator (2px primary), 44px height
- [ ] **Responsive breakpoints** trigger correct layout changes (sidebar collapse/hide, grid reflow)
- [ ] **DatePicker** uses 32px input, panel z-index 1000, range highlight with primary-bg
- [ ] **FileUpload** shows drag-over state (dashed primary border + primary-bg), file list with progress
- [ ] **Tag components** use semantic background tokens, closable tags animate out
- [ ] **Error pages** (403/404/500) follow centered layout with illustration + code + description + actions
- [ ] **Breadcrumb** uses `/` separator, last item is plain text, `<nav aria-label="Breadcrumb">` wrapper
- [ ] **Pagination** supports keyboard navigation (Arrow keys, Home/End, Enter), `aria-current="page"` on active page

## Code Review Checklist

When reviewing Oceanpayment UI code:

- [ ] No hardcoded color hex values (must use CSS variables)
- [ ] No hardcoded z-index values (must use SCSS variables)
- [ ] Spacing is consistent with 4px grid (no odd values like 5px, 7px)
- [ ] Button click handlers have debounce protection
- [ ] Async buttons enter loading/disabled state during request
- [ ] Modals lock background scroll (`overflow: hidden`)
- [ ] Important modals cannot be closed by clicking backdrop
- [ ] Form errors auto-scroll to first error and set focus
- [ ] All interactive elements have hover, focus, and disabled states
- [ ] Touch targets are >= 44px on mobile
- [ ] Focus ring is visible on keyboard-navigated elements
- [ ] Page follows standard layout structure (filter → toolbar → table → pagination)
- [ ] Table pagination is right-aligned with total count on left
- [ ] **No emoji characters used as icons** — all icons must be inline SVG
- [ ] **Icon SVG attributes**: `stroke="currentColor"` `fill="none"` `stroke-width="1.5"` `stroke-linecap="round"` `stroke-linejoin="round"`
- [ ] **No hardcoded Chinese/English text** — all UI strings use i18n system
- [ ] **Both CN and EN translation dictionaries** are complete (no missing keys)
- [ ] **Language switcher** is present in header and functional
- [ ] Table colors use CSS variables, not hardcoded #F0F0F0 etc.
- [ ] Switch dimensions match spec (44x22px track, 18px knob)
- [ ] Empty state pages exist for tables/lists that can be empty
- [ ] Skeleton loading is shown for initial page loads
- [ ] Breadcrumb follows hierarchy with `/` separator, last item is plain text (not clickable)
- [ ] No hardcoded year in copyright footer
- [ ] **Header bar** has correct z-index (200) and 3-column structure
- [ ] **Tab navigation** active tab has 2px primary underline, correct `aria-current`
- [ ] **Responsive**: sidebar behavior matches breakpoint spec (expanded/collapsed/hidden)
- [ ] **DatePicker** range selection validates end >= start, keyboard navigable
- [ ] **FileUpload** shows correct state transitions (uploading → success/error), type/size limits displayed
- [ ] **Tag** colors match semantic variant spec, closable animation works
- [ ] **Error pages** exist for 403/404/500 with correct layout and messaging
- [ ] **Breadcrumb** hierarchy correct, `aria-current="page"` on last item, truncated if > 4 levels
- [ ] **Pagination** keyboard navigation works (Arrow/Tab/Enter), disabled states on first/last page

---

## Vue3 / Ant Design Theme Override

When using Ant Design Vue components, override these CSS variables to match Ocean tokens:

| Ant Variable | Override Value | Ocean Token |
|-------------|----------------|-------------|
| `--ant-primary-color` | `rgb(2,153,59)` | `--op-color-primary` |
| `--ant-primary-color-hover` | `#35AD62` | `--op-color-primary-hover` |
| `--ant-primary-color-active` | `#028433` | `--op-color-primary-active` |
| `--ant-primary-color-disabled` | `#CCEBD8` | `--op-color-primary-disabled` |
| `--ant-success-color` | `rgb(2,153,59)` | `--op-color-success` |
| `--ant-warning-color` | `rgb(255,140,0)` | `--op-color-warning` |
| `--ant-error-color` | `rgb(247,52,17)` | `--op-color-error` |
| `--ant-info-color` | `rgb(73,124,226)` | `--op-color-info` |
| `--ant-border-radius-base` | `4px` | `@border-radius-base` |
| `--ant-font-size-base` | `14px` | `@font-size-base` |

### Element Plus Theme Override

When using Element Plus components, override these CSS variables:

| Element Plus Variable | Override Value | Ocean Token |
|----------------------|----------------|-------------|
| `--el-color-primary` | `#02993B` | `--op-color-primary` |
| `--el-color-primary-light-3` | `#35AD62` | `--op-color-primary-hover` |
| `--el-color-primary-light-5` | `#62BD75` | `--op-color-primary-light` |
| `--el-color-primary-light-7` | `#CCEBD8` | `--op-color-primary-disabled` |
| `--el-color-primary-light-9` | `rgba(2,153,59,0.08)` | `--op-color-primary-bg` |
| `--el-color-primary-dark-2` | `#028433` | `--op-color-primary-active` |
| `--el-color-success` | `#02993B` | `--op-color-success` |
| `--el-color-warning` | `#FF8C00` | `--op-color-warning` |
| `--el-color-danger` | `#F73411` | `--op-color-error` |
| `--el-color-info` | `#497CE2` | `--op-color-info` |
| `--el-border-radius-base` | `4px` | `@border-radius-base` |
| `--el-font-size-base` | `14px` | `@font-size-base` |
| `--el-component-size` | `32px` | default input/button height |
| `--el-border-color` | `#D9D9D9` | `--op-border-base` |
| `--el-fill-color-light` | `#F0F0F0` | `--op-table-header-bg` |

### Naive UI Theme Override

When using Naive UI components, pass these values to the `themeOverrides` config:

| Naive UI Variable | Override Value | Ocean Token |
|-------------------|----------------|-------------|
| `primaryColor` | `#02993B` | `--op-color-primary` |
| `primaryColorHover` | `#35AD62` | `--op-color-primary-hover` |
| `primaryColorPressed` | `#028433` | `--op-color-primary-active` |
| `primaryColorSuppl` | `#32C770` | `--op-color-primary-link` |
| `successColor` | `#02993B` | `--op-color-success` |
| `warningColor` | `#FF8C00` | `--op-color-warning` |
| `errorColor` | `#F73411` | `--op-color-error` |
| `infoColor` | `#497CE2` | `--op-color-info` |
| `borderRadius` | `4px` | `@border-radius-base` |
| `fontSize` | `14px` | `@font-size-base` |
| `heightMedium` | `32px` | default input/button height |
| `borderColor` | `#D9D9D9` | `--op-border-base` |

---

## Reference Files

| File | When to Read |
|------|-------------|
| [design-tokens.md](design-tokens.md) | Need complete color/typography/shadow/z-index/table/header variable tables |
| [layout-spec.md](layout-spec.md) | Need detailed page layout spacing, sidebar specs, breadcrumb, annotated screenshots |
| [component-interaction.md](component-interaction.md) | Need full interaction behavior details, feedback system, animation specs, pagination keyboard |
| `assets/page-layout-*.jpg` | Need visual reference for standard page layout with pixel annotations |
| `assets/tokens.css` | Copy-paste ready CSS variables for `:root` (all `--op-*` tokens) |
| `assets/tokens.scss` | Copy-paste ready SCSS variables ($spacing-*, $z-index-*, $breakpoint-*, etc.) |

**Icon SVG templates:** See the "Icons" section above for standard sidebar and toolbar SVG templates.

**i18n architecture:** See the "Internationalization (i18n)" section above for `data-i18n` approach, key naming convention, and `t()` helper function pattern.
