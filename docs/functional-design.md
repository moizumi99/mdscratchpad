# Functional Design

## System Structure

The application is a single-page app consisting of one HTML file with embedded CSS and JS, plus a bundled Markdown rendering library. A bash launcher script provides the command-line entry point.

```
┌─────────────────────────────────────────────────┐
│                   Browser                       │
│                                                 │
│  ┌───────────────────────────────────────────┐  │
│  │              Toolbar                      │  │
│  │  [Open] [Save] [Export HTML] [Mode Toggle]│  │
│  ├───────────────────┬───────────────────────┤  │
│  │                   │                       │  │
│  │   Markdown        │   Live Preview        │  │
│  │   Editor          │   (Rendered HTML)     │  │
│  │                   │                       │  │
│  │   (textarea)      │   (div)               │  │
│  │                   │                       │  │
│  └───────────────────┴───────────────────────┘  │
│                                                 │
│           Edit Mode (split-pane)                │
└─────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────┐
│                   Browser                       │
│                                                 │
│  ┌───────────────────────────────────────────┐  │
│  │              Toolbar                      │  │
│  │  [Open] [Save] [Export HTML] [Mode Toggle]│  │
│  ├───────────────────────────────────────────┤  │
│  │                                           │  │
│  │          Live Preview                     │  │
│  │          (Rendered HTML, full width)       │  │
│  │                                           │  │
│  │                                           │  │
│  │                                           │  │
│  └───────────────────────────────────────────┘  │
│                                                 │
│              Reading Mode                       │
└─────────────────────────────────────────────────┘
```

## Component Design

### 1. Toolbar Component

A horizontal bar at the top of the page containing action buttons.

| Button | Action | Keyboard Shortcut |
|--------|--------|--------------------|
| Open | Load a `.md` file into the editor | `Ctrl+O` |
| Save | Save editor content to a `.md` file | `Ctrl+S` |
| Export HTML | Export rendered preview as standalone HTML | `Ctrl+Shift+E` |
| Mode Toggle | Switch between Edit mode and Reading mode | `Ctrl+Shift+R` |

### 2. Editor Component

- HTML `<textarea>` element
- Monospace font for consistent character alignment
- Occupies the left half of the viewport in Edit mode
- Hidden in Reading mode
- Fires an `input` event on every keystroke to trigger preview updates
- Accepts drag-and-drop of `.md` files as an alternative to the Open button

### 3. Preview Component

- HTML `<div>` element that displays rendered HTML
- Occupies the right half of the viewport in Edit mode
- Occupies the full width in Reading mode
- Styled with a readable prose stylesheet (appropriate margins, line height, font sizing)
- Supports rendered elements: headings, paragraphs, lists, links, images, tables, code blocks, blockquotes, task lists, strikethrough

### 4. Markdown Rendering Engine

- Uses a client-side JS library (`marked` recommended)
- Configuration:
  - CommonMark-compliant
  - GFM extensions enabled (tables, task lists, strikethrough)
  - Code block syntax highlighting via a lightweight highlighter (e.g., `highlight.js` subset or built-in CSS-based styling)
- Rendering is triggered on each `input` event with debouncing (50ms) to avoid unnecessary re-renders during fast typing

### 5. Launcher Script

- Bash script (`mdscratchpad`)
- Resolves the path to `index.html` relative to the script's own location
- Opens the file in the default browser using `xdg-open`

```bash
#!/bin/bash
SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
xdg-open "$SCRIPT_DIR/index.html"
```

## Data Model

This application has no persistent data model or database. All state is transient and held in the browser:

| State | Type | Description |
|-------|------|-------------|
| `editorContent` | `string` | Current text in the editor textarea |
| `viewMode` | `"edit" \| "read"` | Current view mode |
| `currentFileName` | `string \| null` | Name of the loaded file (for save operations) |

## Use Case Diagram

```mermaid
graph TD
    User([User])

    User --> UC1[Write Markdown]
    User --> UC2[View Live Preview]
    User --> UC3[Toggle Reading Mode]
    User --> UC4[Open File]
    User --> UC5[Save File]
    User --> UC6[Export HTML]
    User --> UC7[Launch from CLI]
    User --> UC8[Drag and Drop File]

    UC1 -->|triggers| UC2
```

## File Operations Design

### Open File
1. User clicks "Open" or presses `Ctrl+O`
2. Browser shows a native file picker dialog (via `<input type="file">`)
3. Selected file is read using the `FileReader` API
4. Content is loaded into the editor textarea
5. Preview is updated automatically

### Open File via Drag and Drop
1. User drags a `.md` file onto the editor area
2. `dragover` event is intercepted with `preventDefault()` to allow the drop
3. `drop` event reads the file using the `FileReader` API
4. Content is loaded into the editor textarea
5. `currentFileName` is updated to the dropped file's name
6. Preview is updated automatically

### Save File
1. User clicks "Save" or presses `Ctrl+S`
2. If the browser supports the File System Access API (`showSaveFilePicker`):
   - A native OS save dialog opens with the current filename as the suggested name
   - User can change the filename and choose the save location
   - File is written directly to the chosen path
   - `currentFileName` is updated to the chosen name
3. Fallback (Firefox and other unsupported browsers):
   - A `prompt()` dialog asks for the filename (pre-filled with the current name)
   - File is downloaded via a dynamically created `<a>` element with `download` attribute
   - `currentFileName` is updated to the entered name
4. If the user cancels the dialog, no action is taken

### Export HTML
1. User clicks "Export HTML" or presses `Ctrl+Shift+E`
2. Current rendered HTML is wrapped in a standalone HTML template with inline styles
3. File is saved using the same save dialog mechanism as Save (native dialog or fallback)

## View Mode Switching

### Edit Mode (default)
- Split-pane layout: editor (50%) | preview (50%)
- Editor is visible and editable
- Preview updates in real time

### Reading Mode
- Preview takes full width (100%)
- Editor is hidden (`display: none`)
- Toolbar remains visible so the user can switch back
- Triggered by clicking the Mode Toggle button or pressing `Ctrl+Shift+R`

### Transition
- CSS-based instant switch (toggle a class on the container)
- No animation to keep it fast and simple
- View mode state is toggled in JS; layout responds via CSS
