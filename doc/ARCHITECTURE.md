# Architecture Overview

## Project: go-html-2-md

A simple terminal tool to convert local HTML files to Markdown with heuristic DOM extraction.

---

## Processing Pipeline

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐     ┌──────────────┐
│  HTML File  │───> │ DOM Extraction   │───> │  MD Conversion  │───> │  Output File │
│   (input)   │     │    (filter)      │     │    (render)     │     │   (.md)      │
└─────────────┘     └──────────────────┘     └─────────────────┘     └──────────────┘
                          │
                          ▼
                   ┌──────────────────┐
                   │  Config System   │
                   │ (blacklist/etc)  │
                   └──────────────────┘
```

### Pipeline Stages

1. **HTML Parsing** - Parse raw HTML into a DOM tree using `golang.org/x/net/html`
2. **DOM Extraction** - Apply heuristic scoring to identify main content
3. **Markdown Conversion** - Transform filtered DOM to Markdown
4. **Output Writing** - Write result to file

---

## Project Structure

```
go-html-2-md/
├── main.go              # CLI entry point, argument parsing
├── extractor/
│   ├── extractor.go     # Main extraction orchestrator
│   ├── scorer.go        # Element scoring algorithm
│   └── filters.go       # Blacklist/whitelist filter logic
├── converter/
│   └── converter.go     # HTML to Markdown conversion logic
├── config/
│   ├── config.go        # Config struct and loading
│   └── defaults.go      # Embedded default rules
├── go.mod               # Go module definition
├── go.sum               # Dependency checksums
├── doc/                 # Planning documentation
│   ├── ARCHITECTURE.md
│   ├── CLI.md
│   ├── EXTRACTION.md
│   ├── CONVERTER.md
│   └── CONFIG.md
└── README.md            # User documentation
```

---

## Dependencies

Keep dependencies minimal:

| Package | Purpose | Required |
|---------|---------|----------|
| `golang.org/x/net/html` | HTML parsing | Yes |
| `gopkg.in/yaml.v3` | Config file parsing | Optional (for config file support) |

**No Cobra, no Viper** - Use standard library `flag` and `os` packages for CLI.

---

## Package Responsibilities

### `main` package
- Parse command-line arguments
- Load configuration (defaults + file overrides)
- Orchestrate the pipeline
- Handle errors and exit codes

### `extractor` package
- Parse HTML to DOM tree
- Apply blacklist filtering
- Score elements for content likelihood
- Return the "main content" subtree
- Provide clean, filtered DOM for conversion

### `converter` package
- Walk the DOM tree
- Convert HTML elements to Markdown
- Handle nested elements properly
- Preserve whitespace and formatting

### `config` package
- Define configuration struct
- Load default rules (embedded in binary)
- Load user config file (if provided)
- Merge configs with proper precedence

---

## Error Handling Strategy

- Use Go's standard error wrapping
- Provide user-friendly error messages
- Exit with appropriate codes:
  - `0` - Success
  - `1` - General error
  - `2` - Invalid arguments

---

## Design Principles

1. **Simplicity** - Minimal dependencies, straightforward code
2. **Configurability** - Sensible defaults, optional customization
3. **Robustness** - Handle malformed HTML gracefully
4. **Performance** - Process files efficiently (suitable for batch processing)