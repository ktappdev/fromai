# Settings — Treatment Doc

## Current State

Multi-section settings page: Skill Level (hero section), AI Agent Skill download + CLI API Key (2-col grid), Telegram Notifications (full width). Max-width 960px.

## Visual Treatment

### Page Heading

```css
h2 {
  color: #e2e8f0;
  font-size: 0.95rem;
  margin: 0 0 20px;
}
h2::before { content: '$ '; color: #238636; }
```

### Section Base

```css
.section {
  background: #0d1117;
  border: 1px solid #30363d;
  border-radius: 4px;
  padding: 18px 20px;
  margin-bottom: 16px;
}
.section + .section { margin-top: 0; }
h3 {
  color: #c9d1d9;
  font-size: 0.8rem;
  margin: 0 0 8px;
}
h3::before { content: '$ '; color: #238636; font-weight: 400; }
.desc {
  color: #8b949e;
  font-size: 0.7rem;
  margin: 0 0 14px;
  line-height: 1.5;
}
.desc code {
  background: #0a0a0a;
  padding: 1px 5px;
  font-size: 0.7rem;
  color: #e2e8f0;
  border-radius: 2px;
}
```

### Skill Level Hero Section

```css
.section-skill {
  padding: 24px 24px 20px;
  border: 1px solid #30363d;
  border-left: 4px solid #238636;
  background: #0d1117;
  position: relative;
}
.section-skill::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: linear-gradient(90deg, #238636, transparent);
}
.section-skill h3 {
  font-size: 0.9rem;
  color: #e2e8f0;
}
```

### Skill Level Options

```css
.skill-options {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 14px;
}
.skill-option {
  display: flex;
  align-items: center;
  gap: 12px;
  background: #0d1117;
  border: 1px solid #30363d;
  border-left: 3px solid transparent;
  border-radius: 4px;
  padding: 12px;
  cursor: pointer;
  transition: border-color 0.15s, background 0.15s;
}
.skill-option:hover { border-color: #484f58; }
.skill-option.selected {
  border-color: #238636;
  border-left: 3px solid #238636;
  background: rgba(35, 134, 54, 0.06);
}
.skill-option input {
  position: absolute;
  opacity: 0;
  width: 0;
  height: 0;
}
.skill-icon { font-size: 1.1rem; flex-shrink: 0; line-height: 1; }
.skill-text { display: flex; flex-direction: column; gap: 2px; min-width: 0; }
.skill-label {
  font-size: 0.8rem;
  color: #e2e8f0;
  font-weight: 600;
}
.skill-desc {
  font-size: 0.68rem;
  color: #8b949e;
  line-height: 1.4;
}
```

### 2-Column Agent Grid

```css
.agent-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
  align-items: start;
}
```

### AI Agent Skill Download

```css
.section-skill-download {
  border: 1px dashed #30363d;
}
.skill-download {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}
.download-btn {
  padding: 8px 16px;
  font-size: 0.75rem;
  font-weight: 600;
  flex-shrink: 0;
  white-space: nowrap;
}
.or-divider {
  color: #484f58;
  font-size: 0.65rem;
}
.skill-cmd {
  flex: 1;
  min-width: 0;
  background: #000;
  color: #c9d1d9;
  padding: 8px 10px;
  font-size: 0.65rem;
  border: 1px solid #1a1a1a;
  word-break: break-all;
  line-height: 1.5;
  border-radius: 3px;
}
.copy-btn {
  flex-shrink: 0;
  white-space: nowrap;
}
```

### CLI API Key

```css
.key-row {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
}
.key-display {
  flex: 1;
  min-width: 0;
  background: #000;
  color: #3fb950;
  padding: 6px 10px;
  font-size: 0.7rem;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  border: 1px solid #1a1a1a;
  border-radius: 3px;
  font-family: 'SF Mono', monospace;
}
.key-actions {
  display: flex;
  gap: 6px;
  flex-shrink: 0;
}
```

### Telegram

```css
.telegram-form,
.telegram-connected { margin-top: 8px; }
.input-row {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}
.prompt {
  font-size: 0.7rem;
  flex-shrink: 0;
  color: #238636;
}
.input-row input {
  background: #000;
  color: #c9d1d9;
  border: 1px solid #30363d;
  padding: 5px 10px;
  font-size: 0.7rem;
  font-family: inherit;
  width: 80px;
  text-transform: uppercase;
  letter-spacing: 1px;
  border-radius: 3px;
}
.input-row input:focus {
  outline: none;
  border-color: #238636;
}
.telegram-connected .status {
  color: #238636;
  font-size: 0.75rem;
  margin: 0 0 4px;
}
.telegram-connected .chat-id {
  color: #8b949e;
  font-size: 0.7rem;
  margin: 0 0 10px;
}
```

### Buttons

```css
.btn-sm {
  background: #1a1a1a;
  color: #c9d1d9;
  border: 1px solid #30363d;
  padding: 5px 12px;
  font-size: 0.7rem;
  cursor: pointer;
  font-family: inherit;
  transition: background 0.12s;
  border-radius: 3px;
}
.btn-sm:hover:not(:disabled) { background: #30363d; }
.btn-sm:disabled { opacity: 0.5; }
.btn-sm.danger:hover:not(:disabled) {
  background: #da3633;
  border-color: #da3633;
  color: #fff;
}
.btn-sm.primary {
  background: #238636;
  color: #000;
  border-color: #238636;
}
.btn-sm.primary:hover:not(:disabled) { background: #2ea043; }
```

### Status Messages

```css
.error, .success {
  font-size: 0.7rem;
  margin: 6px 0 0;
}
.error { color: #da3633; }
.success { color: #238636; }
```

### Cross-links

```css
.cross-link {
  margin-top: 12px;
  padding-top: 12px;
  border-top: 1px solid #1a1a1a;
  font-size: 0.7rem;
  color: #8b949e;
}
.cross-link a {
  color: #58a6ff;
  text-decoration: none;
}
.cross-link a:hover { text-decoration: underline; }
```

## CSS Patterns

```css
/* Section spacing */
.settings > * + * { margin-top: 16px; }

/* Required label */
.desc .required {
  color: #f85149;
  font-weight: 600;
}
```

## Interactive States

- Skill options: hover border → `#484f58`, selected → green left border + bg tint
- Key display: no hover (read-only)
- Buttons: standard hover states
- Telegram input: focus → green border

## New Components

None — all inline.

## Mobile

- Agent grid: `flex-direction: column`
- Key row: `flex-direction: column; align-items: stretch`
- Key display: `width: 100%`
- Key actions: `justify-content: stretch` (buttons flex equally)
- Skill download: `flex-direction: column; align-items: stretch`
- Skill cmd: `width: 100%`
- Telegram input row: `flex-direction: column; align-items: stretch`
- Telegram input: `width: 100%; font-size: 16px; padding: 12px 10px`
- All buttons: `min-height: 44px; font-size: 16px; padding: 12px 16px`
