# Repository Structure

## Folder and File Structure

```
mdscratchpad/
├── CLAUDE.md                  # Project instructions for Claude Code
├── README.md                  # User guide and project overview
├── docs/                      # Product documents
│   ├── product-requirements.md
│   ├── functional-design.md
│   ├── architecture.md
│   ├── repository-structure.md
│   ├── development-guidelines.md
│   └── glossary.md
├── .steering/                 # Task documents (per-task folders)
│   └── [YYYYMMDD]-[title]/
│       ├── requirements.md
│       ├── design.md
│       └── tasklist.md
├── app/                       # Application source files
│   ├── index.html             # Main application (HTML + embedded CSS/JS)
│   └── lib/                   # Vendored third-party libraries
│       └── marked.min.js      # Markdown rendering library
└── bin/                       # Command-line scripts
    └── mdscratchpad           # Launcher script (bash)
```

## Role of Each Folder

| Folder | Role |
|--------|------|
| `/` (root) | Project root; contains `CLAUDE.md`, `README.md`, and config files only |
| `docs/` | Product-level documents defining what to build and how |
| `.steering/` | Temporary per-task documents for tracking current work |
| `app/` | All application source files served to the browser |
| `app/lib/` | Vendored third-party JS libraries (no package manager) |
| `bin/` | Executable scripts for CLI usage |

## File Placement Rules

1. **Application code** goes in `app/`. The main entry point is `app/index.html`
2. **Third-party libraries** are vendored into `app/lib/`. Do not use CDN links or a package manager
3. **CLI scripts** go in `bin/`. Scripts must be executable (`chmod +x`)
4. **Product documents** go in `docs/`. One file per topic as defined in `CLAUDE.md`
5. **Task documents** go in `.steering/[YYYYMMDD]-[title]/`. Create a new folder for each task
6. **User-facing documents** (`README.md`) stay in the project root
7. **Do not place application code in the root folder**
8. **No `node_modules/`, `dist/`, or `build/` folders** — there is no build step
