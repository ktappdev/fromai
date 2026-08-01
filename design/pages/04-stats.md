# Stats — Treatment Doc

## Current State

Data dashboard with: summary stat cards (streak, level/XP, completed, badges), activity heatmap (GitHub-style), grade distribution bars, language pills, recent tasks list. Max-width 800px.

## Visual Treatment

### Page Heading

```css
h1 {
  color: #238636;
  font-size: 1.1rem;
  margin: 0 0 24px;
}
h1::before { content: '$ '; }
```

### Summary Stat Cards

**Grid layout:**
```css
.summary-row {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
  margin-bottom: 24px;
}
```

**Card:**
```css
.stat-card {
  background: #0d1117;
  border: 1px solid #30363d;
  border-radius: 4px;
  padding: 16px;
  display: flex;
  flex-direction: column;
  gap: 4px;
  transition: border-color 0.15s;
}
.stat-card:hover { border-color: #238636; }
```

**Icon:**
```css
.stat-icon { font-size: 1.5rem; line-height: 1; }
```

**Value:**
```css
.stat-value {
  font-size: 1.1rem;
  color: #e2e8f0;
  font-weight: 700;
}
```

**Label:**
```css
.stat-label {
  font-size: 0.7rem;
  color: #8b949e;
}
```

**XP Progress Bar:**
```css
.xp-bar {
  height: 4px;
  background: #21262d;
  border-radius: 2px;
  overflow: hidden;
  margin: 2px 0;
}
.xp-fill {
  height: 100%;
  background: #238636;
  border-radius: 2px;
  transition: width 0.4s;
}
.xp-meta {
  font-size: 0.65rem;
  color: #58a6ff;
}
```

### Section Cards

```css
.card {
  background: #0d1117;
  border: 1px solid #30363d;
  border-radius: 4px;
  padding: 18px 20px;
  margin-bottom: 16px;
  transition: border-color 0.15s;
}
.card:hover { border-color: #238636; }
.card h2 {
  color: #238636;
  font-size: 0.85rem;
  margin: 0 0 12px;
}
.card h2::before { content: '$ '; }
```

### Activity Heatmap

**Grid:**
```css
.heatmap {
  display: flex;
  gap: 2px;
  overflow-x: auto;
  padding-bottom: 4px;
}
.heatmap-grid { display: flex; gap: 2px; }
.heatmap-week { display: flex; flex-direction: column; gap: 2px; }
```

**Cells:**
```css
.heatmap-cell {
  width: 10px;
  height: 10px;
  border-radius: 1px;
}
.heatmap-cell.level-0 { background: #161b22; }
.heatmap-cell.level-1 { background: #0e4429; }
.heatmap-cell.level-2 { background: #006d32; }
.heatmap-cell.level-3 { background: #26a641; }
```

**Day labels:**
```css
.heatmap-labels {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  gap: 2px;
  flex-shrink: 0;
}
.heatmap-labels span {
  font-size: 0.55rem;
  color: #8b949e;
  line-height: 10px;
  height: 10px;
  display: flex;
  align-items: center;
}
```

**Legend:**
```css
.heatmap-legend {
  display: flex;
  align-items: center;
  gap: 4px;
  margin-top: 8px;
  justify-content: flex-end;
}
.legend-label { font-size: 0.6rem; color: #8b949e; }
.legend-cell { width: 10px; height: 10px; border-radius: 1px; display: inline-block; }
```

### Grade Distribution

**Summary row:**
```css
.grade-summary {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-bottom: 12px;
  padding-bottom: 8px;
  border-bottom: 1px solid #21262d;
}
.gs-label { font-size: 0.75rem; color: #8b949e; }
.gs-value { font-size: 1.1rem; color: #e2e8f0; font-weight: 700; }
```

**Grade bars (terminal bar chart):**
```css
.grade-row {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 4px;
}
.grade-label {
  font-size: 0.75rem;
  font-weight: 600;
  width: 12px;
  flex-shrink: 0;
}
.bar-text {
  font-size: 0.75rem;
  color: #58a6ff;
  flex: 1;
  font-family: 'SF Mono', monospace;
  letter-spacing: 1px;
}
.grade-count {
  font-size: 0.75rem;
  color: #e2e8f0;
  width: 20px;
  text-align: right;
  flex-shrink: 0;
}
```

Grade colors: A=`#3fb950`, B=`#58a6ff`, C=`#d29922`, D=`#f0883e`, F=`#f85149`

### Language Pills

```css
.lang-pills { display: flex; flex-wrap: wrap; gap: 8px; }
.pill {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  background: #161b22;
  border: 1px solid #30363d;
  border-radius: 20px;
  padding: 4px 12px 4px 10px;
  font-size: 0.75rem;
  transition: border-color 0.15s;
}
.pill:hover { border-color: #58a6ff; }
.pill-name { color: #e2e8f0; }
.pill-count {
  background: #238636;
  color: #000;
  font-size: 0.65rem;
  font-weight: 700;
  padding: 1px 6px;
  border-radius: 10px;
}
```

### Recent Tasks List

```css
.task-row {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 8px;
}
.task-row:last-child { margin-bottom: 0; }
.task-title {
  flex: 1;
  font-size: 0.75rem;
  color: #e2e8f0;
  text-decoration: none;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  transition: color 0.15s;
  min-height: 44px;
  display: flex;
  align-items: center;
}
.task-title:hover { color: #58a6ff; text-decoration: underline; }
.task-date { font-size: 0.65rem; color: #8b949e; flex-shrink: 0; }
.task-grade-badge {
  font-size: 0.7rem;
  font-weight: 700;
  padding: 2px 8px;
  border-radius: 3px;
  flex-shrink: 0;
  min-width: 24px;
  text-align: center;
}
```

### Empty State (Hero)

```css
.hero {
  background: #0d1117;
  border: 1px dashed #30363d;
  border-radius: 8px;
  padding: 32px;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 8px;
  margin-bottom: 16px;
}
.hero-icon { font-size: 2rem; }
.hero-title { font-size: 1rem; color: #e2e8f0; font-weight: 700; margin: 0; }
.hero-desc { font-size: 0.8rem; color: #8b949e; margin: 0; line-height: 1.5; }
.hero-cta {
  display: inline-block;
  background: #238636;
  color: #000;
  padding: 8px 20px;
  border-radius: 4px;
  font-size: 0.85rem;
  font-weight: 700;
  text-decoration: none;
  margin-top: 8px;
  transition: background 0.15s;
}
.hero-cta:hover { background: #3fb950; }
```

## CSS Patterns

```css
/* Section headings */
.card h2::before { content: '$ '; color: #238636; font-weight: 400; }

/* Back link */
.back-link { margin-top: 24px; }
.back-link a {
  font-size: 0.75rem;
  color: #58a6ff;
  text-decoration: none;
}
.back-link a:hover { text-decoration: underline; }
```

## Interactive States

- Stat cards: hover border → `#238636`
- Section cards: hover border → `#238636`
- Heatmap cells: no hover (data display)
- Language pills: hover border → `#58a6ff`
- Task titles: hover → `#58a6ff` + underline

## New Components

- `StatCard` — reusable summary stat
- `ProgressBar` — XP bar, grade bars

## Mobile

- Summary grid: `grid-template-columns: repeat(2, 1fr)`
- Heatmap: horizontal scroll preserved
- All cards: full width, reduced padding
