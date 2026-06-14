# Component Interaction Specification

Complete interaction behavior rules for Oceanpayment UI components. Covers states, input devices, feedback mechanisms, and animation.

## Core Principles

1. **Consistency**: Same component must behave identically across all pages and scenarios
2. **Feedback**: Every user action must produce a response (visual, tactile, or animated)
3. **Accessibility**: Must support mouse, touch, keyboard, and screen reader users

## Global Element States

All interactive elements (buttons, links, cards, inputs) must define these 6 states:

### Normal (Default)

- Standard color values per design tokens
- Can respond to all events
- This is the baseline appearance

### Hover (Mouse Enter — Desktop Only)

- Visual: brightness increase, or add shadow, or background color change
- Must revert to Normal on mouse leave
- Does NOT apply on touch devices
- Transition: 100-200ms with `ease-out`

### Active (MouseDown / TouchStart)

- Visual: brightness decrease, or inner shadow, or `transform: scale(0.98)`
- On release: triggers Click if cursor is still within element, otherwise reverts to Normal/Hover
- This is the "pressed" moment before the action fires

### Focus (Keyboard Tab / Input Active)

- **Must** show a visible Focus Ring (outline or glow effect)
- Focus ring color: primary color with opacity (`var(--op-color-primary-bg-hover)`)
- Responds to keyboard events: Enter, Space
- Never remove `outline` without providing an alternative focus indicator

### Disabled (Not Operable)

- Visual: grayed out, `opacity: 0.3` to `0.5`, `cursor: not-allowed`
- **Does NOT** respond to Hover, Click, or keyboard events
- Tooltip on hover is optional but recommended to explain why it's disabled

### Loading (Processing)

- Show spinner or maintain original dimensions with loading indicator
- Text may change to "提交中..." or similar
- **Automatically enters Disabled state** to prevent duplicate submissions
- Must maintain the same width/height to prevent layout shift

## Mouse & Touch Interaction

### Click Target Sizes

| Context | Minimum Size | Implementation |
|---------|-------------|----------------|
| Mobile touch target | 44px x 44px | Expand via `padding` or `::after` pseudo-element if icon is visually small |
| Desktop button | min-height 32px | Standard button height |
| Desktop icon button | 32px x 32px | Visible icon + padding to reach 32px |

### Trigger Mechanism

- Business logic triggers on `mouseup` (desktop) or `touchend` (mobile)
- User can cancel by pressing down then moving cursor/finger outside the element before release
- This is the standard OS behavior and must be preserved

### Long Press / Right Click

- Not used for standard interactions
- Right-click context menus are not part of the standard component set

## Keyboard Accessibility

### Tab Order

- All interactive elements must be reachable via `Tab` key
- Tab order must follow logical/visual reading order (top-to-bottom, left-to-right)
- Use `tabindex="0"` for custom interactive elements
- Use `tabindex="-1"` for programmatically focusable but not tab-navigable elements

### Key Bindings

| Key | Scope | Action |
|-----|-------|--------|
| `Enter` | Button, Link, Form | Trigger action / submit form |
| `Esc` | Modal, Dropdown, Popover | Close / dismiss / cancel |
| `Space` | Checkbox, Radio, Switch | Toggle checked/active state |
| `Arrow Up/Down` | Select, Dropdown menu | Navigate options |
| `Arrow Left/Right` | Tabs, Slider | Switch tabs / adjust value |
| `Home` | Select, List | Jump to first item |
| `End` | Select, List | Jump to last item |

### Focus Management

- When a modal opens: move focus to the first focusable element inside the modal
- When a modal closes: return focus to the element that triggered the modal
- When a dropdown opens: move focus to the first/selected option
- Error fields in forms: auto-focus the first error field after submission

## Component-Specific Interactions

### Button

**Debounce / Throttle:**
- All click-triggered API calls must have 300-500ms debounce or throttle
- Implementation: disable button immediately on click, re-enable on API response or timeout

**Loading Feedback:**
- If API response takes > 200ms, button must enter Loading state
- Loading state: show spinner icon + change text to "提交中..." / "查询中..."
- On success: show success toast, revert button to Normal
- On error: show error message, revert button to Normal

**Button Group Behavior:**
- Primary action on left, secondary on right
- In form footer: [Back/Cancel] [Submit] — Submit is primary
- In table toolbar: [+ Add] [Download] — Add is primary

### Form

**Validation Timing:**

| Validation Type | Trigger | Example |
|----------------|---------|---------|
| Format validation | `onBlur` (loss of focus) | Email format, phone number format |
| Real-time awareness | `onChange` (during input) | Password strength, character count |
| Required check | `onBlur` + `onSubmit` | Required field empty |
| Full validation | Submit button click | All rules checked at once |

**Error Handling:**
- Error message appears below the field in red (`var(--op-color-error)`)
- After submit with errors: auto-scroll page to first error field and set focus on it
- Error message disappears when user corrects the input and triggers the validation event again

**Clear Button:**
- On mobile: input fields show a clear (X) button on the right side when focused AND has content
- On desktop: clear button is optional (follow Ant Design default behavior)

**Form Submission:**
- Submit button enters Loading state immediately on click
- All form fields become read-only during submission
- On success: show success toast, navigate back or reset form
- On failure: show error toast, re-enable form for editing

### Switch

**States:**

| State | Track Color | Knob Position |
|-------|------------|---------------|
| Off (default) | `var(--op-border-base)` | Left (2px from edge) |
| On (active) | `var(--op-color-primary)` | Right (translateX) |
| Hover | Track opacity 0.85 | — |
| Focus | Focus ring (`var(--op-focus-ring-strong)`) | — |
| Disabled | `opacity: 0.4`, `cursor: not-allowed`, `pointer-events: none` | — |

**Interaction:**
- Click or Space/Enter to toggle
- Transition: 200ms ease-out for both track color and knob position
- No debounce needed (local state change, no API call)
- When controlling async state: show loading spinner on knob during API call, revert on failure

### Card

**States:**
- Static cards: No hover/active states, just Normal appearance
- Clickable cards (e.g., plan selection): Normal → Hover (border-color change, subtle bg tint) → Active (scale 0.98) → Focus (focus ring) → Selected (primary border + bg + checkmark)

**Selectable Card Pattern:**
- Border: 1px solid `var(--op-border-base)` → hover: `var(--op-color-primary-light)` → selected: `var(--op-color-primary)` with `box-shadow: 0 0 0 1px var(--op-color-primary)`
- Background: white → hover: `var(--op-color-primary-bg-lightest)` → selected: `var(--op-color-primary-bg)`
- Selection indicator: checkmark circle in top-right corner, appears on selection
- Must support keyboard: Tab to focus, Space/Enter to select, Arrow keys to navigate between cards

### Empty State

- No interactive states unless an action button is present
- Action button follows standard button rules (debounce, loading, etc.)
- Illustration should NOT animate (static image to avoid distraction)
- If data is loading: show Skeleton instead of Empty State
- Empty State appears only AFTER loading completes with zero results

### Modal & Dialog

**Background Lock:**
- When modal appears: set `body { overflow: hidden }` to prevent background scrolling
- Store original scroll position and restore on close
- Overlay/backdrop: semi-transparent black (`rgba(0,0,0,0.45)`)

**Close Mechanisms:**

| Modal Type | Close (X) | Click Backdrop | Press Esc |
|-----------|-----------|----------------|-----------|
| Normal info/confirm | Yes | Yes | Yes |
| Form with unsaved data | Yes | **No** | Yes (with confirm) |
| Critical operation (delete) | Yes | **No** | No (must click button) |

**Layer Management:**
- Stack order: Page Content < Drawer < Modal < Toast < Tooltip
- Multiple modals: each new modal stacks above the previous
- Backdrop for each layer uses `$z-index-modal-backdrop`

**Transition:**
- Appear: fade-in backdrop + scale-up modal, 300ms, `ease-out`
- Disappear: fade-out backdrop + scale-down modal, 200ms, `ease-in`

### Dropdown / Select

**Open/Close:**
- Click select box to toggle dropdown
- Click outside the dropdown to close
- Press Esc to close
- Arrow keys to navigate options when open

**Mobile Adaptation:**
- On screens < 768px (md breakpoint): convert dropdown to Action Sheet (bottom slide-up panel) or native Picker
- Action Sheet: shows options as large touch-friendly list items
- Picker: native scroll wheel selector (iOS/Android)

### Breadcrumb

**Interaction:**
- Each path segment (except the last) is a clickable link
- Clickable items: hover shows primary color + underline
- Last item: plain text, `cursor: default`, no hover effect
- Separator `/` is purely visual, not interactive

**Truncation:**
- When breadcrumb exceeds 4 levels, middle items collapse into `...`
- Clicking `...` expands the full path temporarily (popover or inline)
- "Home" (first item) is always visible

**Accessibility:**
- Use `<nav aria-label="Breadcrumb">` wrapper
- Last item has `aria-current="page"`
- Keyboard: Tab through each link, Enter to navigate

### Pagination

**Keyboard Navigation:**

| Key | Action |
|-----|--------|
| `Tab` | Move focus between pagination elements (prev, page numbers, next, jump input) |
| `Enter` | Navigate to focused page |
| `Arrow Left` | Focus previous page number |
| `Arrow Right` | Focus next page number |
| `Home` | Focus first page |
| `End` | Focus last page |

**Interaction:**
- Current page: primary color, `font-weight: 600`, not clickable (already active)
- Page number buttons: min-width 32px, height 32px, centered text
- Prev/Next arrows: disabled on first/last page (`opacity: 0.4`, `cursor: not-allowed`)
- Page size dropdown: standard Select component, changes re-render table immediately
- Jump-to-page input: numeric only, Enter to jump, auto-clear after navigation
- Total count: displayed left-aligned, `var(--op-text-tertiary)`, 12px

**Accessibility:**
- Use `<nav aria-label="Pagination">` wrapper
- Current page: `aria-current="page"`
- Disabled prev/next: `aria-disabled="true"`
- Each page button: `aria-label="Page N"`

## Feedback System

### Feedback Types

| Type | Auto-dismiss | Blocking | Position | Use Cases |
|------|-------------|----------|----------|-----------|
| Toast (轻提示) | 2-4 seconds | No | Top-center | Operation success, minor warnings, quick info |
| Message (全局提示) | Auto or manual | Partial (pushes content) | Top of page | System notifications, longer messages |
| Modal (对话框) | Must click button | Yes (full) | Center screen | Confirm delete, critical decisions, system errors |
| Skeleton (骨架屏) | Until loaded | No | Inline | First page load, major content area transitions |
| Popover (气泡) | Manual (click outside) | No | Near trigger element | Supplementary info, filter panels, details |

### Toast Specifics

- Success toast: green checkmark icon + message
- Error toast: red X icon + message
- Warning toast: orange warning icon + message
- Info toast: blue info icon + message
- Duration: 2s for success, 4s for warning/error
- Multiple toasts stack vertically with 8px gap

### Modal Specifics

- Always show close (X) button in top-right
- Footer buttons: right-aligned
- Primary action button (Confirm/Submit) is rightmost
- Cancel/secondary button is to the left of primary
- Destructive action confirmation: show red Danger button + explicit warning text

## Animation Specification

### Philosophy

Motion is used to **explain interface changes**, not for decoration. Every animation should answer: "What changed and why?"

### Duration Guidelines

| Category | Duration | Examples |
|----------|----------|----------|
| Micro-interactions | 100-200ms | Hover color change, button press, checkbox toggle, tooltip appear |
| Medium animations | 200-300ms | Dropdown open/close, toast slide-in, popover appear |
| Large animations | 300-400ms | Modal show/hide, drawer slide, sidebar collapse, page transition |

### Easing Functions

| Function | When to Use | CSS Value |
|----------|-------------|-----------|
| `ease-out` | Element **entering** / appearing | Fast start, decelerate to stop |
| `ease-in` | Element **leaving** / disappearing | Accelerate away from view |
| `ease-in-out` | **Symmetric** transitions (default) | Smooth start and end |
| `linear` | **Continuous** animations only | Loading spinners, progress bars |

### Reduced Motion

When user has `prefers-reduced-motion` enabled in OS settings:

```css
@media (prefers-reduced-motion: reduce) {
  /* Disable displacement animations */
  /* Keep only opacity fades */
  /* Duration: max 100ms */
}
```

- Disable: slide, scale, translate animations
- Keep: opacity fade in/out
- Reduce all durations to max 100ms
- Loading spinners: reduce to subtle pulse instead of rotation

## DatePicker

### Single Date

- Trigger: click input field to open calendar panel
- Input format: `YYYY-MM-DD` (display), ISO string (data)
- Calendar panel: single month view, previous/next month arrows, year/month selector
- Selected date: filled circle in primary color
- Today: outlined circle in primary color
- Disabled dates: gray text, `cursor: not-allowed`, no hover effect
- Close: click selected date, click outside, or press Esc

### Date Range

- Two input fields side by side: `[Start Date] — [End Date]`
- Separator: em dash `—` with 8px horizontal padding
- Open: click either field opens dual-calendar panel (2 months side by side)
- Range highlight: dates between start and end get `var(--op-color-primary-bg)` background
- Start/end dates: filled circle in primary color
- Hover preview: when selecting end date, hover shows preview of range with lighter background
- Validation: end date must be >= start date; selecting invalid date auto-corrects

### Interaction

| Property | Value |
|----------|-------|
| Input height | 32px |
| Panel width | 280px (single) / 560px (range) |
| Panel z-index | 1000 (dropdown level) |
| Animation | Panel: slide-down 200ms ease-out |
| Quick options | Optional preset buttons: "今天", "最近7天", "最近30天" above calendar |
| Keyboard | Arrow keys navigate dates, Enter selects, Esc closes |

## FileUpload

### Trigger Area

Two modes supported:

| Mode | Visual | Interaction |
|------|--------|-------------|
| Click upload | Button style (primary or default) with upload icon + "上传文件" text | Click to open file picker |
| Drag & drop | Dashed border area (200px min-height), upload cloud icon + "拖拽文件到此处，或点击上传" | Drag files into area or click to open picker |

### Drag State

| State | Border | Background |
|-------|--------|------------|
| Default | `1px dashed var(--op-border-base)` | transparent |
| Drag over | `2px dashed var(--op-color-primary)` | `var(--op-color-primary-bg)` |
| Disabled | `1px dashed var(--op-border-base)` | `var(--op-bg-disabled)`, `cursor: not-allowed` |

### File List

After upload, files appear in a list below the trigger area:

| Property | Value |
|----------|-------|
| Item height | 40px |
| Item layout | `[Icon] filename (size)  [Progress/status]  [Delete X]` |
| Icon | File type icon (16px), color by extension |
| Filename | 14px, `var(--op-text-regular)`, max-width with ellipsis |
| File size | 12px, `var(--op-text-tertiary)` |
| Delete button | Text-style X, 16px, hover: error color |

### Upload States

| State | Visual | Behavior |
|-------|--------|----------|
| Uploading | Progress bar (primary color) replacing filename area, percentage text | Cannot delete during upload |
| Success | Green checkmark icon, filename in regular color | Can preview, download, or delete |
| Error | Red X icon, filename in error color, "重试" link | Can retry or delete |

### Constraints

- File type restrictions: show accepted types in hint text below trigger (e.g., "支持 .jpg, .png, .pdf，单个文件不超过 10MB")
- Max file count: disable trigger when limit reached, show "已达上限" tooltip
- Error messages: "文件格式不支持", "文件大小超过限制", "上传失败，请重试"

## Tag

### Standard Tag

| Property | Value |
|----------|-------|
| Height | 22px (small) / 28px (default) |
| Padding | 0 8px (small) / 0 12px (default) |
| Border radius | 4px |
| Font size | 12px (small) / 14px (default) |
| Gap (between tags) | 8px |

### Color Variants

Tags use semantic background tokens with matching text and border colors:

| Variant | Background | Text | Border |
|---------|-----------|------|--------|
| Default | `var(--op-bg-disabled)` | `var(--op-text-secondary)` | `var(--op-border-base)` |
| Success | `var(--op-color-primary-bg)` | `var(--op-color-primary)` | `var(--op-color-primary-disabled)` |
| Warning | `var(--op-color-warning-bg)` | `var(--op-color-warning)` | `rgba(255,140,0,0.2)` |
| Error | `var(--op-color-error-bg)` | `var(--op-color-error)` | `rgba(247,52,17,0.2)` |
| Info | `var(--op-color-info-bg)` | `var(--op-color-info)` | `rgba(73,124,226,0.2)` |

### Closable Tag

- Shows an X icon (12px) on the right side
- X hover: `var(--op-text-primary)`
- Click X: tag shrinks with 200ms ease-in fade-out, then removes from DOM
- After removal: optional callback for parent component

### Status Dot + Text Pattern

For table/list status display (e.g., "已转正", "试用期"):

| Property | Value |
|----------|-------|
| Dot size | 6px circle |
| Dot to text gap | 6px |
| Active status | Green dot (`var(--op-color-primary)`) + primary text |
| Pending status | Blue dot (`var(--op-color-info)`) + info text |
| Disabled status | Gray dot (`var(--op-text-disabled)`) + disabled text |

## Best Practices Summary

### Code Standards

- Use semantic HTML tags (`<button>`, `<input>`, `<nav>`, `<main>`)
- CSS class names: lowercase + kebab-case (e.g., `form-item`, `data-table`)
- Component names: PascalCase (e.g., `DataTable`, `FormInput`)
- Variables and methods: camelCase (e.g., `handleSubmit`, `isVisible`)

### Performance

- Images: use WebP format with fallback (JPEG/PNG)
- Lazy load: non-first-screen images and heavy components
- Use debounce/throttle for scroll, resize, and input events
- Component nesting: keep under 5 levels deep
- Virtual scrolling: use for tables/lists with > 100 rows

### Accessibility

- Keyboard: all actions available via keyboard (no mouse-only interactions)
- Images: provide meaningful `alt` text
- Forms: associate every `<input>` with a `<label>`
- Color contrast: minimum 4.5:1 ratio for text, 3:1 for large text and UI components
- Focus: never set `outline: none` without providing a visible alternative
- ARIA: use `aria-label`, `aria-expanded`, `aria-selected` for custom components
