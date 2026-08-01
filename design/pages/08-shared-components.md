# Shared Components — Treatment Doc

Components used across multiple pages. All styled with terminal aesthetic.

---

## Sidebar

### Structure

```
<aside class="sidebar">
  <div class="sidebar-header">
    <a href="/" class="logo">
      <span class="logo-icon">$</span>
      <span class="logo-text">fromai</span>
    </a>
  </div>
  <!-- Auth section or User section -->
  <!-- Nav section with task list -->
  <!-- Sidebar footer with links -->
</aside>
```

### Styling

```css
.sidebar {
  width: 260px;
  background: #000;
  border-right: 1px solid #1a1a1a;
  display: flex;
  flex-direction: column;
  overflow-y: auto;
}
.sidebar-header {
  padding: 16px 18px 12px;
}
.logo {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  text-decoration: none;
  font-weight: 700;
  font-size: 0.9rem;
  letter-spacing: -0.3px;
}
.logo-icon { color: #238636; font-weight: 700; }
.logo-text { color: #e2e8f0; }
```

### User Row

```css
.user-section {
  padding: 10px 14px;
  margin: 0 10px 10px;
  background: #0d1117;
  border: 1px solid #1a1a1a;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  border-radius: 4px;
}
.user-row {
  display: flex;
  align-items: center;
  gap: 10px;
  min-width: 0;
  flex: 1;
}
.avatar {
  width: 28px;
  height: 28px;
  background: #238636;
  color: #000;
  font-size: 0.65rem;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  border-radius: 50%;
}
.user-name {
  font-size: 0.75rem;
  font-weight: 600;
  color: #e2e8f0;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.user-email {
  font-size: 0.65rem;
  color: #8b949e;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

### Nav Section

```css
.nav-section {
  flex: 1;
  overflow-y: auto;
  padding: 0 10px 16px;
}
.nav-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 6px 8px;
  margin-bottom: 4px;
}
.nav-label {
  font-size: 0.7rem;
  color: #6e7681;
}
.nav-label::before { content: '$ '; color: #238636; }
.new-link {
  color: #3fb950;
  text-decoration: none;
  font-size: 0.75rem;
  font-weight: 600;
  padding: 2px 6px;
  transition: background 0.15s;
}
.new-link:hover { background: rgba(35, 134, 54, 0.12); }
```

### Task List

```css
.task-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 1px;
}
.task-list li a {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  padding: 8px 10px;
  color: #c9d1d9;
  text-decoration: none;
  transition: background 0.12s;
  position: relative;
}
.task-list li a::before {
  content: '> ';
  color: #6e7681;
  font-size: 0.7rem;
  flex-shrink: 0;
}
.task-list li a:hover {
  background: rgba(48, 54, 61, 0.3);
}
.task-list li a:hover::before {
  color: #3fb950;
}
.task-list li.active a {
  background: rgba(35, 134, 54, 0.1);
  color: #3fb950;
}
.task-list li.active a::before {
  color: #238636;
}
.task-status {
  width: 6px;
  height: 6px;
  background: #d29922;
  flex-shrink: 0;
  border-radius: 1px;
}
.task-status.completed {
  background: #238636;
}
```

### Sidebar Footer

```css
.sidebar-footer {
  margin-top: auto;
  padding: 10px 6px 6px;
  border-top: 1px solid #1a1a1a;
}
.settings-link {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 6px 10px;
  color: #8b949e;
  text-decoration: none;
  font-size: 0.7rem;
  transition: color 0.12s;
}
.settings-link:hover { color: #c9d1d9; }
.settings-icon { font-size: 0.8rem; }
```

### Empty State

```css
.empty-state {
  padding: 24px 12px;
  color: #8b949e;
}
.empty-state::before { content: '$ '; color: #238636; }
.empty-state p {
  margin: 0 0 4px;
  font-size: 0.8rem;
  color: #c9d1d9;
  display: inline;
}
.empty-state span {
  font-size: 0.7rem;
  color: #6e7681;
}
```

---

## Terminal Titlebar

### Structure

```
<div class="terminal-chrome">
  <div class="terminal-titlebar">
    <div class="terminal-dots">
      <div class="dot red"></div>
      <div class="dot yellow"></div>
      <div class="dot green"></div>
    </div>
    <span class="terminal-title">fromai — zsh</span>
  </div>
  <div class="terminal-body">
    <!-- Page content -->
  </div>
</div>
```

### Styling

```css
.terminal-chrome {
  flex: 1;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  border-left: 1px solid #1a1a1a;
}
.terminal-titlebar {
  flex-shrink: 0;
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 14px;
  background: #0d1117;
  border-bottom: 1px solid #1a1a1a;
}
.terminal-dots {
  display: flex;
  gap: 6px;
  flex-shrink: 0;
}
.dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
}
.dot.red { background: #ff5f56; }
.dot.yellow { background: #ffbd2e; }
.dot.green { background: #27c93f; }
.terminal-title {
  flex: 1;
  text-align: center;
  font-size: 0.7rem;
  color: #8b949e;
  padding-right: 40px;
  font-family: 'SF Mono', monospace;
}
.terminal-body {
  flex: 1;
  overflow-y: auto;
}
```

---

## Buttons (Global)

### Primary

```css
.btn-primary {
  display: inline-block;
  background: #238636;
  color: #000;
  text-decoration: none;
  padding: 8px 20px;
  font-size: 0.85rem;
  font-weight: 600;
  border: 1px solid #238636;
  border-radius: 4px;
  cursor: pointer;
  font-family: 'SF Mono', monospace;
  transition: background 0.15s;
}
.btn-primary:hover { background: #2ea043; }
```

### Ghost

```css
.btn-ghost {
  display: inline-block;
  background: transparent;
  color: #c9d1d9;
  text-decoration: none;
  padding: 8px 20px;
  font-size: 0.85rem;
  border: 1px solid #30363d;
  border-radius: 4px;
  cursor: pointer;
  font-family: 'SF Mono', monospace;
  transition: background 0.15s, border-color 0.15s;
}
.btn-ghost:hover {
  border-color: #484f58;
  background: rgba(139, 148, 158, 0.06);
}
```

### Small

```css
.btn-sm {
  padding: 5px 12px;
  font-size: 0.7rem;
}
```

---

## Cards (Global)

```css
.card {
  background: #0d1117;
  border: 1px solid #30363d;
  border-radius: 4px;
  padding: 18px 20px;
  transition: border-color 0.15s;
}
.card:hover { border-color: #238636; }
```

---

## Toasts

### BadgeToast

```css
.badge-toast {
  position: fixed;
  bottom: 80px;
  right: 20px;
  background: #0d1117;
  border: 1px solid #238636;
  border-left: 3px solid #238636;
  padding: 12px 16px;
  border-radius: 4px;
  display: flex;
  align-items: center;
  gap: 10px;
  z-index: 100;
  animation: slideIn 0.3s ease;
}
.badge-toast-icon { font-size: 1.5rem; }
.badge-toast-text {
  font-size: 0.8rem;
  color: #e2e8f0;
  font-weight: 600;
}
.badge-toast-desc {
  font-size: 0.7rem;
  color: #8b949e;
}
```

### LevelToast

Same structure, different icon and text.

---

## Mobile Header

```css
.mobile-header {
  display: none;
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  height: 48px;
  background: #000;
  border-bottom: 1px solid #1a1a1a;
  z-index: 50;
  align-items: center;
  padding: 0 12px;
  gap: 12px;
}
.hamburger {
  width: 44px;
  height: 44px;
  background: transparent;
  border: none;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 4px;
  padding: 0;
}
.hamburger span {
  display: block;
  width: 18px;
  height: 2px;
  background: #c9d1d9;
  transition: background 0.15s;
}
.hamburger:hover span { background: #e2e8f0; }
```

---

## Mobile Bottom Nav

```css
.mobile-nav {
  display: none;
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  height: 56px;
  background: #000;
  border-top: 1px solid #1a1a1a;
  z-index: 50;
  justify-content: space-around;
  align-items: center;
  padding: 0 8px;
}
.mobile-nav a {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 2px;
  color: #8b949e;
  text-decoration: none;
  min-width: 44px;
  height: 44px;
  padding: 4px 8px;
  border-top: 2px solid transparent;
  transition: color 0.15s;
}
.mobile-nav a.active {
  color: #238636;
  border-top-color: #238636;
}
```

---

## New Reusable Components to Create

| Component | File | Description |
|-----------|------|-------------|
| `TerminalHeader.svelte` | `lib/components/` | Titlebar with dots + path |
| `CodeBlock.svelte` | `lib/components/` | Syntax-highlighted command block with copy |
| `StatCard.svelte` | `lib/components/` | Reusable stat display |
| `ProgressBar.svelte` | `lib/components/` | Terminal-style progress bar |
| `EmptyState.svelte` | `lib/components/` | Standardized empty state |
