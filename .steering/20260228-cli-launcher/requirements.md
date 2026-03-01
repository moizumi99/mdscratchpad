# Requirements: CLI Launcher

## Description

Create a bash launcher script at `bin/mdscratchpad` that opens the MdScratchpad application in the user's default browser.

## User Story

**US-2**: As a developer, I want to type `mdscratchpad` in my terminal to launch the app in my browser so I can start writing immediately.

## Acceptance Criteria

- AC-3: Running `bin/mdscratchpad` opens `app/index.html` in the default browser via `xdg-open`
- The script resolves the correct path to `app/index.html` regardless of the user's current working directory
- The script is executable (`chmod +x`)

## Requirements

1. Bash script at `bin/mdscratchpad`
2. Uses `xdg-open` to open the HTML file
3. Resolves `app/index.html` relative to the repository root, not the script's location
4. Works when invoked from any directory

## Limitations

- Linux only (`xdg-open` is Linux-specific)
- User must add `bin/` to their `PATH` manually or invoke with full path
