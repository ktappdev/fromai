# Dashboard — Treatment Doc

## Current State

Two modes: **unauthed hero** (floating code snippets, typewriter headline, CTAs) and **authed dashboard** (streak banner, today's challenge card, badge preview grid). Both share terminal aesthetic but hero is more atmospheric.

## Visual Treatment

### Unauthed Hero

**Layout:** Centered flex container, full viewport height. Background grid pattern (40px CSS gradient lines at 10% opacity).

**Brand block:**
```css
.brand {
  font-family: 'SF Mono', monospace;
  font-size: 2.6rem;
  font-weight: 700;
  letter-spacing: -1px;
  margin-bottom: 12px;
}
.prompt { color: #238636; margin-right: 8px; }
.title { color: #e2e8f0; }
.cursor { color: #58a6ff; animation: blink 1s step-end infinite; }
```

**Tagline:** Typewriter effect, monospace, `#8b949e`, `1.05rem`. Caret cursor blinking.

**Subtext:** `#6e7681`, `0.8rem`, line-height 1.6.

**CTA buttons:** Primary green (`#238636`) + ghost border. Side by side, `gap: 12px`.

**Leaked code:** Absolute positioned snippets, `rgba(139, 148, 158, 0.18)`, `0.75rem`, fadeInOut animation 4s.

### Authed Dashboard

**Layout:** Max-width 640px, centered, `margin: 40px auto`.

**Page heading:**
```css
h1 {
  font-size: 1rem;
  font-weight: 600;
  color: #e2e8f0;
}
h1::before { content: '$ '; color: #238636; }
```

**Streak Banner:**
```css
.streak-banner {
  background: rgba(35, 134, 54, 0.1);
  border: 1px solid rgba(35, 134, 54, 0.3);
  border-left: 3px solid #238636;
  padding: 12px 16px;
  border-radius: 4px;
  margin: 24px 0;
  display: flex;
  align-items: center;
  gap: 8px;
}
```

**Challenge Card:**
```css
.challenge-card {
  background: #0d1117;
  border: 1px solid #30363d;
  border-left: 3px solid #58a6ff;
  border-radius: 4px;
  padding: 20px;
  margin: 24px 0;
}
.challenge-card h2 {
  margin: 0 0 16px;
  color: #e2e8f0;
  font-size: 0.95rem;
  font-weight: 600;
}
.challenge-card h2::before { content: '$ '; color: #238636; }
```

**Difficulty badges:**
- Easy: `background: rgba(35, 134, 54, 0.2); color: #3fb950`
- Medium: `background: rgba(187, 128, 9, 0.2); color: #d29922`
- Hard: `background: rgba(218, 54, 51, 0.2); color: #f85149`

**Badge Preview Grid:**
```css
.badge-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
  gap: 12px;
}
.badge-item {
  background: #161b22;
  border: 1px solid #30363d;
  padding: 12px;
  border-radius: 4px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  text-align: center;
}
.badge-item:hover { border-color: #238636; }
```

## CSS Patterns

```css
/* Terminal prompt prefix pattern */
h1::before, h2::before, h3::before {
  content: '$ ';
  color: #238636;
  font-weight: 400;
}

/* Card hover elevation */
.card { transition: border-color 0.15s, box-shadow 0.15s; }
.card:hover {
  border-color: #238636;
  box-shadow: 0 4px 12px rgba(35, 134, 54, 0.1);
}
```

## Interactive States

- Streak banner: no hover, static indicator
- Challenge card: hover border → `#238636`
- Badge items: hover border → `#238636`, subtle lift
- CTA buttons: green hover brighten, ghost border brighten

## New Components

None — dashboard uses shared components only.

## Mobile

- Hero: stack CTAs vertically on small screens
- Dashboard: `padding: 0 16px`, badge grid `minmax(100px, 1fr)`
