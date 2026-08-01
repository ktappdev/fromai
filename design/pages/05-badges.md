# Badges — Treatment Doc

## Current State

Badge catalog with summary stats row, grouped into Earned / In Progress / Locked sections. Featured "next up" badge with progress bar. Grid of badge cards with icon, name, description, progress.

## Visual Treatment

### Page Heading

```css
h1 {
  color: #238636;
  font-size: 1.1rem;
  margin: 0;
}
h1::before { content: '$ '; }
.subtitle {
  font-size: 0.75rem;
  color: #8b949e;
  margin: 4px 0 24px;
}
```

### Summary Stats Row

```css
.stats-row {
  display: flex;
  gap: 12px;
  margin-bottom: 4px;
}
.stat-card {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 4px;
  background: #0d1117;
  border: 1px solid #30363d;
  border-radius: 4px;
  padding: 16px;
  transition: border-color 0.15s;
}
.stat-card:hover { border-color: #238636; }
```

### Section Headings

```css
h2 {
  color: #238636;
  font-size: 0.85rem;
  margin: 28px 0 12px;
}
h2::before { content: '$ '; }
```

### Badge Grid

```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 12px;
}
```

### Badge Card Base

```css
.card {
  display: flex;
  flex-direction: column;
  border-radius: 4px;
  animation: fadeUp 0.3s ease both;
}
.card-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 10px;
}
.card-icon { font-size: 1.3rem; line-height: 1; }
.card-name {
  font-size: 0.8rem;
  color: #e2e8f0;
  margin: 0 0 4px;
  font-weight: 600;
}
.card-desc {
  font-size: 0.7rem;
  color: #8b949e;
  margin: 0 0 10px;
  line-height: 1.4;
  flex: 1;
}
```

### Earned Badges

```css
.earned-card {
  background: #0d1117;
  border: 1px solid #238636;
  border-left: 3px solid #238636;
  padding: 16px;
  transition: border-color 0.2s, transform 0.2s, box-shadow 0.2s;
}
.earned-card:hover {
  border-color: #3fb950;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(35, 134, 54, 0.15);
}
.earned-pill {
  background: rgba(35, 134, 54, 0.15);
  color: #3fb950;
  padding: 4px 10px;
  border-radius: 3px;
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 0.5px;
}
```

### Featured "Next Up" Badge

```css
.featured {
  background: #0d1117;
  border: 2px solid #238636;
  border-left: 4px solid #238636;
  border-radius: 4px;
  padding: 20px;
  margin-bottom: 12px;
  animation: fadeUp 0.3s ease both;
}
.featured-top {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 6px;
}
.featured-icon { font-size: 1.8rem; line-height: 1; }
.featured-name {
  font-size: 0.95rem;
  color: #e2e8f0;
  font-weight: 700;
  margin: 0;
}
.featured-desc {
  font-size: 0.75rem;
  color: #8b949e;
  margin: 0 0 14px;
  line-height: 1.4;
}
.next-label {
  display: block;
  font-size: 0.65rem;
  color: #238636;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 6px;
}
```

### Progress Bars

```css
.bar-row {
  display: flex;
  align-items: center;
  gap: 8px;
}
.progress-bar {
  flex: 1;
  height: 6px;
  background: #21262d;
  border-radius: 2px;
  overflow: hidden;
}
.progress-fill {
  height: 100%;
  background: #58a6ff;
  border-radius: 2px;
  transition: width 0.4s;
}
.progress-fill-blue { background: #58a6ff; }
.progress-text {
  font-size: 0.65rem;
  color: #8b949e;
  flex-shrink: 0;
  min-width: 36px;
  text-align: right;
}
.featured-bar { height: 8px; border-radius: 3px; }
.featured-fill { background: #238636; border-radius: 3px; }
.featured-progress-text {
  font-size: 0.8rem;
  color: #e2e8f0;
  font-weight: 700;
  flex-shrink: 0;
  text-align: right;
  min-width: 44px;
}
```

### In-Progress Cards

```css
.progress-card {
  background: #161b22;
  border: 1px solid #30363d;
  padding: 14px;
  transition: border-color 0.15s;
}
.progress-card:hover { border-color: #58a6ff; }
```

### Locked Cards

```css
.locked-card {
  background: #161b22;
  border: 1px solid #21262d;
  padding: 14px;
  transition: border-color 0.15s;
}
.locked-card:hover { border-color: #30363d; }
.locked-icon {
  opacity: 0.3;
  filter: grayscale(1);
  transform: scale(0.9);
  transition: opacity 0.15s;
}
.locked-card:hover .locked-icon { opacity: 0.5; }
.locked-name { color: #6e7681; }
.locked-desc { color: #484f58; }
.locked-label {
  font-size: 0.7rem;
  color: #484f58;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}
```

### Empty State (Hero)

Same pattern as stats page — dashed border, centered, icon + text + CTA.

## CSS Patterns

```css
/* Staggered card animation */
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}
.card { animation: fadeUp 0.3s ease both; }
```

## Interactive States

- Earned cards: hover → green border + lift + shadow
- In-progress cards: hover → blue border
- Locked cards: hover → slightly brighter border, icon opacity increase
- Featured: no hover (already highlighted)

## New Components

- `BadgeCard` — reusable badge display with earned/progress/locked variants
- `ProgressBar` — terminal-style progress bar

## Mobile

- Stats row: `flex-direction: column`
- Grid: `grid-template-columns: 1fr`
- Featured: full width, reduced padding
