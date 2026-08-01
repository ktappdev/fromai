# Design Inspiration — Terminal Aesthetic

## Visual References

### Terminal / CLI Aesthetics
- **iTerm2 / Terminal.app** — macOS terminal emulators, dark backgrounds, green/amber text
- **Windows Terminal** — Modern terminal with tabs, acrylic effects, customizable color schemes
- **Alacritty** — GPU-accelerated terminal, minimalist design
- **Ghostty** — Modern terminal with clean aesthetic

### Dev Tools with Terminal Vibes
- **VS Code (Dark+ theme)** — The reference dark editor theme. Syntax highlighting colors: keywords `#569cd6`, strings `#ce9178`, comments `#6a9955`
- **JetBrains IDEs (Darcula theme)** — Dark IDE with subtle borders, monospace everything
- **GitHub CLI (`gh`)** — Terminal-native GitHub interactions
- **LazyVim / LunarVim** — Terminal-based IDEs with status lines, tree views

### Design Systems
- **GitHub Primer Dark** — `#0d1117` surface, `#1a1a1a` borders, `#238636` green. This is the closest existing palette to our terminal aesthetic.
- **Vercel Design** — Sharp edges, monospace accents, developer-first
- **Linear** — Dark mode done right, subtle borders, no fluff

### Terminal UI Libraries (for pattern reference)
- **Blessed / contrib** — Terminal UI widgets
- **Ink (React for CLI)** — Modern terminal UI patterns
- **Bubbletea** — TUI framework with clean component patterns

## Color Scheme Origins

### Green-on-Black
The classic terminal phosphor green (`#238636` / `#3fb950`) on pure black (`#000000`) is the foundational terminal aesthetic. References:
- Vintage CRT monitors (amber/green phosphor)
- Matrix-style code rain
- SSH session defaults

### GitHub Dark Dimmed
We borrow heavily from GitHub's dark dimmed palette because it already feels "terminal-adjacent":
- Background: `#0d1117`
- Border: `#30363d`
- Green: `#3fb950`
- Blue: `#58a6ff`
- This palette is proven to be readable for long coding sessions

### Syntax Highlighting
Monaco's `vs-dark` theme provides the syntax color vocabulary:
- Keywords: `#569cd6` (blue)
- Strings: `#ce9178` (orange)
- Comments: `#6a9955` (green)
- Functions: `#dcdcaa` (yellow)
- Numbers: `#b5cea8` (light green)

## Typography

### Monospace Fonts
- **SF Mono** — Apple's system monospace, clean and modern
- **Cascadia Code** — Microsoft's terminal font, ligature support
- **Fira Code** — Popular dev font with programming ligatures
- **JetBrains Mono** — Designed specifically for code reading
- **Consolas** — Windows classic, reliable fallback

### Why Monospace Everything?
- Reinforces the "terminal" metaphor
- Creates visual rhythm and predictability
- Numbers align in tables (stats, grades)
- Code snippets feel native, not pasted-in

## UI Patterns

### Terminal Window Chrome
The titlebar with traffic-light dots (red/yellow/green) immediately signals "this is a terminal window." This pattern appears in:
- macOS Terminal.app
- iTerm2
- Many terminal emulator screenshots on Dribbble/Behance

### Prompt Prefixes
The `$ ` prefix before headings and commands:
- Mimics shell command prompts
- Creates visual hierarchy without decorative elements
- Reinforces the CLI metaphor throughout the UI

### Grid Background
Subtle grid pattern (40px, 10% opacity) on the hero:
- References graph paper / engineering grids
- Suggests "structure" and "precision"
- Common in dev tool marketing (Vercel, Supabase)

### Hard Edges, Minimal Rounding
- 4px border-radius (not 8px, not pill)
- No frosted glass, no blur
- Solid backgrounds, no gradients
- Visible borders as structure

## What We Explicitly Avoid

### AI Design Tells (per anti-AI principles)
- ❌ Inter font on 4px grid
- ❌ Bilateral symmetry everywhere
- ❌ Conic gradients, frosted glass, glow effects
- ❌ 9999px pill buttons
- ❌ Eyebrow labels + uppercase micro-labels
- ❌ KPI card grids with fake charts
- ❌ Blue-black SaaS gradient backgrounds

### Retro-Pixel Aesthetic
- ❌ Pixel fonts, 8-bit icons
- ❌ CRT scanline overlays
- ❌ Intentional low-res graphics
- We want **modern terminal chic**, not retro nostalgia

## Mood Board Keywords

```
terminal, CLI, dev tools, dark mode, monospace,
green-on-black, GitHub dark, VS Code, JetBrains,
sharp edges, visible borders, solid surfaces,
technical, precise, no-nonsense, hacker aesthetic,
command line, shell, SSH, code editor
```

## Screenshot References (Mental)

1. **VS Code dark sidebar** — file tree with `>` prefixes, subtle hover states
2. **GitHub PR diff view** — green/red line highlights, monospace code
3. **iTerm2 split panes** — clean terminal windows with titlebars
4. **GitHub CLI output** — colored text in terminal, structured data display
5. **LazyVim status line** — dense information, monospace, color-coded segments
