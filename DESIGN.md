# Mailworks UI Design System

This document is the source of truth for the visual style of any Mailworks-branded UI.

---

## 1. Brand colors

```
Navy          #0B3B60
Deep Navy     #00233F
Indicia Pink  #E81F76
Arctic        #9DDAE7
Turquoise     #44BDA9
Graphite      #57585A
White         #FFFFFF
```

### Role mapping (the rules you actually code against)

| Role | Hex | Notes |
|---|---|---|
| Background | `#FAFAFA` | with subtle radial dot pattern (see §6) |
| Card surface | `#FFFFFF` | always pure white |
| Body text | `#00233F` (Deep Navy) | not black |
| Muted text | `#57585A` (Graphite) | for labels, sub-copy, meta |
| Border | `#E5E7EB` | default; use `#D4D4D8` on hover |
| Primary accent | `#0B3B60` (Navy) | bars, links, active states |
| Strong / dark | `#00233F` (Deep Navy) | headings, callouts, big numbers |
| Highlight | `#E81F76` (Pink) | sparingly — single accent per section |
| Tertiary chart colors | `#9DDAE7`, `#44BDA9` | only when a chart or UI element needs >5 colors |
| Muted surface | `#F4F4F5` | input bars, chip background |

### Color usage rules (read these before opening a stylesheet)

1. **The default vibe is white + greys.** Navy and Pink are accents, not the base. If you find yourself with three navy elements in one screen, you've gone too far.
2. **Pink is for emphasis only.** Roughly 2% of the visible surface. Use it for ONE thing per section: an underline on the headline stat, a callout border, an active filter — never multiple at once.
3. **Don't use Turquoise or Arctic as primary brand colors.** They're for variety only, and only when the data in the UI demands more.
4. **Never use unbranded colors** like default Tailwind blue, purple, green, orange. If a chart needs status colors (good/warn/bad), derive from brand: Turquoise for good, Pink for bad, Graphite for neutral.
5. **Charts default to single-color bars (Navy).** Multi-color is reserved for category breakdowns where colors carry information.

---

## 2. Typography

### Fonts

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Plus+Jakarta+Sans:wght@500;600;700;800&display=swap" rel="stylesheet">
```

- **Body / UI:** Inter, system-ui fallback. Weights 400/500/600/700.
- **Display / Headings:** Plus Jakarta Sans. Weights 700/800. Always with `letter-spacing: -0.02em` (or tighter for big numbers: `-0.04em`).

```css
body { font-family: 'Inter', system-ui, -apple-system, sans-serif; }
h1, h2, h3, h4 {
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0;
  color: var(--deep-navy);
}
```

### Type scale (use `clamp()` for everything)

| Element | Size |
|---|---|
| Page title (h1) | `clamp(1.75rem, 4.5vw, 2.75rem)` |
| Section title (h2) | `clamp(1.125rem, 2.5vw, 1.5rem)` |
| Card heading (h3) | `1rem` |
| KPI value | `clamp(1.75rem, 4vw, 2.25rem)` |
| Big callout number | `clamp(4rem, 16vw, 7.5rem)` |
| Body | `clamp(0.9375rem, 2vw, 1.0625rem)` |
| Eyebrow / label | `0.75rem`, uppercase, `letter-spacing: 0.12em`, weight 600 |
| Sub-label / hint | `0.8125rem`, Graphite |
| Table cell | `0.875rem` |
| Table header | `0.6875rem`, uppercase, `letter-spacing: 0.08em`, weight 600, Graphite |

### Tabular numbers

Numerical columns and counts use `font-variant-numeric: tabular-nums` so digits align.

---

## 3. Spacing & sizing

### Container

```css
.container {
  max-width: 1280px;
  margin: 0 auto;
  padding: clamp(1.25rem, 4vw, 3rem) clamp(1rem, 4vw, 1.5rem) 4rem;
}
```

### Radius scale

```css
--radius:    0.75rem;  /* default for cards, inputs */
--radius-lg: 1rem;     /* callouts, hero blocks */
```
Pills: `999px`. Type tags: `999px`. Buttons: `0.5rem`.

### Section rhythm

- Vertical gap between sections: `clamp(1.75rem, 3vw, 2.75rem)`
- Gap inside grids: `clamp(0.875rem, 2vw, 1.25rem)`
- Card padding: `clamp(1rem, 2vw, 1.5rem)` (use `1.5rem` floor for callouts)

---

## 4. Layout patterns

### Page scaffold

```html
<div class="container">
  <header class="page">
    <div class="eyebrow">Context · Audit</div>
    <h1>Page Title</h1>
    <p class="sub">One-sentence purpose statement, max ~60 chars wide.</p>
  </header>

  <!-- KPI row -->
  <section class="kpi-grid">
    <div class="card kpi">
      <div class="label">Metric name</div>
      <div class="value">1,234</div>
      <div class="hint">brief context</div>
    </div>
    <!-- repeat -->
  </section>

  <!-- callout for THE headline number -->
  <div class="callout">...</div>

  <!-- grouped charts/data -->
  <section class="section">
    <div class="section-head">
      <h2>Section title</h2>
      <div class="note">Inline subtitle on the right</div>
    </div>
    <div class="grid-2"> ... </div>
  </section>
</div>
```

### Grid: never break, always fluid

```css
.grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(420px, 100%), 1fr)); gap: clamp(0.875rem, 2vw, 1.25rem); }
.kpi-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: clamp(0.75rem, 2vw, 1rem); }
```

`auto-fit` + `minmax(min(Xpx, 100%), 1fr)` collapses naturally — avoid manual breakpoints when this works.

---

## 5. Components

### Card (default surface)

```css
.card {
  background: #FFFFFF;
  border: 1px solid #E5E7EB;
  border-radius: 0.75rem;
  padding: clamp(1rem, 2vw, 1.5rem);
  box-shadow: 0 1px 2px rgba(0, 35, 63, 0.04);
  transition: transform 0.15s ease, box-shadow 0.15s ease, border-color 0.15s ease;
}
.card:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 14px rgba(0, 35, 63, 0.06);
  border-color: #D4D4D8;
}
```

### KPI card

Stack: small uppercase label → big display number → small graphite hint. KPI value uses Plus Jakarta Sans, weight 700, color Deep Navy.

### Hero callout (the headline-stat block)

The signature pattern. Two-column: big number left, copy right. Stacks under 720px.

```css
.callout {
  background: linear-gradient(135deg, #00233F 0%, #0B3B60 100%);
  color: #FFFFFF;
  border-radius: 1rem;
  padding: clamp(1.75rem, 4vw, 3rem);
  position: relative;
  overflow: hidden;
  display: grid;
  grid-template-columns: auto 1fr;
  gap: clamp(1.5rem, 4vw, 3rem);
  align-items: center;
}
.callout::before {
  content: "";
  position: absolute; inset: 0;
  background: radial-gradient(circle at 100% 0%, rgba(232, 31, 118, 0.18), transparent 55%);
  pointer-events: none;
}
.callout > * { position: relative; }
.callout .big {
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-weight: 800;
  font-size: clamp(4rem, 16vw, 7.5rem);
  line-height: 0.95;
  letter-spacing: -0.045em;
  color: #FFFFFF;
  display: inline-block;
  border-bottom: 4px solid #E81F76;  /* the one place pink shows up */
  padding-bottom: 0.35rem;
}
@media (max-width: 720px) {
  .callout { grid-template-columns: 1fr; gap: 1rem; }
  .callout .big { font-size: clamp(3.5rem, 18vw, 5rem); }
}
```

Use a callout when the page has ONE star number. Don't use multiple per page.

### Filter pills

```css
.filter-pill {
  display: inline-flex; align-items: center; gap: 0.375rem;
  padding: 0.375rem 0.75rem;
  font-size: 0.8125rem; font-weight: 500;
  border: 1px solid #E5E7EB;
  background: #FFFFFF;
  color: #57585A;
  border-radius: 999px;
  cursor: pointer;
  transition: all 0.12s ease;
  white-space: nowrap;
}
.filter-pill:hover { border-color: #0B3B60; color: #00233F; }
.filter-pill.active {
  background: #00233F;
  border-color: #00233F;
  color: #FFFFFF;
}
.filter-pill .pill-count {
  color: #57585A;
  font-variant-numeric: tabular-nums;
  font-weight: 400;
  font-size: 0.75rem;
}
.filter-pill.active .pill-count { color: rgba(255, 255, 255, 0.7); }
```

Multi-select pattern: clicking toggles state. An "All" pill resets — active when no others are selected.

### Type tags (badges in tables)

```css
.type-tag {
  display: inline-block;
  padding: 0.125rem 0.5rem;
  font-size: 0.6875rem; font-weight: 600;
  border-radius: 999px;
  background: #F4F4F5;
  color: #57585A;
  white-space: nowrap;
}
```

### Table

- Sticky header (`thead { position: sticky; top: 0; }`)
- Hover row highlight, cursor pointer if row is clickable
- Right-most narrow column with `↗` icon hints clickability
- Folder paths use monospace at `0.75rem`, Graphite, with `word-break: break-word`
- Table sits inside `.table-wrap` (border + radius + overflow hidden) → optional `.filter-bar` and `.table-controls` rows up top → `.table-scroll` (max-height + overflow auto) wraps the table itself

```css
.table-wrap { border: 1px solid #E5E7EB; border-radius: 0.75rem; background: #FFFFFF; overflow: hidden; }
.table-scroll { max-height: 560px; overflow: auto; }
table { width: 100%; border-collapse: collapse; font-size: 0.875rem; }
th, td { text-align: left; padding: 0.75rem 1rem; border-bottom: 1px solid #E5E7EB; vertical-align: top; }
th { font-weight: 600; color: #57585A; font-size: 0.6875rem; text-transform: uppercase; letter-spacing: 0.08em; background: #F4F4F5; }
tbody tr { cursor: pointer; transition: background 0.1s ease; }
tbody tr:hover { background: #F4F4F5; }
```

### Form inputs

```css
input[type="search"], input[type="text"] {
  padding: 0.5rem 0.75rem;
  font: inherit; font-size: 0.875rem;
  border: 1px solid #E5E7EB;
  background: #FFFFFF;
  border-radius: 0.5rem;
  color: #00233F;
  outline: none;
  transition: border-color 0.15s ease, box-shadow 0.15s ease;
}
input:focus {
  border-color: #0B3B60;
  box-shadow: 0 0 0 3px rgba(11, 59, 96, 0.12);  /* navy alpha-12 ring */
}
```

Focus ring is always Navy at 12% alpha, 3px wide. Never the browser default blue.

---

## 6. Background pattern

Soft radial dot grid on `#FAFAFA`. Subtle — not in your face.

```css
body {
  background-color: #FAFAFA;
  background-image: radial-gradient(rgba(87, 88, 90, 0.12) 1px, transparent 1px);
  background-size: 32px 32px;
}
```

Don't use this on dark surfaces (callouts, modals).

---

## 7. Charts (Chart.js)

```js
Chart.defaults.font.family = "'Inter', system-ui, sans-serif";
Chart.defaults.color = '#57585A';
Chart.defaults.borderColor = '#E5E7EB';
```

### Bar charts

- **Single color: Navy `#0B3B60`.**
- Border radius `4`, `barThickness: 'flex'`, `maxBarThickness: 20`.
- Horizontal (`indexAxis: 'y'`) for category lists; vertical otherwise.
- X-axis grid: `#F1F5F9`. Y-axis grid: hidden.
- Y-axis tick color: Deep Navy, weight 500.

### Donuts

- `cutout: '62%'`
- `borderWidth: 2`, `borderColor: '#FFFFFF'` (white separators between slices)
- Legend right side, `boxWidth: 10`, `padding: 12`, font 12px
- Palette ordering for categorical data:
  ```
  Navy → Pink → Arctic → Deep Navy → Graphite → Turquoise → tinted variants
  ```
- For status/audit donuts (e.g., good/warn/bad) use a restrained 3-color palette with brand colors: Turquoise (good), Graphite (neutral), Pink (alert).

### What NOT to do

- No 3D, shadows, or gradient fills on bars.
- No animation on dashboards meant for screenshot/print.
- No legend on single-series bars.

---

## 8. Responsive

- Use `clamp()` on every font-size, padding, and gap. Manual breakpoints are a fallback, not the default.
- Hard breakpoint at **720px**: callout collapses to single column, filter bars wrap.
- Hard breakpoint at **640px**: tighter table cells, smaller pill counts, reduced font-sizes.
- Test at 360px (small mobile), 768px (tablet), 1280px (laptop), 1920px (large desktop).

---

## 9. Motion

- All transitions: `0.15s ease` (cards, links, focus states).
- Pill toggles: `0.12s ease` (snappier).
- Row hover: `0.1s ease` (snappiest, since it's high-frequency).
- No bounces, no springs, no parallax. The look is calm, not animated.

---

## 10. Scrollbars

```css
::-webkit-scrollbar { width: 8px; height: 8px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb { background: rgba(87, 88, 90, 0.3); border-radius: 4px; }
::-webkit-scrollbar-thumb:hover { background: rgba(87, 88, 90, 0.5); }
```

---

## 11. CSS variable boilerplate

Drop this at the top of any new stylesheet to inherit the system:

```css
:root {
  --navy: #0B3B60;
  --deep-navy: #00233F;
  --pink: #E81F76;
  --arctic: #9DDAE7;
  --turquoise: #44BDA9;
  --graphite: #57585A;

  --bg: #FAFAFA;
  --card: #FFFFFF;
  --fg: #00233F;
  --muted-fg: #57585A;
  --muted: #F4F4F5;
  --border: #E5E7EB;
  --border-strong: #D4D4D8;

  --radius: 0.75rem;
  --radius-lg: 1rem;
}
```

---

## 12. Quick checklist before shipping a new UI

- [ ] Inter + Plus Jakarta Sans loaded
- [ ] Background `#FAFAFA`
- [ ] All text: Deep Navy or Graphite — no pure black
- [ ] At most ONE Pink element per section
- [ ] All cards have white bg, soft border, hover lift
- [ ] All sizes use `clamp()` — no fixed `px` for fonts/padding above mobile
- [ ] Tables: sticky headers, hover state, row click → external link in new tab
- [ ] Filter UIs use pills (not dropdowns) when category count is reasonable (<20)
- [ ] Charts: single-color bars (Navy), donuts use brand-led palette
- [ ] Focus rings are Navy alpha-12, never browser default
- [ ] Tested at 360 / 768 / 1280 viewport widths
- [ ] No emoji, no icons that aren't ↗ or → for affordance hints
- [ ] Tone: terse, declarative copy. No marketing fluff.

---

