# Requirements: Add Drag-and-Drop File Loading

## Description

Add the ability for users to load a `.md` file by dragging and dropping it onto the editor area, as an alternative to the existing Open button and `Ctrl+O` shortcut. This was listed as a limitation in the initial implementation and has now been added to the product documents.

## User Stories

- **US-7**: Load File via Drag and Drop — drag and drop a `.md` file onto the editor to load it without navigating a file picker dialog

## Acceptance Criteria

| ID | Criteria |
|----|----------|
| AC-10 | User can drag and drop a `.md` file onto the editor to load it |

## Requirements

1. The editor `<textarea>` area accepts file drops
2. `dragover` event is intercepted with `preventDefault()` to allow the drop
3. `drop` event reads the first dropped file using the `FileReader` API
4. Only `.md`, `.markdown`, `.txt`, and `.text` files are accepted (consistent with the existing file input filter)
5. File content is loaded into the editor textarea
6. `currentFileName` is updated to the dropped file's name
7. Preview is updated automatically after loading
8. No visual drag indicator is required in this iteration (keep it simple)
9. Works in both Edit mode and Reading mode (if dropped while in Reading mode, switch to Edit mode)

## Limitations

- Only the first file is loaded if multiple files are dropped
- No visual feedback (highlight/overlay) during the drag hover — may be added in a future iteration
