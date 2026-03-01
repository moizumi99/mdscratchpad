# Product Requirements

## Product Goal

Provide a lightweight, locally-running Markdown preview and scratchpad application that allows users to write Markdown and see a live-rendered preview side by side — with zero installation beyond a web browser.

## Target User and Needs

### Target User
- Developers and technical writers who work with Markdown regularly
- Linux desktop users who want a quick, distraction-free Markdown editor
- Users who prefer local-only tools with no cloud dependency

### Needs
- Quickly jot down and preview Markdown without opening a heavy IDE
- See rendered output in real time while typing
- Launch from the command line with a simple command
- No account, internet connection, or complex setup required

## Main Functions

1. **Markdown Editor** — A text area for writing raw Markdown
2. **Live Preview** — Real-time rendered HTML preview alongside the editor
3. **Command-Line Launcher** — A shell script to open the app from the terminal
4. **Local File Operations** — Save to and load from local files
5. **Export** — Export rendered content as HTML
6. **Reading Mode** — A full-width preview-only mode for distraction-free reading, toggled quickly via a button or keyboard shortcut

## Success Criteria

- App launches in under 1 second from the command line
- Preview updates within 200ms of typing
- Works offline with no external network requests
- Total application size under 1MB (excluding browser)

## User Stories

### US-1: Write and Preview Markdown
**As a** user,
**I want to** type Markdown in an editor and see the rendered preview in real time,
**so that** I can quickly draft and verify Markdown content.

### US-2: Launch from Command Line
**As a** Linux user,
**I want to** run a single command (e.g., `mdscratchpad`) to open the app in my browser,
**so that** I can start writing immediately from my terminal workflow.

### US-3: Save Content Locally
**As a** user,
**I want to** save my Markdown content to a local file,
**so that** I can preserve my work and return to it later.

### US-4: Load Existing Markdown
**As a** user,
**I want to** load an existing `.md` file into the editor,
**so that** I can preview and edit files I've already created.

### US-6: Reading Mode
**As a** user,
**I want to** switch to a reading mode that shows only the rendered preview in full width,
**so that** I can focus on reading the content without the distraction of the raw Markdown editor.

### US-5: Export as HTML
**As a** user,
**I want to** export the rendered preview as a standalone HTML file,
**so that** I can share formatted content without requiring a Markdown viewer.

### US-7: Load File via Drag and Drop
**As a** user,
**I want to** drag and drop a `.md` file onto the editor to load it,
**so that** I can quickly open files without navigating a file picker dialog.

## Acceptance Criteria

| ID | Criteria | Verification |
|----|----------|-------------|
| AC-1 | Split-pane layout with editor on the left and preview on the right | Visual inspection |
| AC-2 | Preview updates in real time as the user types | Manual test: type and observe |
| AC-3 | `mdscratchpad` command opens the app in the default browser | Run command, verify browser opens |
| AC-4 | User can save editor content to a `.md` file via a save dialog that allows choosing filename and location | Save and verify file on disk |
| AC-5 | User can load a `.md` file into the editor | Load file and verify content |
| AC-6 | User can export rendered HTML to a file | Export and verify HTML output |
| AC-7 | App works fully offline | Disconnect network, verify all features |
| AC-8 | User can toggle between edit mode (split-pane) and reading mode (preview-only) via a button or keyboard shortcut | Toggle and verify layout changes |
| AC-9 | Mode switching is instant with no perceptible delay | Manual test: toggle and observe |
| AC-10 | User can drag and drop a `.md` file onto the editor to load it | Drag file onto editor, verify content loads |

## Functional Specification

- **Editor**: Plain text area with monospace font, line numbers optional
- **Preview**: Rendered HTML supporting standard Markdown (headings, lists, code blocks, links, images, tables, blockquotes)
- **Markdown support**: CommonMark as the baseline, plus GitHub Flavored Markdown (GFM) extensions:
  - Tables
  - Task lists (checkboxes)
  - Strikethrough
  - Fenced code blocks with syntax highlighting
- **Rendering library**: Client-side JS library with CommonMark + GFM support (e.g., `marked` or `markdown-it`)
- **File operations**: Use the browser File System Access API or fallback to download/upload for save/load
- **Drag and drop**: User can drag a `.md` file onto the editor area to load it, as an alternative to the Open button
- **View modes**: Two modes — Edit mode (split-pane with editor + preview) and Reading mode (full-width preview only). Toggle via a toolbar button and a keyboard shortcut (e.g., `Ctrl+Shift+R`)
- **Launcher**: Bash script using `xdg-open` to open the HTML file in the default browser

## Non-Functional Specification

- **Performance**: Preview rendering < 200ms; app startup < 1 second
- **Size**: Total app bundle < 1MB
- **Compatibility**: Works on modern browsers (Chrome, Firefox, Edge) on Linux
- **Privacy**: No data leaves the user's machine; all processing is local
- **Accessibility**: Keyboard-navigable; respects system font size settings
- **Maintainability**: Single-page app with no build step; plain HTML/CSS/JS
