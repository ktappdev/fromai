# New Task — Treatment Doc

## Current State

Single-column form page: title input, description textarea, language select, starter code textarea, create button. Max-width 640px, centered. Terminal prompt prefixes on labels.

## Visual Treatment

### Page Heading

```css
h2 {
  margin-top: 0;
  color: #e2e8f0;
  font-size: 0.9rem;
  font-weight: 600;
}
h2::before { content: '$ '; color: #238636; }
```

### Form Fields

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
```

### Inputs / Textareas / Select

```css
.field input,
.field textarea,
.field select {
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
.field input:focus,
.field textarea:focus,
.field select:focus {
  border-color: #238636;
}
.field textarea {
  resize: vertical;
  min-height: 100px;
  line-height: 1.5;
}
```

### Starter Code Textarea

Larger, `rows="8"`. Placeholder: `// TODO: paste starter code here...`

### Language Select

Dropdown with monospace font. Options: TypeScript, JavaScript, Python, Go, Rust, Java, C++, Plain text.

### Submit Button

```css
button[type='submit'] {
  background: #238636;
  color: #000;
  border: none;
  padding: 8px 16px;
  font-size: 0.85rem;
  font-weight: 600;
  cursor: pointer;
  font-family: inherit;
  border-radius: 4px;
  transition: background 0.15s;
}
button[type='submit']:hover:not(:disabled) {
  background: #2ea043;
}
button[type='submit']:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
```

### Error State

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

## CSS Patterns

```css
/* Form layout */
form {
  max-width: 640px;
  margin: 32px auto;
  padding: 0 24px;
}

/* Field spacing */
.field + .field { margin-top: 0; }
```

## Interactive States

- Input focus: border → `#238636`
- Select hover: border → `#484f58`
- Submit: green → brighter green
- Disabled: opacity 0.5

## New Components

None.

## Mobile

- Form: `margin: 16px; padding: 0`
- Inputs: `font-size: 16px; padding: 12px 10px`
- Submit: `font-size: 16px; padding: 12px 16px; min-height: 44px; width: 100%`
