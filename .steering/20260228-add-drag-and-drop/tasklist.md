# Task List: Add Drag-and-Drop File Loading

## Tasks

| # | Task | Status |
|---|------|--------|
| 1 | Add `ACCEPTED_EXTENSIONS` constant to the Constants section | Done |
| 2 | Add `handleDrop` function to the File Operations section | Done |
| 3 | Add `dragover` and `drop` event listeners to the Event Listeners section | Done |
| 3b | Add `dragover` and `drop` event listeners on Preview pane for Reading mode support | Done |
| 4 | Manual test: drag and drop a `.md` file in Edit mode, verify content loads and preview updates | Done |
| 5 | Manual test: drag and drop while in Reading mode, verify it switches to Edit mode | Done |
| 6 | Manual test: drag a non-markdown file (e.g. `.png`), verify it is ignored | Done |
| 7 | Manual test: verify existing Open button and `Ctrl+O` still work | Done |
| 8 | Verify no browser console errors | Done |
| 9 | Load README.md on startup via launcher-generated `startup-content.js` | Done |

## Completion Criteria

- All implementation tasks (1–3) are done
- All manual test tasks (4–8) pass
- No regressions in existing functionality
