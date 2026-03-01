# Design: Add Drag-and-Drop File Loading

## Implementation Tactics

The drag-and-drop feature is implemented entirely within the existing IIFE in `app/index.html`. No new files, libraries, or HTML elements are required. The implementation adds two event listeners (`dragover`, `drop`) on `elEditor` and a helper function to load a dropped file.

## Components to Change

### `app/index.html` — JavaScript section only

#### 1. New constant for accepted file extensions

Add to the Constants section (after line 295):

```javascript
const ACCEPTED_EXTENSIONS = ['.md', '.markdown', '.txt', '.text'];
```

This keeps the accepted types consistent with the existing `<input type="file" accept=".md,.markdown,.txt,.text">` and centralizes the check for reuse.

#### 2. New handler function: `handleDrop`

Add to the File Operations section (after `handleFileSelected`, around line 358):

```javascript
function handleDrop(e) {
  e.preventDefault();
  const file = e.dataTransfer.files[0];
  if (!file) return;
  const ext = file.name.substring(file.name.lastIndexOf('.')).toLowerCase();
  if (!ACCEPTED_EXTENSIONS.includes(ext)) return;
  const reader = new FileReader();
  reader.onload = function (ev) {
    elEditor.value = ev.target.result;
    currentFileName = file.name;
    renderPreview();
    if (elApp.classList.contains('is-reading-mode')) {
      handleToggleMode();
    }
  };
  reader.readAsText(file);
}
```

Key behaviors:
- Calls `e.preventDefault()` to stop the browser from navigating to the file
- Takes only the first file from the drop
- Validates the file extension against `ACCEPTED_EXTENSIONS`
- Reuses the same FileReader pattern as `handleFileSelected`
- Switches to Edit mode if currently in Reading mode

#### 3. New event listeners

Add to the Event Listeners section (after line 413):

```javascript
elEditor.addEventListener('dragover', function (e) {
  e.preventDefault();
});
elEditor.addEventListener('drop', handleDrop);
```

The `dragover` listener with `preventDefault()` is required for the browser to allow the `drop` event to fire.

## Data Structure Changes

None. The existing `currentFileName` state variable is reused.

## Impact Analysis

| Area | Impact |
|------|--------|
| Existing Open button | No change — continues to work via file input |
| Keyboard shortcut `Ctrl+O` | No change |
| Reading mode | Drop switches to Edit mode automatically |
| File types | Same filter as existing file input |
| Code size | ~20 lines of JS added |
| HTML/CSS | No changes |
