# Configuration System

## Overview

The configuration system manages blacklist/whitelist rules for DOM extraction and conversion settings. It supports embedded defaults with optional file-based overrides.

---

## Configuration Sources (Precedence Order)

1. **CLI flags** (highest priority) - Override everything
2. **Config file** - Merged with defaults
3. **Embedded defaults** (lowest priority) - Built into binary

---

## Configuration File

### Location

The tool looks for configuration files in this order:

1. Path specified by `--config` flag
2. `./html2md.yaml` (current directory)
3. `./html2md.json` (current directory)
4. `~/.html2md.yaml` (home directory)
5. `~/.html2md.json` (home directory)

### YAML Format

```yaml
# html2md.yaml - Configuration file for html2md

# Extraction settings
extraction:
  # Enable/disable DOM extraction
  enabled: true
  
  # Minimum score threshold for content detection
  min_score: 10.0
  
  # Debug mode: print scores for each element
  debug: false

# Blacklist: elements to remove/ignore
blacklist:
  # HTML tags to remove entirely
  tags:
    - script
    - style
    - noscript
    - iframe
    - nav
    - header
    - footer
    - aside
    - form
    - input
    - button
    - select
    - textarea
  
  # Class name patterns (regex supported) to blacklist
  classes:
    - sidebar
    - nav
    - navigation
    - menu
    - footer
    - header
    - advertisement
    - "ad-.*"
    - "ads-.*"
    - social
    - share
    - sharing
    - comment
    - comments
    - related
    - recommended
    - suggestion
    - popup
    - modal
    - overlay
    - cookie
    - gdpr
    - privacy
  
  # ID patterns (regex supported) to blacklist
  ids:
    - sidebar
    - nav
    - navigation
    - menu
    - footer
    - header
    - comments
    - respond
    - "ad-.*"
    - "ads-.*"
    - advertisement
  
  # Attributes that indicate non-content
  attributes:
    - data-ad
    - data-sponsored
    - data-advertisement

# Whitelist: elements to prioritize
whitelist:
  # HTML tags that are likely content containers
  tags:
    - article
    - main
    - section
  
  # Class name patterns that indicate content
  classes:
    - content
    - article
    - post
    - entry
    - main
    - main-content
    - post-content
    - article-content
    - article-body
    - entry-content
  
  # ID patterns that indicate content
  ids:
    - content
    - main
    - article
    - post
    - entry

# Conversion settings
conversion:
  # Code block style: "fenced" or "indented"
  code_block_style: fenced
  
  # Escape special markdown characters
  escape_markdown: false
  
  # List bullet character
  list_bullet: "-"
  
  # Heading style: "atx" (#) or "setext" (underline)
  heading_style: atx
  
  # Horizontal rule character
  hr_char: "-"
```

### JSON Format

```json
{
  "extraction": {
    "enabled": true,
    "min_score": 10.0,
    "debug": false
  },
  "blacklist": {
    "tags": ["script", "style", "nav", "header", "footer"],
    "classes": ["sidebar", "advertisement", "social"],
    "ids": ["sidebar", "comments"]
  },
  "whitelist": {
    "tags": ["article", "main"],
    "classes": ["content", "article", "post"],
    "ids": ["content", "main"]
  },
  "conversion": {
    "code_block_style": "fenced",
    "escape_markdown": false,
    "list_bullet": "-",
    "heading_style": "atx"
  }
}
```

---

## Go Configuration Struct

```go
package config

// Config represents the full configuration
type Config struct {
    Extraction ExtractionConfig `yaml:"extraction" json:"extraction"`
    Blacklist  BlacklistConfig  `yaml:"blacklist" json:"blacklist"`
    Whitelist  WhitelistConfig  `yaml:"whitelist" json:"whitelist"`
    Conversion ConversionConfig `yaml:"conversion" json:"conversion"`
}

// ExtractionConfig controls DOM extraction behavior
type ExtractionConfig struct {
    Enabled  bool    `yaml:"enabled" json:"enabled"`
    MinScore float64 `yaml:"min_score" json:"min_score"`
    Debug    bool    `yaml:"debug" json:"debug"`
}

// BlacklistConfig defines elements to remove
type BlacklistConfig struct {
    Tags       []string `yaml:"tags" json:"tags"`
    Classes    []string `yaml:"classes" json:"classes"`
    IDs        []string `yaml:"ids" json:"ids"`
    Attributes []string `yaml:"attributes" json:"attributes"`
}

// WhitelistConfig defines elements to prioritize
type WhitelistConfig struct {
    Tags    []string `yaml:"tags" json:"tags"`
    Classes []string `yaml:"classes" json:"classes"`
    IDs     []string `yaml:"ids" json:"ids"`
}

// ConversionConfig controls Markdown output
type ConversionConfig struct {
    CodeBlockStyle string `yaml:"code_block_style" json:"code_block_style"`
    EscapeMarkdown bool   `yaml:"escape_markdown" json:"escape_markdown"`
    ListBullet     string `yaml:"list_bullet" json:"list_bullet"`
    HeadingStyle   string `yaml:"heading_style" json:"heading_style"`
    HRChar         string `yaml:"hr_char" json:"hr_char"`
}
```

---

## Default Configuration (Embedded)

```go
package config

// DefaultConfig returns the built-in default configuration
func DefaultConfig() *Config {
    return &Config{
        Extraction: ExtractionConfig{
            Enabled:  true,
            MinScore: 10.0,
            Debug:    false,
        },
        Blacklist: BlacklistConfig{
            Tags: []string{
                "script", "style", "noscript", "iframe",
                "nav", "header", "footer", "aside",
                "form", "input", "button", "select", "textarea",
            },
            Classes: []string{
                "sidebar", "nav", "navigation", "menu",
                "footer", "header", "advertisement", "ad-", "ads-",
                "social", "share", "sharing", "comment", "comments",
                "related", "recommended", "suggestion",
                "popup", "modal", "overlay",
                "cookie", "gdpr", "privacy",
            },
            IDs: []string{
                "sidebar", "nav", "navigation", "menu",
                "footer", "header", "comments", "respond",
                "ad-", "ads-", "advertisement",
            },
            Attributes: []string{
                "data-ad", "data-sponsored", "data-advertisement",
            },
        },
        Whitelist: WhitelistConfig{
            Tags: []string{"article", "main", "section"},
            Classes: []string{
                "content", "article", "post", "entry",
                "main", "main-content", "post-content",
                "article-content", "article-body", "entry-content",
            },
            IDs: []string{"content", "main", "article", "post", "entry"},
        },
        Conversion: ConversionConfig{
            CodeBlockStyle: "fenced",
            EscapeMarkdown: false,
            ListBullet:     "-",
            HeadingStyle:   "atx",
            HRChar:         "-",
        },
    }
}
```

---

## Loading Configuration

```go
package config

import (
    "encoding/json"
    "os"
    "path/filepath"
    
    "gopkg.in/yaml.v3"
)

// Load reads configuration from file and merges with defaults
func Load(path string) (*Config, error) {
    // Start with defaults
    cfg := DefaultConfig()
    
    // If no path specified, try to find config file
    if path == "" {
        path = findConfigFile()
    }
    
    if path == "" {
        return cfg, nil  // Use defaults only
    }
    
    // Read file
    data, err := os.ReadFile(path)
    if err != nil {
        return nil, err
    }
    
    // Parse based on extension
    fileCfg := &Config{}
    ext := filepath.Ext(path)
    
    switch ext {
    case ".yaml", ".yml":
        if err := yaml.Unmarshal(data, fileCfg); err != nil {
            return nil, err
        }
    case ".json":
        if err := json.Unmarshal(data, fileCfg); err != nil {
            return nil, err
        }
    default:
        // Try YAML first, then JSON
        if err := yaml.Unmarshal(data, fileCfg); err != nil {
            if err := json.Unmarshal(data, fileCfg); err != nil {
                return nil, err
            }
        }
    }
    
    // Merge with defaults (file overrides defaults)
    mergeConfigs(cfg, fileCfg)
    
    return cfg, nil
}

// findConfigFile searches for config in standard locations
func findConfigFile() string {
    candidates := []string{
        "./html2md.yaml",
        "./html2md.yml",
        "./html2md.json",
    }
    
    // Add home directory candidates
    if home, err := os.UserHomeDir(); err == nil {
        candidates = append(candidates,
            filepath.Join(home, ".html2md.yaml"),
            filepath.Join(home, ".html2md.yml"),
            filepath.Join(home, ".html2md.json"),
        )
    }
    
    for _, path := range candidates {
        if _, err := os.Stat(path); err == nil {
            return path
        }
    }
    
    return ""
}

// mergeConfigs merges file config into base config
func mergeConfigs(base, override *Config) {
    // Override extraction settings
    if override.Extraction.Enabled != base.Extraction.Enabled {
        base.Extraction.Enabled = override.Extraction.Enabled
    }
    if override.Extraction.MinScore != 0 {
        base.Extraction.MinScore = override.Extraction.MinScore
    }
    if override.Extraction.Debug {
        base.Extraction.Debug = true
    }
    
    // Append blacklist (don't replace, extend)
    base.Blacklist.Tags = append(base.Blacklist.Tags, override.Blacklist.Tags...)
    base.Blacklist.Classes = append(base.Blacklist.Classes, override.Blacklist.Classes...)
    base.Blacklist.IDs = append(base.Blacklist.IDs, override.Blacklist.IDs...)
    base.Blacklist.Attributes = append(base.Blacklist.Attributes, override.Blacklist.Attributes...)
    
    // Append whitelist
    base.Whitelist.Tags = append(base.Whitelist.Tags, override.Whitelist.Tags...)
    base.Whitelist.Classes = append(base.Whitelist.Classes, override.Whitelist.Classes...)
    base.Whitelist.IDs = append(base.Whitelist.IDs, override.Whitelist.IDs...)
    
    // Override conversion settings
    if override.Conversion.CodeBlockStyle != "" {
        base.Conversion.CodeBlockStyle = override.Conversion.CodeBlockStyle
    }
    if override.Conversion.ListBullet != "" {
        base.Conversion.ListBullet = override.Conversion.ListBullet
    }
    if override.Conversion.HeadingStyle != "" {
        base.Conversion.HeadingStyle = override.Conversion.HeadingStyle
    }
    if override.Conversion.HRChar != "" {
        base.Conversion.HRChar = override.Conversion.HRChar
    }
    if override.Conversion.EscapeMarkdown {
        base.Conversion.EscapeMarkdown = true
    }
}
```

---

## CLI Flag Integration

```go
// ApplyFlags merges CLI flag values into config
func (c *Config) ApplyFlags(flags *Flags) {
    if flags.NoExtract {
        c.Extraction.Enabled = false
    }
    if flags.BlacklistTags != "" {
        tags := strings.Split(flags.BlacklistTags, ",")
        c.Blacklist.Tags = append(c.Blacklist.Tags, tags...)
    }
    if flags.WhitelistTags != "" {
        tags := strings.Split(flags.WhitelistTags, ",")
        c.Whitelist.Tags = append(c.Whitelist.Tags, tags...)
    }
}

// Flags represents parsed CLI flags
type Flags struct {
    Overwrite     bool
    Extract       bool
    NoExtract     bool
    ConfigFile    string
    BlacklistTags string
    WhitelistTags string
}
```

---

## Pattern Matching

The config system supports regex patterns for flexible matching:

```go
package config

import (
    "regexp"
    "strings"
)

// Matcher handles pattern matching for blacklists/whitelists
type Matcher struct {
    patterns []*regexp.Regexp
}

// NewMatcher creates a matcher from pattern strings
func NewMatcher(patterns []string) *Matcher {
    m := &Matcher{}
    for _, p := range patterns {
        // Convert simple patterns to regex
        // e.g., "ad-" becomes "^ad-.*$" or ".*ad-.*"
        regex := patternToRegex(p)
        if re, err := regexp.Compile(regex); err == nil {
            m.patterns = append(m.patterns, re)
        }
    }
    return m
}

// Matches checks if a string matches any pattern
func (m *Matcher) Matches(s string) bool {
    for _, p := range m.patterns {
        if p.MatchString(s) {
            return true
        }
    }
    return false
}

// patternToRegex converts a simple pattern to regex
func patternToRegex(p string) string {
    // If it looks like a regex already, use as-is
    if strings.Contains(p, ".*") || strings.Contains(p, "^") || strings.Contains(p, "$") {
        return p
    }
    
    // Otherwise, create a case-insensitive substring match
    return "(?i)" + regexp.QuoteMeta(p)
}
```

---

## Usage Example

```go
func main() {
    // Parse CLI flags
    flags := parseFlags()
    
    // Load configuration
    cfg, err := config.Load(flags.ConfigFile)
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error loading config: %v\n", err)
        os.Exit(1)
    }
    
    // Apply CLI overrides
    cfg.ApplyFlags(flags)
    
    // Use configuration
    extractor := extractor.New(cfg)
    converter := converter.New(cfg.Conversion)
    
    // ... process files
}
```

---

## Implementation Checklist

- [ ] Define configuration structs
- [ ] Implement default configuration
- [ ] Implement file loading (YAML + JSON)
- [ ] Implement config file discovery
- [ ] Implement merging logic
- [ ] Implement pattern matcher
- [ ] Implement CLI flag integration
- [ ] Add validation