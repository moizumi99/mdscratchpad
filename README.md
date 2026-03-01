# MdScratchpad

A lightweight, local-only Markdown editor with live preview. Write Markdown on the left, see rendered output on the right — no installation, no internet, no account required.

## Features

- **Live Preview** — Real-time rendered HTML as you type
- **Reading Mode** — Full-width preview-only mode for distraction-free reading (`Ctrl+Shift+R`)
- **File Operations** — Open and save `.md` files locally with a save dialog for choosing filename and location
- **Drag and Drop** — Drop a `.md` file onto the editor to load it
- **Export HTML** — Export rendered content as a standalone `.html` file
- **Keyboard Shortcuts** — `Ctrl+O` Open, `Ctrl+S` Save, `Ctrl+Shift+E` Export, `Ctrl+Shift+R` Toggle Reading Mode
- **GFM Support** — Tables, task lists, strikethrough, fenced code blocks
- **Fully Offline** — No network requests, everything runs locally in your browser

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, or Edge)
- Linux desktop (for the CLI launcher)

### Launch from the Command Line

```bash
bin/mdscratchpad
```

This opens `app/index.html` in your default browser using `xdg-open`.

### Open Directly

You can also open `app/index.html` directly in your browser.

## Version History

| Version | Date | Description |
|---------|------|-------------|
| 0.3.0 | 2026-02-28 | Save and Export now show a save dialog for filename and location selection |
| 0.2.0 | 2026-02-28 | Add drag-and-drop file loading |
| 0.1.0 | 2026-02-28 | Initial implementation — editor, live preview, reading mode, file operations, HTML export, CLI launcher |
