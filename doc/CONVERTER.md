# HTML to Markdown Converter

## Overview

Converts the extracted DOM tree into clean, well-formatted Markdown.

---

## Conversion Approach

### Strategy: Recursive Tree Walking

```
func Convert(node *html.Node) string {
    switch node.Type {
    case html.DocumentNode:
        return convertChildren(node)
    case html.ElementNode:
        return convertElement(node)
    case html.TextNode:
        return escapeMarkdown(node.Data)
    default:
        return ""
    }
}
```

---

## Element Conversion Rules

### Headings

| HTML | Markdown |
|------|----------|
| `<h1>Text</h1>` | `# Text` |
| `<h2>Text</h2>` | `## Text` |
| `<h3>Text</h3>` | `### Text` |
| `<h4>Text</h4>` | `#### Text` |
| `<h5>Text</h5>` | `##### Text` |
| `<h6>Text</h6>` | `###### Text` |

```go
func convertHeading(node *html.Node, level int) string {
    text := extractText(node)
    prefix := strings.Repeat("#", level)
    return fmt.Sprintf("%s %s\n\n", prefix, text)
}
```

### Paragraphs

| HTML | Markdown |
|------|----------|
| `<p>Text</p>` | `Text\n\n` |

```go
func convertParagraph(node *html.Node) string {
    text := convertInline(node)
    return text + "\n\n"
}
```

### Text Formatting

| HTML | Markdown |
|------|----------|
| `<strong>Text</strong>` | `**Text**` |
| `<b>Text</b>` | `**Text**` |
| `<em>Text</em>` | `*Text*` |
| `<i>Text</i>` | `*Text*` |
| `<del>Text</del>` | `~~Text~~` |
| `<s>Text</s>` | `~~Text~~` |
| `<code>Text</code>` | `` `Text` `` |
| `<mark>Text</mark>` | `==Text==` (extended MD) |

```go
func convertStrong(node *html.Node) string {
    return "**" + convertInline(node) + "**"
}

func convertEm(node *html.Node) string {
    return "*" + convertInline(node) + "*"
}

func convertDel(node *html.Node) string {
    return "~~" + convertInline(node) + "~~"
}

func convertInlineCode(node *html.Node) string {
    return "`" + extractText(node) + "`"
}
```

### Links

| HTML | Markdown |
|------|----------|
| `<a href="url">Text</a>` | `[Text](url)` |
| `<a href="url" title="tip">Text</a>` | `[Text](url "tip")` |

```go
func convertLink(node *html.Node) string {
    text := convertInline(node)
    href := getAttr(node, "href")
    title := getAttr(node, "title")
    
    if title != "" {
        return fmt.Sprintf(`[%s](%s "%s")`, text, href, title)
    }
    return fmt.Sprintf("[%s](%s)", text, href)
}
```

### Images

| HTML | Markdown |
|------|----------|
| `<img src="url" alt="Alt">` | `![Alt](url)` |
| `<img src="url" alt="Alt" title="tip">` | `![Alt](url "tip")` |

```go
func convertImage(node *html.Node) string {
    src := getAttr(node, "src")
    alt := getAttr(node, "alt")
    title := getAttr(node, "title")
    
    if title != "" {
        return fmt.Sprintf(`![%s](%s "%s")`, alt, src, title)
    }
    return fmt.Sprintf("![%s](%s)", alt, src)
}
```

### Code Blocks

| HTML | Markdown |
|------|----------|
| `<pre><code>code</code></pre>` | Fenced code block |
| `<pre><code class="lang-go">code</code></pre>` | Fenced with language |

````go
func convertCodeBlock(node *html.Node) string {
    // Get language from class
    lang := ""
    for child := node.FirstChild; child != nil; child = child.NextSibling {
        if child.Type == html.ElementNode && child.Data == "code" {
            class := getAttr(child, "class")
            lang = extractLanguage(class) // e.g., "language-go" -> "go"
        }
    }
    
    code := extractTextContent(node)
    
    return fmt.Sprintf("```%s\n%s\n```\n\n", lang, code)
}
````

### Lists

#### Unordered Lists

| HTML | Markdown |
|------|----------|
| `<ul><li>Item</li></ul>` | `- Item` |

```go
func convertUnorderedList(node *html.Node, indent int) string {
    var result strings.Builder
    
    for child := node.FirstChild; child != nil; child = child.NextSibling {
        if child.Type == html.ElementNode && child.Data == "li" {
            prefix := strings.Repeat("  ", indent) + "- "
            result.WriteString(prefix + convertListItem(child, indent) + "\n")
        }
    }
    
    return result.String() + "\n"
}
```

#### Ordered Lists

| HTML | Markdown |
|------|----------|
| `<ol><li>Item</li></ol>` | `1. Item` |

```go
func convertOrderedList(node *html.Node, indent int) string {
    var result strings.Builder
    counter := 1
    
    for child := node.FirstChild; child != nil; child = child.NextSibling {
        if child.Type == html.ElementNode && child.Data == "li" {
            prefix := fmt.Sprintf("%s%d. ", strings.Repeat("  ", indent), counter)
            result.WriteString(prefix + convertListItem(child, indent) + "\n")
            counter++
        }
    }
    
    return result.String() + "\n"
}
```

#### Nested Lists

```go
func convertListItem(node *html.Node, indent int) string {
    var result strings.Builder
    
    for child := node.FirstChild; child != nil; child = child.NextSibling {
        if child.Type == html.ElementNode {
            switch child.Data {
            case "ul":
                result.WriteString("\n" + convertUnorderedList(child, indent+1))
            case "ol":
                result.WriteString("\n" + convertOrderedList(child, indent+1))
            default:
                result.WriteString(convertInline(child))
            }
        } else if child.Type == html.TextNode {
            result.WriteString(child.Data)
        }
    }
    
    return strings.TrimSpace(result.String())
}
```

### Blockquotes

| HTML | Markdown |
|------|----------|
| `<blockquote>Text</blockquote>` | `> Text` |
| Nested blockquotes | `>> Nested` |

```go
func convertBlockquote(node *html.Node, depth int) string {
    content := convertChildren(node)
    lines := strings.Split(strings.TrimSpace(content), "\n")
    
    prefix := strings.Repeat(">", depth) + " "
    
    var result strings.Builder
    for _, line := range lines {
        result.WriteString(prefix + line + "\n")
    }
    
    return result.String() + "\n"
}
```

### Horizontal Rule

| HTML | Markdown |
|------|----------|
| `<hr>` | `---` |
| `<hr/>` | `---` |

```go
func convertHR() string {
    return "---\n\n"
}
```

### Line Break

| HTML | Markdown |
|------|----------|
| `<br>` | `  \n` (two spaces + newline) |
| `<br/>` | `  \n` |

```go
func convertBR() string {
    return "  \n"  // Two spaces for Markdown line break
}
```

### Tables

| HTML | Markdown |
|------|----------|
| `<table>...</table>` | Markdown table |

```html
<table>
  <thead>
    <tr><th>Header 1</th><th>Header 2</th></tr>
  </thead>
  <tbody>
    <tr><td>Cell 1</td><td>Cell 2</td></tr>
  </tbody>
</table>
```

```markdown
| Header 1 | Header 2 |
| --- | --- |
| Cell 1 | Cell 2 |
```

```go
func convertTable(node *html.Node) string {
    var result strings.Builder
    var headers []string
    var rows [][]string
    
    // Extract headers and rows
    for child := node.FirstChild; child != nil; child = child.NextSibling {
        if child.Type == html.ElementNode {
            switch child.Data {
            case "thead":
                headers = extractTableRow(child)
            case "tbody", "tfoot":
                rows = append(rows, extractTableRows(child)...)
            }
        }
    }
    
    // If no thead, check first row
    if len(headers) == 0 && len(rows) > 0 {
        headers = rows[0]
        rows = rows[1:]
    }
    
    // Build markdown table
    if len(headers) > 0 {
        result.WriteString("| " + strings.Join(headers, " | ") + " |\n")
        result.WriteString("| " + strings.Repeat("--- | ", len(headers)) + "\n")
        
        for _, row := range rows {
            result.WriteString("| " + strings.Join(row, " | ") + " |\n")
        }
    }
    
    return result.String() + "\n"
}
```

### Definition Lists (Extended)

| HTML | Markdown |
|------|----------|
| `<dl><dt>Term</dt><dd>Definition</dd></dl>` | Custom format |

```markdown
**Term**
: Definition
```

---

## Ignored Elements

These elements are converted to their text content only (no Markdown output):

| Element | Behavior |
|---------|----------|
| `div` | Extract children only |
| `span` | Extract children only |
| `figure` | Extract children only |
| `article` | Extract children only |
| `section` | Extract children only |
| `main` | Extract children only |

```go
func convertContainer(node *html.Node) string {
    return convertChildren(node)
}
```

---

## Text Processing

### Whitespace Normalization

```go
func normalizeWhitespace(text string) string {
    // Replace multiple spaces with single space
    re := regexp.MustCompile(`\s+`)
    return strings.TrimSpace(re.ReplaceAllString(text, " "))
}
```

### Markdown Escaping

Escape special characters in text content:

```go
func escapeMarkdown(text string) string {
    // Characters that need escaping in Markdown
    specialChars := []string{"\\", "`", "*", "_", "{", "}", "[", "]", "(", ")", "#", "+", "-", ".", "!", "|"}
    
    for _, char := range specialChars {
        text = strings.ReplaceAll(text, char, "\\"+char)
    }
    
    return text
}
```

**Note:** Only escape in text nodes, not in already-processed Markdown.

---

## Converter Structure

```go
package converter

import (
    "golang.org/x/net/html"
    "strings"
)

type Converter struct {
    options Options
}

type Options struct {
    EscapeMarkdown bool
    PreserveLinks  bool
    CodeBlockStyle string // "fenced" or "indented"
}

func NewConverter(opts Options) *Converter {
    return &Converter{options: opts}
}

func (c *Converter) Convert(node *html.Node) string {
    var result strings.Builder
    
    for child := node.FirstChild; child != nil; child = child.NextSibling {
        result.WriteString(c.convertNode(child))
    }
    
    return result.String()
}

func (c *Converter) convertNode(node *html.Node) string {
    switch node.Type {
    case html.TextNode:
        return node.Data
    case html.ElementNode:
        return c.convertElement(node)
    default:
        return ""
    }
}

func (c *Converter) convertElement(node *html.Node) string {
    switch node.Data {
    case "h1":
        return c.convertHeading(node, 1)
    case "h2":
        return c.convertHeading(node, 2)
    case "h3":
        return c.convertHeading(node, 3)
    case "h4":
        return c.convertHeading(node, 4)
    case "h5":
        return c.convertHeading(node, 5)
    case "h6":
        return c.convertHeading(node, 6)
    case "p":
        return c.convertParagraph(node)
    case "strong", "b":
        return c.convertStrong(node)
    case "em", "i":
        return c.convertEm(node)
    case "del", "s":
        return c.convertDel(node)
    case "code":
        return c.convertInlineCode(node)
    case "pre":
        return c.convertCodeBlock(node)
    case "a":
        return c.convertLink(node)
    case "img":
        return c.convertImage(node)
    case "ul":
        return c.convertUnorderedList(node, 0)
    case "ol":
        return c.convertOrderedList(node, 0)
    case "blockquote":
        return c.convertBlockquote(node, 0)
    case "hr":
        return c.convertHR()
    case "br":
        return c.convertBR()
    case "table":
        return c.convertTable(node)
    default:
        // Container elements - just convert children
        return c.convertChildren(node)
    }
}

func (c *Converter) convertChildren(node *html.Node) string {
    var result strings.Builder
    
    for child := node.FirstChild; child != nil; child = child.NextSibling {
        result.WriteString(c.convertNode(child))
    }
    
    return result.String()
}
```

---

## Helper Functions

```go
// Extract just text content from a node
func extractText(node *html.Node) string {
    var result strings.Builder
    
    for child := node.FirstChild; child != nil; child = child.NextSibling {
        if child.Type == html.TextNode {
            result.WriteString(child.Data)
        } else if child.Type == html.ElementNode {
            result.WriteString(extractText(child))
        }
    }
    
    return strings.TrimSpace(result.String())
}

// Get attribute value
func getAttr(node *html.Node, name string) string {
    for _, attr := range node.Attr {
        if attr.Key == name {
            return attr.Val
        }
    }
    return ""
}

// Check if element is block-level
func isBlockElement(tag string) bool {
    blockElements := []string{
        "p", "div", "h1", "h2", "h3", "h4", "h5", "h6",
        "ul", "ol", "li", "blockquote", "pre", "hr",
        "table", "thead", "tbody", "tr", "article", "section",
    }
    for _, el := range blockElements {
        if el == tag {
            return true
        }
    }
    return false
}
```

---

## Implementation Checklist

- [ ] Implement basic element converters
- [ ] Handle nested elements correctly
- [ ] Implement whitespace normalization
- [ ] Handle tables
- [ ] Handle code blocks with language detection
- [ ] Handle nested lists
- [ ] Handle nested blockquotes
- [ ] Test with various HTML inputs