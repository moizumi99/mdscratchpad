# Design: CLI Launcher

## Overview

A minimal bash script that resolves the path to `app/index.html` and opens it with `xdg-open`.

## Implementation

The script lives at `bin/mdscratchpad`. Since `app/index.html` is one level up from `bin/`, the script resolves its own directory, then navigates to `../app/index.html`.

```bash
#!/bin/bash
SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
xdg-open "$SCRIPT_DIR/../app/index.html"
```

## Impact Analysis

- No existing code modified
- New file: `bin/mdscratchpad`
