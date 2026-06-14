# Design Tokens Reference

Complete CSS variable reference for Oceanpayment UI design system.

## Primary Color Palette

| Variable | Value | Description |
|----------|-------|-------------|
| `--op-color-primary` | `#02993B` | Primary / Success color |
| `--op-color-primary-hover` | `#35AD62` | Primary hover state |
| `--op-color-primary-active` | `#028433` | Primary active/pressed state |
| `--op-color-primary-light` | `#62BD75` | Light primary variant |
| `--op-color-primary-disabled` | `#CCEBD8` | Disabled primary |
| `--op-color-primary-bg` | `rgba(2,153,59,0.08)` | Primary background tint |
| `--op-color-primary-bg-hover` | `rgba(2,153,59,0.15)` | Primary bg hover |
| `--op-color-primary-bg-light` | `#E1F3E8` | Light primary background |
| `--op-color-primary-bg-lighter` | `#EBF7F0` | Lighter primary background |
| `--op-color-primary-bg-lightest` | `#EFF7F1` | Lightest primary background |
| `--op-color-primary-gradient-start` | `#03993C` | Gradient start |
| `--op-color-primary-gradient-end` | `#34AD62` | Gradient end |
| `--op-color-primary-accent` | `#079A3F` | Accent primary |
| `--op-color-primary-tab-active` | `#28A745` | Active tab indicator |
| `--op-color-primary-switch` | `#BADFC8` | Switch track color |
| `--op-color-primary-caret` | `#98D5A6` | Caret/arrow color |
| `--op-color-primary-scrollbar-hover` | `#9FD6B8` | Scrollbar hover |
| `--op-color-primary-link` | `#32C770` | Link text color |

## Semantic Colors

### Warning

| Variable | Value | Description |
|----------|-------|-------------|
| `--op-color-warning` | `#FF8C00` | Warning color |
| `--op-color-warning-hover` | `#FFAF4D` | Warning hover |
| `--op-color-warning-disabled` | `#FFD199` | Warning disabled |

### Error / Danger

| Variable | Value | Description |
|----------|-------|-------------|
| `--op-color-error` | `#F73411` | Error / Danger color |
| `--op-color-error-hover` | `#F9735B` | Error hover |
| `--op-color-error-disabled` | `#FCB2A5` | Error disabled |

### Info

| Variable | Value | Description |
|----------|-------|-------------|
| `--op-color-info` | `#497CE2` | Info / Middle color |
| `--op-color-info-hover` | `#8BABED` | Info hover |
| `--op-color-info-disabled` | `#CDDBF7` | Info disabled |

### Success

| Variable | Value | Description |
|----------|-------|-------------|
| `--op-color-success` | `#02993B` | Same as primary |

### Semantic Background Colors

Used for alert bars, form validation backgrounds, status tag backgrounds, etc.

| Variable | Value | Description |
|----------|-------|-------------|
| `--op-color-primary-bg` | `rgba(2,153,59,0.08)` | Primary/success background tint |
| `--op-color-primary-bg-hover` | `rgba(2,153,59,0.15)` | Primary bg hover state |
| `--op-color-primary-bg-light` | `#E1F3E8` | Light primary background (sidebar active) |
| `--op-color-error-bg` | `rgba(247,52,17,0.08)` | Error background tint (validation, alerts) |
| `--op-color-warning-bg` | `rgba(255,140,0,0.08)` | Warning background tint (alerts, notices) |
| `--op-color-info-bg` | `rgba(73,124,226,0.08)` | Info background tint (alerts, notices) |

## Text Colors

| Variable | Value | Usage |
|----------|-------|-------|
| `--op-text-primary` | `#222222` | Page titles, most important text |
| `--op-text-regular` | `#333333` | Section titles, emphasis |
| `--op-text-regular-hover` | `#555555` | Regular text hover state |
| `--op-text-secondary` | `#606266` | Body text, table content, default text |
| `--op-text-secondary-hover` | `#86888D` | Secondary text hover |
| `--op-text-secondary-disabled` | `#ADAFB2` | Secondary text disabled |
| `--op-text-tertiary` | `#A6A8A9` | Auxiliary text, placeholder, icons |
| `--op-text-disabled` | `#DBDCDD` | Disabled text |
| `--op-text-inverse` | `#FFFFFF` | Text on dark/colored backgrounds |
| `--op-color-primary-link` | `#32C770` | Link / clickable text color |

## Background Colors

| Variable | Value | Usage |
|----------|-------|-------|
| `--op-bg-base` | `#EDEFF3` | Page background |
| `--op-bg-container` | `#FFFFFF` | Card / container background |
| `--op-bg-elevated` | `#FFFFFF` | Elevated surface (dropdown, popover) |
| `--op-bg-disabled` | `#F4F4F4` | Disabled input background |
| `--op-bg-disabled-gray` | `#F0F0F0` | Disabled button background |

## Border Colors

| Variable | Value | Usage |
|----------|-------|-------|
| `--op-border-base` | `#D9D9D9` | Standard border (inputs, tables, cards) |
| `--op-border-split` | `#EDEDED` | Divider / separator lines |

## Table Colors

See [Table Tokens](#table-tokens) section below for the complete table token reference.

## Typography Tokens

### Font Sizes

| Scenario | Size | Weight | Line Height |
|----------|------|--------|-------------|
| Large title (page) | 20px | 600 | 28px |
| Section title | 16px | 600 | 24px |
| Small title (group) | 14px | 600 | 22px |
| Body text | 14px | 400 | 22px |
| Auxiliary text | 12px | 400 | 20px |
| Large numbers (stats) | 24px | 600 | 32px |

Base font size: `@font-size-base = 14px`

### Text Color by Context

| Context | Color | Variable |
|---------|-------|----------|
| Titles | `#333333` | `--op-text-regular` |
| Body / table content | `#606266` | `--op-text-secondary` |
| Auxiliary info | `#A6A8A9` | `--op-text-tertiary` |
| Disabled text | `#DBDCDD` | `--op-text-disabled` |
| Links / clickable | `#32C770` | `--op-color-primary-link` |

## Spacing Tokens

| Name | Variable | Value |
|------|----------|-------|
| Extra-extra-small | `@spacing-xxs` | 4px |
| Extra-small | `@spacing-xs` | 8px |
| Small (standard) | `@spacing-sm` | 16px |
| Medium | `@spacing-md` | 24px |
| Large | `@spacing-lg` | 32px |
| Extra-large | `@spacing-xl` | 48px |
| Content padding | `@layout-content-padding` | 16px |
| Card padding | `@layout-card-padding` | 16px |

Base spacing unit: `@spacing-base = 4px`. All spacing must be multiples of 4px.

## Component Size Tokens

| Component | Height |
|-----------|--------|
| Input (default) | 32px |
| Select (default) | 32px |
| Button (default) | 32px |
| Button (large) | 40px |
| Button (small) | 24px |
| Table header | 48px |
| Table data row | 48px |

Default border radius: `@border-radius-base = 4px`

## Table Tokens

Table is the most frequently used component. These tokens standardize table appearance.

| Variable | Value | Description |
|----------|-------|-------------|
| `--op-table-header-bg` | `#F0F0F0` | Table header row background |
| `--op-table-border` | `#F0F0F0` | Table cell border color (header + body) |
| `--op-table-hover-bg` | `#F9F9F9` | Row hover background |
| `--op-table-active-bg` | `#F5F5F5` | Row active/pressed background |
| `--op-table-stripe-bg` | `#FAFAFA` | Zebra stripe background (optional) |
| `--op-table-selected-bg` | `rgba(2,153,59,0.06)` | Selected/checked row background (multi-select) |

Table sizing (also in Component Size Tokens above):

| Property | Value |
|----------|-------|
| Header height | 48px |
| Data row height | 48px |
| Cell horizontal padding | 16px |
| Sortable column arrow size | 8px |
| Action column separator height | 16px |
| Action button gap | 8px |

## Header Tokens

Tokens for the top header bar (56px height, green background).

| Variable | Value | Description |
|----------|-------|-------------|
| `--op-header-overlay` | `rgba(255,255,255,0.15)` | Semi-transparent overlay (lang button, etc.) |
| `--op-header-overlay-hover` | `rgba(255,255,255,0.25)` | Overlay hover state |
| `--op-header-border` | `rgba(255,255,255,0.3)` | Subtle border on header elements |

## Shadow Tokens

| Token | CSS Variable | CSS Value | Usage |
|-------|-------------|-----------|-------|
| None | `--op-shadow-none` | `none` | Flat content areas |
| Light | `--op-shadow-light` | `2px 2px 10px rgba(0,0,0,0.08)` | Cards, popovers |
| Standard | `--op-shadow-standard` | `0 2px 6px rgba(0,0,0,0.1)` | Dropdowns, tooltips |
| Deep | `--op-shadow-deep` | `-10px 0 20px rgba(0,0,0,0.08)` | Modals, drawers |

## Composite Tokens

These tokens combine multiple CSS properties into reusable values. Use them directly in `box-shadow`, `background`, etc.

### Focus Ring

| Variable | Value | Usage |
|----------|-------|-------|
| `--op-focus-ring` | `0 0 0 2px rgba(2,153,59,0.15)` | Input/select focus glow |
| `--op-focus-ring-strong` | `0 0 0 2px rgba(2,153,59,0.3)` | Button/custom element focus glow |

### Overlay

| Variable | Value | Usage |
|----------|-------|-------|
| `--op-overlay-backdrop` | `rgba(0,0,0,0.45)` | Modal/drawer backdrop |
| `--op-overlay-white-15` | `rgba(255,255,255,0.15)` | Header transparent elements |
| `--op-overlay-white-20` | `rgba(255,255,255,0.2)` | Header avatar/logo background |
| `--op-overlay-white-25` | `rgba(255,255,255,0.25)` | Header hover states |
| `--op-overlay-white-30` | `rgba(255,255,255,0.3)` | Header element borders |

### Spinner

| Variable | Value | Usage |
|----------|-------|-------|
| `--op-spinner-track` | `rgba(255,255,255,0.3)` | Spinner track on colored bg |
| `--op-spinner-track-light` | `var(--op-border-base)` | Spinner track on white bg |
| `--op-spinner-active` | `var(--op-text-inverse)` | Spinner arc on colored bg |
| `--op-spinner-active-light` | `var(--op-color-primary)` | Spinner arc on white bg |

### Switch Shadow

| Variable | Value | Usage |
|----------|-------|-------|
| `--op-shadow-switch` | `0 1px 3px rgba(0,0,0,0.2)` | Switch knob shadow |

## Z-index Tokens (SCSS)

```scss
$z-index-normal:           1;      // Normal content (base layer)
$z-index-fixed-nav:        100;    // Fixed top navigation
$z-index-dropdown:         1000;   // Dropdown menus, select panels
$z-index-tooltip:          1050;   // Tooltips, popover tips
$z-index-modal:            1060;   // Modal dialogs, drawers
$z-index-message:          1070;   // Global messages, notifications
$z-index-loading:          1080;   // Full-screen loading overlay
```

Never write arbitrary z-index values (e.g., `z-index: 9999`). Always use these SCSS variables. The base layer starts at `1` (`$z-index-normal`), and overlay layers range from `100`–`1080`.

## Animation Tokens

### Duration

| Level | Duration | Usage |
|-------|----------|-------|
| Ultra-fast | 100ms | State toggles, color changes |
| Fast | 200ms | Hover effects, dropdown open |
| Standard | 300ms | Modal/drawer transitions |
| Slow | 500ms | Page transitions, complex animations |

### Easing Functions

| Function | Usage |
|----------|-------|
| `ease-in-out` | Default for most transitions |
| `ease-out` | Element entering/appearing (fast start, decelerate) |
| `ease-in` | Element leaving/disappearing (accelerate away) |
| `linear` | Loading spinners, continuous animations |

Must respect `prefers-reduced-motion`: disable displacement animations, use only opacity fade.

## Responsive Breakpoints

| Name | Min Width | Max Width | Typical Device |
|------|-----------|-----------|----------------|
| xs | — | 575.98px | Phone portrait |
| sm | 576px | 767.98px | Phone landscape |
| md | 768px | 991.98px | Tablet |
| lg | 992px | 1199.98px | Laptop |
| xl | 1200px | 1599.98px | Desktop |
| xxl | 1600px | — | Large desktop |

## Ant Design Color Mappings (Legacy)

For projects still using Ant Design components, these Ant variables map to the Ocean tokens:

| Ant Variable | Value | Ocean Equivalent |
|-------------|-------|-----------------|
| `--ant-primary-color` | `rgb(2,153,59)` | `--op-color-primary` |
| `--ant-primary-color-hover` | `#35AD62` | `--op-color-primary-hover` |
| `--ant-primary-color-active` | `#028433` | `--op-color-primary-active` |
| `--ant-primary-color-disabled` | `#CCEBD8` | `--op-color-primary-disabled` |
| `--ant-success-color` | `rgb(2,153,59)` | `--op-color-success` |
| `--ant-warning-color` | `rgb(255,140,0)` | `--op-color-warning` |
| `--ant-error-color` | `rgb(247,52,17)` | `--op-color-error` |
| `--ant-info-color` | `rgb(73,124,226)` | `--op-color-info` |

## Dark Mode Token Mapping (Future Reference)

When dark mode is implemented, map these tokens:

| Light Token | Light Value | Dark Value (Proposed) |
|-------------|-------------|----------------------|
| `--op-bg-base` | `#EDEFF3` | `#1A1A2E` |
| `--op-bg-container` | `#FFFFFF` | `#252540` |
| `--op-bg-elevated` | `#FFFFFF` | `#2D2D4A` |
| `--op-bg-disabled` | `#F4F4F4` | `#1E1E36` |
| `--op-text-primary` | `#222222` | `#E8E8E8` |
| `--op-text-regular` | `#333333` | `#D0D0D0` |
| `--op-text-secondary` | `#606266` | `#A0A0A0` |
| `--op-text-tertiary` | `#A6A8A9` | `#6C6C6C` |
| `--op-border-base` | `#D9D9D9` | `#3A3A5C` |
| `--op-border-split` | `#EDEDED` | `#2A2A48` |
| `--op-table-header-bg` | `#F0F0F0` | `#2A2A48` |
| `--op-table-hover-bg` | `#F9F9F9` | `#2D2D4A` |
| `--op-table-selected-bg` | `rgba(2,153,59,0.06)` | `rgba(2,153,59,0.12)` |

Apply via `@media (prefers-color-scheme: dark)` or a `.dark-mode` class toggle.
