# Page Layout Specification

Detailed spacing and layout rules for Oceanpayment admin dashboard pages. Includes annotated screenshots in the `assets/` folder.

## Standard List Page Structure

The most common page type is the list page (query + table). Structure from top to bottom:

```
┌──────────────────────────────────────────────────┐
│ Header Bar — height: 56px, green bg              │
├─────────┬────────────────────────────────────────┤
│         │ Breadcrumb (16px top margin)           │
│ Sidebar │ ┌──────────────────────────────────┐   │
│         │ │ Page Title (20px/600)             │   │
│ width:  │ │                                    │   │
│ 240px   │ │ ┌────────────────────────────┐    │   │
│         │ │ │ Filter / Query Form         │    │   │
│ pad:    │ │ │ Row gap: 16px              │    │   │
│ 12px    │ │ │ Col gap: 16px              │    │   │
│         │ │ └────────────────────────────┘    │   │
│         │ │ [Reset] [Search]    ← 16px gap    │   │
│         │ │                                    │   │
│         │ │ [+ Add] [Download]  ← 16px gap    │   │
│         │ │ ┌────────────────────────────┐    │   │
│         │ │ │ Data Table                 │    │   │
│         │ │ │ Header: 48px               │    │   │
│         │ │ │ Rows: 48px                 │    │   │
│         │ │ └────────────────────────────┘    │   │
│         │ │ Total: xxx  [10/page] <1 2 3>     │   │
│         │ │                                    │   │
│         │ │ Copyright (height: 48px)           │   │
│         │ └──────────────────────────────────┘   │
└─────────┴────────────────────────────────────────┘
```

## Spacing Between Sections

| From | To | Gap | Notes |
|------|----|-----|-------|
| Header bar | Content area | 0px | Content starts immediately below |
| Breadcrumb | Page title | 8px | |
| Page title | Filter form | 16px | |
| Filter form rows | Each other | 16px | Both horizontal and vertical |
| Filter form | Reset/Search buttons | 16px | |
| Buttons row (Reset/Search) | Action buttons (+ Add) | 16px | |
| Action buttons | Data table | 16px | |
| Data table | Pagination | 16px | |
| Pagination | Copyright footer | 16px | |
| Query form area | Table area | 24px | Larger gap to separate functional zones |

## Sidebar Specifications

| Property | Value |
|----------|-------|
| Width | 240px (expanded) |
| Inner padding (left/right) | 12px |
| Top spacing to first item | 0px |
| Menu item vertical gap | 0px |
| Menu group separator gap | 0px |
| Menu group label height | 56px |
| Active item indicator | Light green background highlight |
| Selected sub-item | Filled bullet dot |

### Sidebar Menu Hierarchy

- Main categories: "概览", "商户接入", "商户管理", "交易管理", "商务管理", "人员管理"
- Each category has an icon + label
- Expandable categories show upward chevron when expanded
- Active category gets light green background
- Sub-items appear indented under expanded category
- Currently selected sub-item shows a bullet dot

### Sidebar States

| Property | Expanded | Collapsed |
|----------|----------|-----------|
| Width | 240px | 64px |
| Menu display | Icon + label | Icon only |
| Sub-items | Visible when expanded | Fly-out popover on hover |
| Active indicator | Light green bg + bullet dot | Icon color change |
| Transition | 300ms ease-out width change | 300ms ease-out |
| Toggle control | Chevron icon at sidebar bottom | Chevron icon (rotated) |

- Collapsed fly-out menus: positioned to the right of the sidebar, 4px gap
- Fly-out background: `var(--op-bg-elevated)` with `var(--op-shadow-standard)`
- Fly-out border-radius: 4px

## Main Content Area

| Property | Value |
|----------|-------|
| Padding (all sides) | 16px |
| Background | `var(--op-bg-base)` = `#EDEFF3` |

### Content Cards

| Property | Value |
|----------|-------|
| Background | `var(--op-bg-container)` = `#FFFFFF` |
| Inner padding | 16px (standard) / 24px (elevated) |
| Border radius | 4px |
| Gap between cards/modules | 16px |

## Filter / Query Form Area

### Layout

- Form items arranged in a grid: typically 3-4 fields per row
- Each row contains: label + input + label + input pattern
- Label width: 80px (adjustable), right-aligned
- Input height: 32px
- Gap between form items: 16px (horizontal and vertical)

### Button Row

- Right-aligned: [Reset] [Search] buttons
- Reset button: Default style (white bg, border), with circular arrow icon
- Search button: Primary style (green bg, white text), with magnifying glass icon
- Gap between buttons: 16px

### Advanced Filter

- Collapsible section labeled "高级筛选"
- Appears below the standard filter rows
- Uses dropdown arrow to expand/collapse

## Action Toolbar (above table)

### Left Side

- [+ Add] button: Primary style (green), with plus icon
- [Download] button: Default style (white), with download arrow icon
- Gap between toolbar buttons: 16px

### Right Side

- Sort toggle icon
- Refresh icon
- [List Settings] button: Primary style, with sliders/chart icon

### Gap from toolbar to table

- Standard: **16px**

## Data Table

### Table Styles

| Property | Value |
|----------|-------|
| Header height | 48px |
| Data row height | 48px |
| Header background | `var(--op-table-header-bg)` = `#F0F0F0` |
| Border color | `var(--op-table-border)` = `#F0F0F0` |
| Hover row background | `var(--op-table-hover-bg)` = `#F9F9F9` |
| Active row background | `var(--op-table-active-bg)` = `#F5F5F5` |
| Zebra stripe background | `var(--op-table-stripe-bg)` = `#FAFAFA` (optional) |
| Text alignment | Left (default, including numbers) |
| Table outer margin | 16px from container edge |

### Sortable Columns

- Sort indicator: up/down arrows next to header text
- Active sort: arrow fills with primary color
- Common sortable columns: Login Name, Name, Department, Group Role, Status, Date

### Status Indicators

- Confirmed (转正): Green filled dot + text in primary color
- Probation (试用期): Blue filled dot + text in info color

### Action Column

- Action buttons: Text style (no background)
- Separator: vertical pipe `|` between actions
- Common actions: "修改" (Edit), "查看记录" (View Record), three-dots menu
- Gap between action buttons: 8px

## Pagination

| Property | Value |
|----------|-------|
| Position | Right-aligned |
| Total count | Left side: "共 xxx 条" |
| Page size options | 10, 20, 50, 100 per page |
| Page numbers | `< 1 2 3 ... N >` with current page highlighted in primary color |
| Jump to page | Input box with "前往" label and "页" suffix |

## Add / Edit / Detail Form Page

### Layout

- 2-column horizontal form layout
- Form label width: 80px (adjustable), right-aligned
- Required mark: red `*` placed to the left of label
- Form item vertical gap: 16px

### Form Actions

- Bottom of form: [Back] [Submit] buttons
- Back button: Default style
- Submit button: Primary style
- Gap between buttons: 16px

### Detailed Form Page Structure

```
┌──────────────────────────────────────────────────┐
│ Header Bar — height: 56px, green bg              │
├─────────┬────────────────────────────────────────┤
│         │ Breadcrumb (16px top margin)           │
│ Sidebar │ Page Title: 创建/编辑 XXX (20px/600)   │
│         │ ┌──────────────────────────────────┐   │
│         │ │ Card: Section Title (16px/600)    │   │
│         │ │ ───────────────────────────────── │   │
│         │ │ 2-column form grid (48px col gap) │   │
│         │ │ Label 80px, right-aligned         │   │
│         │ │ Required: red * left of label     │   │
│         │ │ Full-width fields (textarea, etc) │   │
│         │ └──────────────────────────────────┘   │
│         │ 16px gap                               │
│         │ ┌──────────────────────────────────┐   │
│         │ │ Card: Next Section                │   │
│         │ └──────────────────────────────────┘   │
│         │ 16px gap                               │
│         │ ┌──────────────────────────────────┐   │
│         │ │ Action Bar Card (16px padding)    │   │
│         │ │ [返回] [保存草稿] [提交]           │   │
│         │ │ Right-aligned, 16px button gap    │   │
│         │ └──────────────────────────────────┘   │
│         │ Copyright (height: 48px)               │
└─────────┴────────────────────────────────────────┘
```

## Detail / View Page

### Layout

- Same header + sidebar + breadcrumb + title structure as list page
- Title row includes action buttons on the right: [Edit] [Delete] etc.
- Content organized as read-only info cards with label: value pairs
- Label width: 120px (wider than form pages for readability)
- 2-column grid for info display
- Related data tables appear below info cards
- Card gap: 16px

### Read-only Value Display

- Label: `var(--op-text-tertiary)`, 14px/400
- Value: `var(--op-text-secondary)`, 14px/400
- Status values: colored dot + text (same as table status indicators)
- Empty values: show `--` in `var(--op-text-disabled)`

## Dashboard / Overview Page

### Layout

```
┌──────────────────────────────────────────────────┐
│ Header Bar — height: 56px, green bg              │
├─────────┬────────────────────────────────────────┤
│         │ Page Title (20px/600)                  │
│ Sidebar │ ┌──────┐ 16px ┌──────┐ 16px ┌──────┐  │
│         │ │Stat 1│       │Stat 2│       │Stat 3│  │
│         │ │24px  │       │24px  │       │24px  │  │
│         │ │pad   │       │pad   │       │pad   │  │
│         │ └──────┘       └──────┘       └──────┘  │
│         │ ┌──────────────────────────────────┐   │
│         │ │ Chart / Graph Area                │   │
│         │ │ (24px padding, min-height: 300px) │   │
│         │ └──────────────────────────────────┘   │
│         │ ┌───────────────┐ ┌────────────────┐   │
│         │ │ Recent Data   │ │ Activity Log   │   │
│         │ │ Table/List    │ │ Timeline       │   │
│         │ └───────────────┘ └────────────────┘   │
│         │ Copyright (height: 48px)               │
└─────────┴────────────────────────────────────────┘
```

### Stat Card Specs

| Property | Value |
|----------|-------|
| Layout | 3-4 per row, equal width, 16px gap |
| Inner padding | 24px |
| Number | 24px/600, `var(--op-text-primary)` |
| Label | 12px/400, `var(--op-text-tertiary)`, below number |
| Trend indicator | Green ↑ or Red ↓ with percentage, 12px |
| Icon (optional) | 40px circle, `var(--op-color-primary-bg)`, top-right |

## Empty State

| Property | Value |
|----------|-------|
| Illustration | 120x120px, centered, grayscale |
| Title | 16px/600, `var(--op-text-secondary)`, centered |
| Title margin-top | 16px from illustration |
| Description | 14px/400, `var(--op-text-tertiary)`, centered |
| Description margin-top | 8px from title |
| Action button | Primary style, centered, 16px below description |
| Container | Min-height 300px, vertically centered |

## Skeleton Loading

| Property | Value |
|----------|-------|
| Block height | Matches target (32px inputs, 48px table rows) |
| Block color | `var(--op-bg-disabled)` |
| Shimmer gradient | `var(--op-bg-disabled)` → `var(--op-bg-disabled-gray)` → `var(--op-bg-disabled)` |
| Shimmer direction | 90deg (left to right) |
| Shimmer duration | 1.5s, linear, infinite |
| Border radius | 4px |
| Block gap | Matches target spacing (16px form items, etc.) |

## Icon System

| Property | Value |
|----------|-------|
| Style | Outline/linear (1.5px stroke) |
| Reference set | Lucide icons |
| Color | `currentColor` (inherits parent text color) |

### Standard Sizes

| Size | Usage |
|------|-------|
| 14px | Inline with small text, tag icons |
| 16px | Default UI icons (buttons, inputs, pagination) |
| 20px | Sidebar menu icons, section headers |
| 24px | Large action icons, empty state |

### Rules

- Never use filled/solid style unless for status indicators (dots, badges)
- SVG elements should use `stroke="currentColor"` and `fill="none"`
- Icons must be vertically centered with adjacent text via `align-items: center`
- Icon buttons: ensure 32px x 32px minimum touch target (add padding if needed)

## Copyright Footer

| Property | Value |
|----------|-------|
| Overall height | 48px |
| Text vertical padding | 15px |
| Content | `Copyright Oceanpayment (c) 2014-{currentYear}` — use `new Date().getFullYear()` in code |
| Alignment | Center |

## Header Bar Layout

The top header bar is a 56px fixed navigation strip with a three-column internal structure.

```
┌──────────────────────────────────────────────────────────────────────┐
│ [Logo] [Greeting]     [Bell] [Help] [Settings] | [旧版] |     [🌐 CN ▾] [👤 admin ▾] │
│  ◄── left ──►         ◄──────── center (flex:1) ────────►   ◄── right ──►│
└──────────────────────────────────────────────────────────────────────┘
```

### Three-Column Structure

| Section | Content | Alignment | Notes |
|---------|---------|-----------|-------|
| Left | Logo + Greeting text | flex-start | Logo 28px circle + "Oceanpayment" (18px/600 white) + greeting (13px, 80% opacity). Max greeting width: 320px with ellipsis |
| Center | Tool buttons + separators | center (flex: 1) | Icon buttons (32x32px, transparent bg, hover: white 20% overlay). Notification badge: 16px min-width, warning color. Separators: 1px × 20px white 20%. "返回旧版" button: 28px height, white 30% border |
| Right | Language + User | flex-end | Language selector: 28px height, white 15% bg. User area: avatar (28px circle) + name (13px) + dropdown arrow |

### Internal Spacing

| Element | Gap |
|---------|-----|
| Logo to greeting | 16px |
| Tool buttons | 4px |
| Separator to adjacent elements | 4px |
| Language to user | 12px |
| Header horizontal padding | 20px |

### Z-Index

Header bar: `z-index: 200` (above sidebar at 100, to prevent overlap on scroll).

## Breadcrumb

Breadcrumb appears below the header bar, above the page title. It shows the current navigation path.

```
┌────────────────────────────────────────┐
│ Home / 商户管理 / 商户列表              │
│                                         │
│ ▲ 16px top margin from header bottom    │
│ ▲ 8px gap below breadcrumb to title     │
└────────────────────────────────────────┘
```

### Spec

| Property | Value |
|----------|-------|
| Font size | 12px |
| Color (links) | `var(--op-text-secondary)` |
| Color (current / last item) | `var(--op-text-tertiary)` |
| Separator | `/` (slash), 4px horizontal padding on each side, `var(--op-text-disabled)` |
| Hover (clickable items) | `var(--op-color-primary)`, underline |
| Last item | Plain text, not clickable |
| Max items | Show all levels; if path exceeds 4 levels, truncate middle items with `...` (clickable to expand) |
| Line height | 20px |

## Tab Navigation

Tab navigation provides page-level switching below the page title area.

### Layout

```
┌─────────────────────────────────────────────┐
│ [Icon] 订阅列表  │ [Icon] 创建订阅  │ [Icon] 持卡人  │ [Icon] 变更记录 │
│                 │ ▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁         │                 │                │
└─────────────────────────────────────────────┘
                  ▲ active indicator (2px primary underline)
```

### Tab Item Spec

| Property | Value |
|----------|-------|
| Height | 44px |
| Padding | 0 16px |
| Font size | 14px |
| Icon size | 16px (left of text, 6px gap) |
| Active color | `var(--op-color-primary)` |
| Active weight | 600 |
| Active indicator | 2px bottom border, `var(--op-color-primary)`, margin-bottom: -1px |
| Inactive color | `var(--op-text-secondary)` |
| Hover color | `var(--op-color-primary)` |
| Transition | color + border-color, 100ms ease-out |
| White space | nowrap |
| Bottom border | 1px solid `var(--op-border-split)` on the tab container |

### Container Rules

- Tab container extends to content edges: `margin: 0 -16px; padding: 0 16px`
- `overflow-x: auto` for small screens
- Background: `var(--op-bg-container)`
- Margin-bottom: 16px (to next content section)

## Responsive Layout Rules

Breakpoint definitions exist in design-tokens.md. This section specifies **what changes** at each breakpoint.

### Layout Behavior by Breakpoint

| Breakpoint | Width | Sidebar | Header | Content |
|-----------|-------|---------|--------|---------|
| xxl | ≥ 1600px | 240px expanded | Full 3-column | Max content width, form: 2-column grid |
| xl | 1200-1599px | 240px expanded | Full 3-column | Standard layout, form: 2-column grid |
| lg | 992-1199px | 64px collapsed (fly-out) | Full 3-column | `.main` margin-left: 64px, form: 2-column grid |
| md | 768-991px | Hidden (hamburger toggle) | Hide greeting + old-version | `.main` margin-left: 0, filter grid: 2-column, table: horizontal scroll |
| sm | 576-767px | Hidden | Hide tool buttons | Form: 1-column, billing cards: vertical stack, tab nav: scrollable |
| xs | < 576px | Hidden | Logo only | Form: 1-column, cards: 16px padding, hide non-essential elements |

### Sidebar Behavior

| Breakpoint | State | Width | Interaction |
|-----------|-------|-------|-------------|
| xxl–xl | Expanded | 240px | Standard navigation |
| lg | Collapsed | 64px | Icons only, hover shows fly-out menu (width: 200px, z-index: 1100, shadow) |
| md–xs | Hidden | 0 | Hamburger button in header toggles drawer overlay (z-index: 1050, backdrop: rgba(0,0,0,0.45)) |

### Table Responsive Rules

| Breakpoint | Behavior |
|-----------|----------|
| xxl–lg | Standard table, all columns visible |
| md | Horizontal scroll on table container (`overflow-x: auto`), sticky first column + action column |
| sm–xs | Card view: each row becomes a vertical card with label-value pairs |

### Filter Grid Reflow

| Breakpoint | Columns | Items per row |
|-----------|---------|---------------|
| xxl–xl | 3-4 fields per row | As designed |
| lg | 3 fields per row | Slightly narrower inputs |
| md | 2 fields per row | Full-width inputs |
| sm–xs | 1 field per row | Stacked labels above inputs |

## Error Pages

Standard structure for 403, 404, and 500 error pages.

### Layout

```
┌──────────────────────────────────────┐
│                                      │
│            [Illustration]            │
│            (200x200px)               │
│                                      │
│          Error Code (48px/700)       │
│          描述文案 (14px, tertiary)    │
│                                      │
│      [← 返回首页]  [重新加载 →]      │
│                                      │
│         Copyright Footer             │
└──────────────────────────────────────┘
```

### Page Spec

| Property | Value |
|----------|-------|
| Container | Centered, min-height: calc(100vh - 56px - 48px) |
| Illustration | 200 × 200px, grayscale SVG, centered |
| Error code | 48px, font-weight 700, `var(--op-text-primary)` |
| Description | 14px, `var(--op-text-tertiary)`, max-width 400px, centered |
| Buttons | Primary "返回首页" + Default "重新加载", 16px gap, centered |
| Button area margin-top | 24px |

### Error Types

| Code | Title | Description | Illustration Theme |
|------|-------|-------------|-------------------|
| 403 | 无访问权限 | "抱歉，您没有权限访问此页面，请联系管理员" | Lock/shield icon |
| 404 | 页面不存在 | "抱歉，您访问的页面不存在或已被移除" | Broken page/map icon |
| 500 | 服务器异常 | "服务器内部错误，请稍后重试" | Server/error icon |

## Annotated Screenshots

The `assets/` folder contains 4 screenshots of a standard list page with pixel-level annotations:

- `assets/page-layout-1.jpg` — Clean view without annotations (standard personnel list page)
- `assets/page-layout-2.jpg` — Same page, slightly different view
- `assets/page-layout-3.jpg` — Same page with sidebar fully expanded showing all menu items
- `assets/page-layout-4.jpg` — Annotated view with red boxes showing pixel measurements:
  - Sidebar width: 240px
  - Sidebar menu item spacing: 0px
  - Sidebar menu group gap: 56px
  - Content area padding: 16px
  - Filter row width: 1168px
  - Filter field gap: 16px
  - Button gap: 16px
  - Table row gap: 16px
  - Various component padding values: 272px, 32px, 48px, 836px

These screenshots serve as visual reference for implementation verification.
