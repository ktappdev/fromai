# Auth Pages — Treatment Doc

Covers: `/login`, `/install`, `/how-it-works`, `/onboarding`

---

## Login

### Current State

Centered auth card with email/password form, sign in / sign up toggle. Terminal-style card with `$ login` label above.

### Visual Treatment

**Page layout:**
```css
.auth-page {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100%;
  background: #000;
}
```

**Auth card:**
```css
.auth-card {
  background: #000;
  border: 1px solid #30363d;
  border-left: 3px solid #238636;
  padding: 32px;
  width: 100%;
  max-width: 420px;
  position: relative;
  border-radius: 4px;
}
.auth-card::before {
  content: '$ login';
  position: absolute;
  top: -10px;
  left: 12px;
  background: #000;
  padding: 0 6px;
  font-size: 0.7rem;
  color: #238636;
  font-family: 'SF Mono', monospace;
}
```

**Form fields:**
```css
.field {
  margin-bottom: 16px;
}
.field label {
  display: block;
  margin-bottom: 4px;
  font-size: 0.75rem;
  color: #8b949e;
}
.field label::before { content: '> '; color: #238636; }
.field input {
  width: 100%;
  padding: 8px 10px;
  border: 1px solid #30363d;
  background: #0d1117;
  color: #e2e8f0;
  font-family: 'SF Mono', monospace;
  font-size: 0.85rem;
  box-sizing: border-box;
  outline: none;
  border-radius: 3px;
  transition: border-color 0.15s;
}
.field input:focus { border-color: #238636; }
```

**Submit button:**
```css
button[type='submit'] {
  width: 100%;
  background: #238636;
  color: #000;
  border: none;
  padding: 8px;
  font-size: 0.85rem;
  font-weight: 600;
  cursor: pointer;
  margin-top: 4px;
  font-family: inherit;
  border-radius: 4px;
  transition: background 0.15s;
}
button[type='submit']:hover:not(:disabled) { background: #2ea043; }
button[type='submit']:disabled { opacity: 0.5; cursor: not-allowed; }
```

**Flow toggle:**
```css
.switch {
  margin-top: 16px;
  text-align: center;
  color: #8b949e;
  font-size: 0.8rem;
}
.switch::before { content: '$ '; color: #238636; }
.link {
  background: none;
  border: none;
  color: #3fb950;
  cursor: pointer;
  padding: 0;
  font-size: 0.8rem;
  text-decoration: none;
  font-family: inherit;
}
.link:hover { text-decoration: underline; }
```

**Error:**
```css
.error {
  background: rgba(218, 54, 51, 0.1);
  color: #f85149;
  padding: 8px 12px;
  border-left: 2px solid #da3633;
  margin-bottom: 16px;
  font-size: 0.8rem;
  border-radius: 3px;
}
```

### Mobile

- Card: `padding: 24px 16px; max-width: none`
- Inputs: `font-size: 16px; padding: 12px`
- Submit: `min-height: 44px`

---

## Install

### Current State

Documentation page with CLI install methods (Homebrew, direct download, Go install, build from source, verify, configure). Each method has a heading, description, and code blocks with copy buttons.

### Visual Treatment

**Layout:**
```css
.install {
  max-width: 560px;
  margin: 24px 32px;
}
```

**Headings:**
```css
h1 {
  color: #e2e8f0;
  font-size: 1.1rem;
  margin: 0 0 8px;
}
h1::before { content: '$ '; color: #238636; }
.intro {
  color: #8b949e;
  font-size: 0.75rem;
  margin: 0 0 28px;
}
h2 {
  color: #c9d1d9;
  font-size: 0.85rem;
  margin: 0 0 6px;
}
h2::before { content: '$ '; color: #238636; font-weight: 400; }
.desc {
  color: #8b949e;
  font-size: 0.7rem;
  margin: 0 0 12px;
}
```

**Code blocks (terminal style):**
```css
.code-block {
  display: flex;
  align-items: center;
  gap: 10px;
  background: #0d1117;
  border: 1px solid #1a1a1a;
  padding: 8px 12px;
  margin-bottom: 6px;
  border-radius: 3px;
}
.code-block:last-child { margin-bottom: 0; }
.prompt {
  color: #238636;
  font-size: 0.75rem;
  flex-shrink: 0;
  font-family: 'SF Mono', monospace;
}
.code-block code {
  flex: 1;
  color: #e2e8f0;
  font-size: 0.75rem;
  overflow-x: auto;
  white-space: nowrap;
  font-family: 'SF Mono', monospace;
}
.copy-btn {
  background: transparent;
  border: none;
  color: #8b949e;
  padding: 2px 6px;
  font-size: 0.8rem;
  cursor: pointer;
  flex-shrink: 0;
  transition: color 0.12s;
  font-family: 'SF Mono', monospace;
}
.copy-btn:hover { color: #c9d1d9; }
```

**Notes:**
```css
.note {
  color: #8b949e;
  font-size: 0.7rem;
  margin: 10px 0 0 0;
}
.note a {
  color: #3fb950;
  text-decoration: none;
}
.note a:hover { text-decoration: underline; }
```

---

## How It Works

### Current State

Step-by-step explanation page: 01-04 steps with descriptions, code blocks, grade display example, setup list, agents section, CTA.

### Visual Treatment

**Layout:**
```css
.how-it-works {
  max-width: 560px;
  margin: 24px 32px;
}
```

**Step sections:**
```css
.step {
  margin-bottom: 24px;
}
.step-desc {
  color: #8b949e;
  font-size: 0.75rem;
  margin: 0 0 10px;
  line-height: 1.5;
}
```

**Numbered step headings:**
```css
h2 {
  color: #c9d1d9;
  font-size: 0.85rem;
  margin: 0 0 6px;
}
h2::before { content: '$ '; color: #238636; font-weight: 400; }
```

**Code blocks:** Same as Install page.

**Grade display example:**
```css
.grade {
  background: #0d1117;
  border: 1px solid #1a1a1a;
  padding: 8px 12px;
  margin-top: 10px;
  font-size: 0.8rem;
  display: flex;
  flex-direction: column;
  gap: 4px;
  border-radius: 3px;
}
.grade-label {
  color: #e2e8f0;
  font-weight: 600;
}
.feedback {
  margin: 0;
  color: #8b949e;
  font-size: 0.75rem;
}
```

**Setup list (numbered):**
```css
.setup { counter-reset: item; }
.setup-list {
  list-style: none;
  padding: 0;
  margin: 10px 0 0;
  color: #8b949e;
  font-size: 0.75rem;
}
.setup-list li {
  margin-bottom: 6px;
  padding-left: 14px;
  position: relative;
}
.setup-list li::before {
  content: counter(item) ".";
  counter-increment: item;
  color: #238636;
  position: absolute;
  left: 0;
  font-weight: 600;
}
.setup-list a {
  color: #3fb950;
  text-decoration: none;
}
.setup-list a:hover { text-decoration: underline; }
.setup-list code {
  background: #0d1117;
  padding: 1px 5px;
  color: #e2e8f0;
  font-family: inherit;
  border-radius: 2px;
}
```

**CTA section:**
```css
.cta {
  margin-top: 32px;
  padding-top: 20px;
  border-top: 1px solid #1a1a1a;
}
.cta p {
  margin: 0;
  color: #c9d1d9;
  font-size: 0.8rem;
}
.cta a {
  color: #3fb950;
  text-decoration: none;
}
.cta a:hover { text-decoration: underline; }
```

---

## Onboarding

### Current State

Skill level selection card: 3 options (Beginner/Intermediate/Advanced) with icons, Continue button, Skip button.

### Visual Treatment

**Layout:**
```css
.onboarding {
  display: flex;
  align-items: flex-start;
  justify-content: center;
  padding: 48px 16px;
  height: 100%;
  box-sizing: border-box;
  overflow-y: auto;
}
```

**Card:**
```css
.card {
  position: relative;
  background: #0d1117;
  border: 1px solid #30363d;
  border-left: 3px solid #238636;
  padding: 32px;
  width: 100%;
  max-width: 520px;
  border-radius: 4px;
}
.card::before {
  content: '$ set your level';
  position: absolute;
  top: -10px;
  left: 12px;
  background: #0d1117;
  padding: 0 6px;
  font-size: 0.7rem;
  color: #238636;
  font-family: 'SF Mono', monospace;
}
```

**Option buttons:**
```css
.options {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 20px;
}
.option {
  display: flex;
  align-items: center;
  gap: 12px;
  width: 100%;
  text-align: left;
  background: #0d1117;
  border: 1px solid #30363d;
  border-left: 3px solid transparent;
  border-radius: 4px;
  padding: 14px;
  cursor: pointer;
  font-family: inherit;
  color: inherit;
  transition: border-color 0.15s, background 0.15s;
  box-sizing: border-box;
}
.option:hover {
  border-color: #484f58;
  background: #161b22;
}
.option.selected {
  border-color: #238636;
  border-left: 3px solid #238636;
  background: rgba(35, 134, 54, 0.06);
}
.option-icon { font-size: 1.2rem; flex-shrink: 0; line-height: 1; }
.option-text { display: flex; flex-direction: column; gap: 2px; min-width: 0; }
.option-label {
  font-size: 0.85rem;
  color: #e2e8f0;
  font-weight: 600;
}
.option-desc {
  font-size: 0.7rem;
  color: #8b949e;
  line-height: 1.4;
}
```

**Continue button:**
```css
.continue {
  width: 100%;
  background: #238636;
  color: #000;
  border: none;
  border-radius: 4px;
  padding: 8px;
  font-size: 0.85rem;
  font-weight: 600;
  cursor: pointer;
  font-family: inherit;
  transition: background 0.15s;
}
.continue:hover:not(:disabled) { background: #2ea043; }
.continue:disabled { opacity: 0.5; cursor: not-allowed; }
```

**Skip button:**
```css
.skip {
  width: 100%;
  margin-top: 8px;
  background: transparent;
  color: #8b949e;
  border: 1px solid #30363d;
  border-radius: 4px;
  padding: 8px;
  font-size: 0.8rem;
  cursor: pointer;
  font-family: inherit;
  transition: border-color 0.15s, color 0.15s;
}
.skip:hover:not(:disabled) {
  border-color: #484f58;
  color: #c9d1d9;
}
```

**Error:**
```css
.error {
  color: #f85149;
  font-size: 0.75rem;
  margin: 10px 0 0;
}
```

### Mobile

- Card: `padding: 16px`
- Continue/Skip: `min-height: 44px; font-size: 16px`
