# Design: Initial Implementation

## Overview

Build MdScratchpad as a single-page application consisting of one HTML file (`app/index.html`) with embedded CSS and JavaScript, plus a vendored Markdown rendering library (`app/lib/marked.min.js`).

## Architecture

```
app/index.html          ← Single entry point (HTML + CSS + JS)
app/lib/marked.min.js   ← Vendored Markdown parser (CommonMark + GFM)
```

All application logic lives inside `app/index.html` in an IIFE-wrapped `<script>` block. No build step, no server, no network requests.

## Component Design

### Toolbar
- Horizontal bar at the top of the viewport
- Contains 4 buttons: Open, Save, Export HTML, Reading Mode / Edit Mode
- Always visible in both Edit and Reading modes

### Editor Pane
- `<textarea>` element occupying the left half of the viewport (below toolbar)
- Monospace font for editing
- Hidden (`display: none`) when in Reading mode

### Preview Pane
- `<div>` element occupying the right half of the viewport (below toolbar)
- Rendered HTML output from `marked.parse()`
- Expands to full width in Reading mode
- Styled for readable prose (line-height ~1.6, sensible margins, styled headings/lists/tables/code/blockquotes)

### View Mode Switching
- CSS class `is-reading-mode` on `.app` container
- Toggle is instant — CSS only, no animation
- Editor hidden, preview full-width in Reading mode

## Data Flow

```
User types in <textarea>
  → input event (debounced 50ms)
  → marked.parse(editorContent)
  → preview.innerHTML = result
```

## State Variables

| Variable | Type | Description |
|----------|------|-------------|
| `currentFileName` | `string` | Name used for Save download (default: `untitled.md`) |

View mode is tracked via the presence/absence of the `is-reading-mode` CSS class on the `.app` container.

## File Operations

### Open
1. Hidden `<input type="file" accept=".md,.markdown,.txt">` triggered by Open button
2. `FileReader.readAsText()` loads content into textarea
3. `currentFileName` updated to opened file's name
4. Preview re-rendered

### Save
1. Create `Blob` from textarea content (`text/markdown`)
2. Create temporary `<a>` with `download` attribute set to `currentFileName`
3. Trigger click, then revoke object URL

### Export HTML
1. Wrap `preview.innerHTML` in a standalone HTML template with inline styles
2. Download as `.html` using same mechanism as Save

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+O` | Open file |
| `Ctrl+S` | Save file |
| `Ctrl+Shift+E` | Export HTML |
| `Ctrl+Shift+R` | Toggle reading mode |

Single `keydown` listener on `document` with `preventDefault()` to suppress browser defaults.

## CSS Theming Preparation

CSS custom properties on `:root` for colors, fonts, and spacing. This enables future dark mode support without structural changes.

## Impact Analysis

- No existing code to modify — this is a greenfield implementation
- No dependencies beyond the vendored `marked.min.js`
- No data migration needed
