# Development Guidelines

## Coding Rules

1. **No build step** — all code must run directly in the browser without transpilation or bundling
2. **ES6+ JavaScript** — use modern syntax (`const`/`let`, arrow functions, template literals, etc.) but avoid features requiring polyfills
3. **No external network requests** — all resources must be local
4. **Single HTML file** — all application CSS and JS are embedded in `app/index.html` using `<style>` and `<script>` tags
5. **Vendored libraries only** — third-party code goes in `app/lib/` as standalone files, loaded via `<script src>`
6. **No global namespace pollution** — wrap application JS in an IIFE or use a single app namespace object

## Naming Conventions

### Files and Folders
- Lowercase with hyphens for multi-word names: `index.html`, `marked.min.js`
- Bash scripts: no extension, lowercase with hyphens: `mdscratchpad`

### JavaScript
- **Variables and functions**: camelCase (`editorContent`, `toggleViewMode`)
- **Constants**: UPPER_SNAKE_CASE (`DEFAULT_FILENAME`, `DEBOUNCE_MS`)
- **DOM element references**: prefix with `el` (`elEditor`, `elPreview`, `elToolbar`)
- **Event handlers**: prefix with `handle` (`handleInput`, `handleSave`)

### CSS
- **Class names**: lowercase with hyphens (`toolbar-btn`, `preview-pane`)
- **State classes**: prefix with `is-` (`is-reading-mode`, `is-active`)
- **JS-hook classes**: prefix with `js-` if a class is only used by JS, not for styling

## Styling Rules

1. **Embedded CSS** — all styles in a `<style>` block inside `index.html`
2. **No CSS frameworks** — plain CSS only
3. **CSS custom properties** for theming values (colors, fonts, spacing) to enable future dark mode support
4. **Mobile-responsive not required** — desktop Linux is the primary target, but avoid hardcoded pixel widths where flexbox/percentage works just as well
5. **Readable prose styling** for the preview pane — appropriate line height (~1.6), max-width for readability, sensible margins on headings/paragraphs

## Test Rules

1. **Manual testing** — the primary test method is opening `app/index.html` in a browser and verifying functionality
2. **Test checklist** — after each change, verify:
   - Editor accepts input and preview updates in real time
   - Mode toggle switches between Edit and Reading mode
   - Open file loads content into the editor
   - Drag and drop a `.md` file onto the editor loads content
   - Save file shows a save dialog allowing filename and location selection
   - Export HTML shows a save dialog allowing filename and location selection
   - Keyboard shortcuts work (`Ctrl+O`, `Ctrl+S`, `Ctrl+Shift+E`, `Ctrl+Shift+R`)
   - No errors in the browser console
3. **Cross-browser** — test on at least Chrome and Firefox

## Git Repository Rules

1. **Commit messages**: imperative mood, concise summary (e.g., "Add file open functionality")
2. **Branch strategy**: `main` is the stable branch; use feature branches for development
3. **Do not commit**:
   - OS-specific files (`.DS_Store`, `Thumbs.db`)
   - Editor config files (`.vscode/`, `.idea/`)
   - Temporary files
4. **`.gitignore`** should exclude common unwanted files
