# Task Detail — Treatment Doc

## Current State

Two-panel layout: info panel (top) + Monaco editor (bottom, flex-grow). Info panel shows title, status badge, language, timestamps, grade/feedback, action buttons. Monaco editor is CDN-loaded, vs-dark theme, read-only when completed.

## Visual Treatment

### Info Panel

**Container:**
```css
.info-panel {
  padding: 14px 18px;
  border-bottom: 1px solid #1a1a1a;
  background: #0d1117;
  flex-shrink: 0;
}
```

**Title with cat prefix:**
```css
.info-header h2 {
  margin: 0 0 10px;
  font-size: 0.9rem;
  color: #e2e8f0;
  font-weight: 600;
}
.info-header h2::before { content: '$ cat '; color: #238636; font-weight: 400; }
```

**Status Badge:**
```css
.status-badge {
  font-size: 0.65rem;
  padding: 2px 8px;
  background: #1a1a1a;
  color: #8b949e;
  text-transform: uppercase;
  font-weight: 600;
  border-radius: 3px;
  letter-spacing: 0.5px;
}
.status-badge.completed {
  background: rgba(35, 134, 54, 0.15);
  color: #3fb950;
}
```

**Meta row:**
```css
.meta {
  display: flex;
  gap: 16px;
  font-size: 0.7rem;
  color: #8b949e;
  margin-bottom: 12px;
}
.meta code {
  background: #000;
  padding: 1px 5px;
  color: #58a6ff;
  font-family: inherit;
  border-radius: 2px;
}
```

**Grade display (terminal output style):**
```css
.grade {
  background: #000;
  border: 1px solid #1a1a1a;
  padding: 8px 12px;
  margin-bottom: 12px;
  font-size: 0.8rem;
  border-radius: 3px;
}
.grade::before {
  content: '$ grade\n';
  color: #238636;
  white-space: pre;
  font-weight: 400;
}
.grade strong { color: #e2e8f0; }
.grade p {
  margin: 6px 0 0;
  color: #8b949e;
  white-space: pre-wrap;
  line-height: 1.5;
}
```

### Action Buttons

**Layout:** Flex row, gap 8px, spacer pushes archive to right.

**Save button:**
```css
background: #1f6feb;
color: #fff;
border: none;
padding: 6px 14px;
font-size: 0.8rem;
font-weight: 600;
border-radius: 4px;
cursor: pointer;
```
Hover: `background: #388bfd`

**Finish button (primary action):**
```css
background: #238636;
color: #000;
```
Hover: `background: #2ea043`

**Archive button (collapsed state):**
```css
background: transparent;
color: #8b949e;
border: 1px solid #8b949e;
```
Hover: `color: #e2e8f0; border-color: #e2e8f0`

**Delete permanent:**
```css
color: #f85149;
border: 1px solid #f85149;
```
Hover: `background: rgba(248, 81, 73, 0.1)`

**Read-only badge:**
```css
background: rgba(210, 153, 34, 0.15);
color: #d29922;
padding: 2px 8px;
font-size: 0.65rem;
font-weight: 600;
border-radius: 3px;
```

### Monaco Editor

**Wrapper:**
```css
.editor-wrapper {
  flex: 1;
  overflow: hidden;
  position: relative;
  border-top: 1px solid #1a1a1a;
}
.monaco-container {
  position: absolute;
  inset: 0;
}
```

Monaco stays as-is (vs-dark theme). No styling changes needed.

### View Context Button

```css
.view-context-btn {
  background: transparent;
  color: #58a6ff;
  border: 1px solid #1a1a1a;
  padding: 4px 12px;
  font-size: 0.75rem;
  font-family: inherit;
  cursor: pointer;
  text-align: left;
  margin-bottom: 12px;
  border-radius: 3px;
}
.view-context-btn:hover {
  background: rgba(88, 166, 255, 0.1);
  border-color: #58a6ff;
}
.view-context-btn .prompt { color: #238636; margin-right: 6px; }
```

## CSS Patterns

```css
/* Info header flex */
.info-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  margin-bottom: 10px;
}

/* Actions row with spacer */
.actions {
  display: flex;
  align-items: center;
  gap: 8px;
}
.actions .spacer { flex: 1; }

/* Disabled state */
button:disabled { opacity: 0.4; cursor: not-allowed; }
```

## Interactive States

- Save: blue → lighter blue on hover
- Finish: green → brighter green on hover
- Archive collapsed: gray outline → white outline on hover
- Delete: red text → red bg tint on hover
- All buttons: opacity 0.4 when disabled

## New Components

None — all inline styles.

## Mobile

- Info panel: `padding: 12px 16px`
- Action buttons: `font-size: 16px; padding: 12px 16px; min-height: 44px; flex: 1 1 calc(50% - 4px)`
- Archive/cancel: `flex: 1 1 100%` (full width)
- View context button: `font-size: 16px; padding: 12px; min-height: 44px; width: 100%`
