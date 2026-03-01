# Requirements: Initial Implementation

## Description

Build the complete MdScratchpad application from scratch — a lightweight, browser-based Markdown editor with live preview, reading mode, file operations, and a CLI launcher.

This is the first implementation, covering all core features defined in the product requirements.

## User Stories

All user stories from `docs/product-requirements.md` are in scope:

- **US-1**: Write and preview Markdown (split-pane with live rendering)
- **US-2**: Launch from command line (`mdscratchpad` command)
- **US-3**: Save content locally (download as `.md`)
- **US-4**: Load existing Markdown (open `.md` file)
- **US-5**: Export as HTML (download as `.html`)
- **US-6**: Reading mode (full-width preview toggle)

## Acceptance Criteria

| ID | Criteria |
|----|----------|
| AC-1 | Split-pane layout with editor on the left and preview on the right |
| AC-2 | Preview updates in real time as the user types |
| AC-3 | `mdscratchpad` command opens the app in the default browser |
| AC-4 | User can save editor content to a `.md` file |
| AC-5 | User can load a `.md` file into the editor |
| AC-6 | User can export rendered HTML to a file |
| AC-7 | App works fully offline |
| AC-8 | User can toggle between Edit mode and Reading mode via button and keyboard shortcut |
| AC-9 | Mode switching is instant with no perceptible delay |
| AC-10 | Markdown rendering supports CommonMark + GFM (tables, task lists, strikethrough, fenced code blocks) |
| AC-11 | Keyboard shortcuts work: `Ctrl+O`, `Ctrl+S`, `Ctrl+Shift+E`, `Ctrl+Shift+R` |

## Requirements

1. Application is a single HTML file (`app/index.html`) with embedded CSS and JS
2. `marked` library is vendored in `app/lib/marked.min.js`
3. Launcher script at `bin/mdscratchpad` uses `xdg-open`
4. No external network requests — fully offline
5. No build step — source files are the distribution
6. Total bundle size under 1MB

## Limitations

- No dark mode in the initial implementation (CSS custom properties will be used to make future addition easy)
- No auto-save or local storage persistence
- No drag-and-drop file loading
- No image preview for local image paths (browser `file://` restriction)
- Desktop Linux only — no mobile layout optimization
