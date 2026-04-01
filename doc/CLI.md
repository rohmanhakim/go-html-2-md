# CLI Interface Specification

## Command Format

```
html2md [options] <input.html> [output.md]
```

---

## Arguments

| Argument | Required | Description |
|----------|----------|-------------|
| `input.html` | Yes | Path to the HTML file to convert |
| `output.md` | No | Path for output file. Defaults to input name with `.md` extension |

---

## Options/Flags

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `-w`, `--overwrite` | bool | `false` | Overwrite existing output file without prompting |
| `-e`, `--extract` | bool | `true` | Enable heuristic DOM extraction |
| `--no-extract` | bool | - | Disable extraction (convert entire document) |
| `-c`, `--config` | string | `""` | Path to custom config file |
| `--blacklist-tags` | string | `""` | Comma-separated tags to blacklist (e.g., "nav,footer") |
| `--whitelist-tags` | string | `""` | Comma-separated tags to whitelist |
| `-v`, `--version` | - | - | Print version and exit |
| `-h`, `--help` | - | - | Print help and exit |

---

## Usage Examples

### Basic Usage

```bash
# Convert input.html to input.md
html2md input.html

# Convert with explicit output file
html2md input.html output.md

# Overwrite existing file
html2md --overwrite input.html output.md
```

### Extraction Control

```bash
# Disable DOM extraction (convert entire document)
html2md --no-extract input.html

# Enable extraction explicitly
html2md --extract input.html
```

### Configuration

```bash
# Use custom config file
html2md --config ./my-config.yaml input.html

# Quick blacklist override
html2md --blacklist-tags "nav,footer,aside,script" input.html

# Quick whitelist override
html2md --whitelist-tags "article,main" input.html
```

### Piping (Future Consideration)

Currently not implemented, but could be added:

```bash
# Read from stdin, write to stdout
cat input.html | html2md - - > output.md

# Read from stdin, write to file
cat input.html | html2md - output.md
```

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | General error (file not found, parse error, etc.) |
| `2` | Invalid arguments |

---

## Help Output

```
html2md - Convert HTML files to Markdown

Usage:
  html2md [options] <input.html> [output.md]

Arguments:
  input.html    Path to HTML file to convert (required)
  output.md     Output path (default: input name with .md extension)

Options:
  -w, --overwrite          Overwrite existing output file
  -e, --extract            Enable DOM extraction (default: true)
      --no-extract         Disable DOM extraction
  -c, --config <file>      Path to config file
      --blacklist-tags     Comma-separated tags to blacklist
      --whitelist-tags     Comma-separated tags to whitelist
  -v, --version            Show version
  -h, --help               Show this help

Examples:
  html2md article.html
  html2md article.html article.md
  html2md --overwrite article.html
  html2md --no-extract full-page.html
  html2md --config ./rules.yaml article.html
```

---

## Implementation Notes

### Argument Parsing

Use Go's standard `flag` package:

```go
var (
    overwrite     bool
    extract       bool
    configFile    string
    blacklistTags string
    whitelistTags string
)

func init() {
    flag.BoolVar(&overwrite, "overwrite", false, "Overwrite existing file")
    flag.BoolVar(&overwrite, "w", false, "Overwrite existing file (shorthand)")
    
    flag.BoolVar(&extract, "extract", true, "Enable DOM extraction")
    flag.BoolVar(&extract, "e", true, "Enable DOM extraction (shorthand)")
    
    flag.StringVar(&configFile, "config", "", "Path to config file")
    flag.StringVar(&configFile, "c", "", "Path to config file (shorthand)")
    
    flag.StringVar(&blacklistTags, "blacklist-tags", "", "Tags to blacklist")
    flag.StringVar(&whitelistTags, "whitelist-tags", "", "Tags to whitelist")
    
    flag.Usage = printHelp
}

func main() {
    flag.Parse()
    
    args := flag.Args()
    if len(args) < 1 {
        flag.Usage()
        os.Exit(2)
    }
    
    inputPath := args[0]
    outputPath := determineOutputPath(args)
    
    // ... processing
}
```

### Output Path Resolution

```go
func determineOutputPath(args []string) string {
    if len(args) >= 2 {
        return args[1]
    }
    
    // Default: same name as input, but with .md extension
    input := args[0]
    ext := filepath.Ext(input)
    return strings.TrimSuffix(input, ext) + ".md"
}
```

### Flag Precedence

When the same setting is provided multiple ways:

1. **CLI flags** (highest priority) - Override everything
2. **Config file** - Merged with defaults
3. **Embedded defaults** (lowest priority) - Used when not specified elsewhere