# Components Reference

The microsite templates inherit a shared component vocabulary. Every component reads from CSS variables defined in `:root`. Change `brand.json` once, every component restyles automatically.

This file documents the components for anyone wanting to **modify** the templates or **add** new ones.

---

## CSS Variables (from brand.json)

Every template starts with this `:root` block (with `{{TOKEN}}` replaced by values from brand.json):

```css
:root {
  --bg: <COLOR_BG>;                 /* page background */
  --surface: <COLOR_CARD_BG>;        /* card backgrounds */
  --border: <COLOR_CARD_BORDER>;     /* hairline borders */
  --accent: <COLOR_ACCENT>;          /* brand pop color */
  --accent-glow: <COLOR_ACCENT_GLOW>; /* soft halos */
  --text: <COLOR_TEXT_PRIMARY>;      /* main text */
  --text-secondary: <TEXT_SECONDARY>;
  --text-muted: <TEXT_MUTED>;
  --text-dim: <TEXT_DIM>;
  --dark-bg: <COLOR_DARK_BG>;        /* dark inversions */
  --dark-text: <COLOR_DARK_TEXT>;
  --heading-font: '<FONT_HEADING>', sans-serif;
  --body-font: '<FONT_BODY>', Georgia, serif;
  --heading-weight: <FONT_HEADING_WEIGHT>;
}
```

If you write a new component, **always** reference these variables - never hardcode hex colors. That is what keeps the brand swap working.

---

## Core Components

### prospect-badge
"Prepared for {{COMPANY}}" pill. Top of every personalized page.

```html
<div class="prospect-badge">Prepared for {{COMPANY}}</div>
```

```css
.prospect-badge {
  font-family: var(--heading-font);
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 2.5px;
  text-transform: uppercase;
  color: var(--accent);
  display: inline-block;
  padding: 6px 16px;
  border: 2px solid var(--accent);
  border-radius: 4px;
}
```

### callout
Left-bordered insight block. Use to lead with a research-driven observation.

```html
<div class="callout">{{INSIGHT_TEXT}}</div>
```

```css
.callout {
  background: var(--surface);
  border: 1px solid var(--border);
  border-left: 3px solid var(--accent);
  padding: 20px 24px;
  border-radius: 0 6px 6px 0;
  font-size: 15px;
  line-height: 1.7;
  color: var(--text-secondary);
  font-style: italic;
}
```

### two-col
Side-by-side cards for "Today vs The gap" or "Current vs Proposed".

```html
<div class="two-col">
  <div class="col-card">
    <div class="highlight-bar"></div>
    <div class="col-label">{{LEFT_LABEL}}</div>
    <div class="col-title">{{LEFT_TITLE}}</div>
    <p class="col-text">{{LEFT_TEXT}}</p>
  </div>
  <div class="col-card">...</div>
</div>
```

### step-card with detail-list
Numbered approach steps. Three-detail bullet list inside.

```html
<div class="step">
  <div class="step-header">
    <span class="step-badge">Step 1</span>
    <span class="step-title">{{TITLE}}</span>
  </div>
  <div class="step-card">
    <div class="highlight-bar"></div>
    <p class="step-description">{{DESCRIPTION}}</p>
    <ul class="detail-list">
      <li>{{DETAIL_1}}</li>
      <li>{{DETAIL_2}}</li>
      <li>{{DETAIL_3}}</li>
    </ul>
  </div>
</div>
```

### connector
Visual transition between steps with a label.

```html
<div class="connector">
  <div class="connector-line">
    <div class="connector-pipe"></div>
    <span class="connector-label">{{TRANSITION_TEXT}}</span>
    <div class="connector-pipe"></div>
  </div>
</div>
```

### stat-grid
Three-column metric display. Headline numbers in accent color.

```html
<div class="stat-grid">
  <div class="stat-card">
    <div class="stat-value">{{VALUE}}</div>
    <div class="stat-label">{{LABEL}}</div>
    <div class="stat-sub">{{DETAIL}}</div>
  </div>
  ...
</div>
```

### cta-block
Dark-background call-to-action at end of page.

```html
<div class="cta-block">
  <div class="cta-label">Next step</div>
  <div class="cta-headline">{{CTA_HEADLINE}}</div>
  <p class="cta-text">{{CTA_TEXT}}</p>
</div>
```

---

## Layout Patterns

### classic.html
Container-based, `max-width: 820px`, centered. Best for read-through narrative.

### bold.html
Full-width hero, alternating sections, larger type. Best for high-impact pitches.

### case-study.html
Hero band + floating stat island + body + dark results section + CTA strip. Best for results-led "what we did for similar company" pitches.

---

## Adding a New Template

1. Copy an existing template (e.g., `classic.html`) as a starting point
2. Keep the `:root` block - all brand tokens map there
3. Define all colors as `var(--*)` references - no hardcoded hex
4. Use `{{TOKEN}}` for all replaceable content
5. Document the tokens at the top of the new template in an HTML comment
6. Add it to the table in `SKILL.md` under "Trigger Modes"

---

## Responsive Behavior

All templates collapse to single-column layout below 640px:

```css
@media (max-width: 640px) {
  .container { padding: 40px 24px 60px; }
  .two-col, .stat-grid { grid-template-columns: 1fr; }
}
```

If you add new grids, repeat this collapse rule for them.
