# Task List: Initial Implementation

## Tasks

### 1. Project Scaffolding
- [x] Create `app/` and `app/lib/` directories
- [x] Download `marked.min.js` into `app/lib/`
- [x] Create `.gitignore`
- **Completion criteria**: `marked.min.js` exists and contains valid JS

### 2. HTML Structure + CSS Layout
- [x] Create `app/index.html` with full HTML structure
- [x] Toolbar with 4 buttons (Open, Save, Export HTML, Reading Mode)
- [x] Split-pane layout: `<textarea>` left, `<div>` right
- [x] CSS custom properties on `:root` for theming
- [x] Reading mode CSS (`is-reading-mode` class)
- [x] Prose styling for preview pane
- [x] JS included inline (not empty — all steps implemented together)
- **Completion criteria**: Opens in browser, shows toolbar + split pane, no console errors

### 3. Live Markdown Rendering
- [x] IIFE-wrapped JS in `app/index.html`
- [x] Configure `marked` with GFM enabled
- [x] `renderPreview()` function
- [x] `debounce()` utility (50ms)
- [x] `input` event listener on textarea
- **Completion criteria**: Type Markdown — preview renders in real time

### 4. Reading Mode Toggle
- [x] `handleToggleMode()` function
- [x] Toggle `is-reading-mode` class on `.app`
- [x] Button label switches between "Reading Mode" / "Edit Mode"
- **Completion criteria**: Click toggle — editor hides, preview full-width. Click again — restores.

### 5. File Open
- [x] Hidden `<input type="file">` element
- [x] `FileReader` reads selected file into textarea
- [x] `currentFileName` updated
- [x] Preview re-rendered on load
- **Completion criteria**: Open a `.md` file — content appears in editor and preview

### 6. File Save + HTML Export
- [x] `downloadFile()` helper (Blob → objectURL → `<a download>`)
- [x] Save downloads editor content as `.md`
- [x] Export wraps preview HTML in standalone HTML template, downloads as `.html`
- **Completion criteria**: Save downloads `.md`, Export downloads `.html` that renders standalone

### 7. Keyboard Shortcuts
- [x] Single `keydown` listener on `document`
- [x] `Ctrl+O` → open, `Ctrl+S` → save
- [x] `Ctrl+Shift+E` → export, `Ctrl+Shift+R` → toggle mode
- [x] `preventDefault()` suppresses browser defaults
- **Completion criteria**: All 4 shortcuts work, browser defaults suppressed
