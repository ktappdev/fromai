# fromai Design Tokens — Terminal Aesthetic

## Color Palette

### Backgrounds
| Token | Value | Usage |
|-------|-------|-------|
| `--bg-primary` | `#000000` | Main background |
| `--bg-surface` | `#0d1117` | Cards, panels, sidebar |
| `--bg-elevated` | `#161b22` | Hover states, nested surfaces |
| `--bg-input` | `#0a0a0a` | Text inputs, textareas |

### Borders
| Token | Value | Usage |
|-------|-------|-------|
| `--border-subtle` | `#1a1a1a` | Default borders |
| `--border-default` | `#30363d` | Card borders, input borders |
| `--border-hover` | `#484f58` | Hover border states |

### Text
| Token | Value | Usage |
|-------|-------|-------|
| `--text-primary` | `#e2e8f0` | Primary text |
| `--text-secondary` | `#8b949e` | Secondary text, labels |
| `--text-muted` | `#6e7681` | Tertiary text, hints |
| `--text-inverse` | `#000000` | Text on accent backgrounds |

### Accent Colors
| Token | Value | Usage |
|-------|-------|-------|
| `--accent-green` | `#238636` | Primary accent, success, brand |
| `--accent-green-hover` | `#2ea043` | Hover state |
| `--accent-green-dim` | `#3fb950` | Bright green highlights |
| `--accent-blue` | `#58a6ff` | Links, info, secondary accent |
| `--accent-amber` | `#d29922` | Warnings, pending states |
| `--accent-orange` | `#f0883e` | Medium warnings |
| `--accent-red` | `#f85149` | Errors, destructive actions |
| `--accent-red-bg` | `#da3633` | Error backgrounds |

### Syntax Highlighting Colors
| Token | Value | Usage |
|-------|-------|-------|
| `--syntax-keyword` | `#ff7b72` | Keywords (function, const, let) |
| `--syntax-string` | `#a5d6ff` | Strings |
| `--syntax-comment` | `#6e7681` | Comments |
| `--syntax-function` | `#d2a8ff` | Function names |
| `--syntax-number` | `#79c0ff` | Numbers |
| `--syntax-operator` | `#ff7b72` | Operators |

## Typography

### Font Stack
```css
font-family: 'SF Mono', 'Cascadia Code', 'Fira Code', 'JetBrains Mono', 'Consolas', monospace;
```

### Type Scale
| Token | Size | Weight | Usage |
|-------|------|--------|-------|
| `--font-display` | `2.6rem` | 700 | Hero/landing title |
| `--font-h1` | `1.1rem` | 600 | Page headings |
| `--font-h2` | `0.95rem` | 600 | Section headings |
| `--font-h3` | `0.85rem` | 600 | Subsection headings |
| `--font-body` | `0.85rem` | 400 | Body text |
| `--font-small` | `0.75rem` | 400 | Labels, hints |
| `--font-micro` | `0.65rem` | 400 | Metadata, timestamps |
| `--font-code` | `0.75rem` | 400 | Inline code, commands |

### Line Height
- Body: `1.6`
- Headings: `1.3`
- Code blocks: `1.5`

## Spacing System

8px modular grid.

| Token | Value | Usage |
|-------|-------|-------|
| `--space-xs` | `4px` | Tight gaps |
| `--space-sm` | `8px` | Small gaps |
| `--space-md` | `16px` | Standard gaps |
| `--space-lg` | `24px` | Section padding |
| `--space-xl` | `32px` | Large section gaps |
| `--space-2xl` | `48px` | Hero padding |

## UI Primitives

### Borders
- Default radius: `4px` (subtle rounding)
- Card radius: `6px`
- Input radius: `4px`
- No pill shapes (avoid 9999px)

### Borders Style
- Width: `1px` for most, `2px` for focus states
- Style: solid
- No double borders

### Shadows
- Minimal shadows — prefer borders for depth
- Hard shadow for bold elements: `4px 4px 0px #000000`
- Card hover: `0 4px 12px rgba(35, 134, 54, 0.15)` (green tint)

### Buttons

#### Primary Button
```css
background: #238636;
color: #000;
border: 1px solid #238636;
padding: 6px 16px;
font-size: 0.85rem;
font-weight: 600;
border-radius: 4px;
transition: background 0.15s;
```
Hover: `background: #2ea043`

#### Ghost Button
```css
background: transparent;
color: #c9d1d9;
border: 1px solid #30363d;
padding: 6px 16px;
font-size: 0.85rem;
border-radius: 4px;
```
Hover: `border-color: #484f58; background: rgba(139, 148, 158, 0.06)`

#### Small Button
```css
padding: 5px 12px;
font-size: 0.7rem;
```

#### Danger Button
```css
color: #f85149;
border-color: #f85149;
```
Hover: `background: rgba(248, 81, 73, 0.1)`

### Inputs
```css
background: #0d1117;
border: 1px solid #30363d;
color: #e2e8f0;
padding: 8px 10px;
font-size: 0.85rem;
border-radius: 4px;
transition: border-color 0.15s;
```
Focus: `border-color: #238636`

### Cards
```css
background: #0d1117;
border: 1px solid #30363d;
border-radius: 6px;
padding: 18px 20px;
transition: border-color 0.15s;
```
Hover: `border-color: #238636`

### Badges / Pills
```css
padding: 2px 8px;
font-size: 0.65rem;
font-weight: 600;
border-radius: 4px;
text-transform: uppercase;
```

### Progress Bars
```css
height: 6px;
background: #21262d;
border-radius: 3px;
overflow: hidden;

.fill {
  height: 100%;
  background: #238636;
  border-radius: 3px;
  transition: width 0.4s;
}
```

## Animation

### Timing
- Fast: `0.12s` (micro-interactions)
- Standard: `0.15s` (buttons, borders)
- Slow: `0.3s` (page transitions, cards)

### Easing
- Default: `ease`
- Snap: `ease-out`

### Keyframes
```css
@keyframes blink {
  50% { opacity: 0; }
}

@keyframes fadeUp {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes spin {
  to { transform: rotate(360deg); }
}
```

## Grid Pattern

- Terminal window chrome with titlebar
- Sidebar + main content split (260px sidebar)
- Cards on 8px grid
- Badge grid: `repeat(auto-fill, minmax(180px, 1fr))`

## Accessibility

- All interactive elements: min 44px touch target on mobile
- Focus rings: `outline: 2px solid #58a6ff; outline-offset: 2px`
- Color contrast: all text meets WCAG AA on black background
- `prefers-reduced-motion`: disable animations
