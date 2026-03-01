# Architecture

## Technology Selection

| Category | Choice | Rationale |
|----------|--------|-----------|
| Language | HTML5, CSS3, JavaScript (ES6+) | No build step, runs natively in browsers |
| Markdown Rendering | [marked](https://github.com/markedjs/marked) | Lightweight (~40KB min), CommonMark + GFM support, actively maintained |
| Syntax Highlighting | CSS-based minimal styling | Keeps bundle small; no heavy library dependency |
| Launcher | Bash script | Native Linux support, no dependencies |
| Package Manager | None | All dependencies are vendored (bundled directly) |
| Build Tool | None | No build step required; plain source files served directly |

## Development Tools and Method

### Development Tools
- **Editor**: Any text editor (no IDE dependency)
- **Browser DevTools**: For debugging and testing
- **Git**: Version control
- **Linter**: Standard browser console for JS errors; optional use of an external linter for code quality checks

### Development Method
- Single-file development: all app code lives in `index.html`
- Third-party library (`marked.min.js`) is vendored as a separate file alongside `index.html`
- No transpilation, bundling, or minification step
- Test by opening `index.html` in a browser

## Technical Constraints and Requirements

### Constraints
- **No server required**: The app must work as a static file opened in a browser (`file://` protocol) or served via a simple HTTP server
- **No network dependency**: All resources must be local; no CDN links
- **No build step**: The source files are the distribution files
- **Browser-only APIs**: File operations use browser-native APIs (`FileReader`, `Blob`, `<a download>`, `<input type="file">`)
- **Single-page**: The entire app is one page; no routing

### Browser Compatibility
- Chrome/Chromium 90+
- Firefox 90+
- Edge 90+

### Requirements
- Must work on Linux (primary target)
- Must work with `xdg-open` for CLI launching
- Must function on `file://` protocol (no CORS restrictions for local files)

## Performance Requirements

| Metric | Target | Method |
|--------|--------|--------|
| App startup | < 1 second | Measured from `xdg-open` to page rendered |
| Preview rendering | < 200ms | Debounced `input` event to rendered output |
| Mode switching | Instant (< 50ms) | CSS class toggle, no re-rendering |
| Total bundle size | < 1MB | `index.html` + `marked.min.js` |
| Memory usage | < 50MB | Typical browser tab footprint |
