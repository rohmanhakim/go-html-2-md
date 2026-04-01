# Heuristic DOM Extraction

## Overview

The extraction phase identifies and isolates the "main content" of an HTML document, filtering out navigation, ads, sidebars, and other noise before Markdown conversion.

---

## Processing Flow

```
┌─────────────────┐
│   Parse HTML    │
│   to DOM Tree   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Apply Blacklist │
│   (remove)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Score Elements │
│  (candidates)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Select Winner   │
│ (highest score) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Extract & Clean │
│   Subtree       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Return DOM      │
│ for Conversion  │
└─────────────────┘
```

---

## Step 1: Blacklist Filtering

Remove unwanted elements entirely before scoring.

### Default Blacklisted Tags

```go
var defaultBlacklistTags = []string{
    "script", "style", "noscript", "iframe",
    "nav", "header", "footer", "aside",
    "form", "input", "button", "select", "textarea",
}
```

### Default Blacklisted Classes (Regex Patterns)

```go
var defaultBlacklistClasses = []string{
    `sidebar`, `nav`, `navigation`, `menu`,
    `footer`, `header`, `advertisement`, `ad-`, `ads-`,
    `social`, `share`, `sharing`, `comment`, `comments`,
    `related`, `recommended`, `suggestion`,
    `popup`, `modal`, `overlay`,
    `cookie`, `gdpr`, `privacy`,
}
```

### Default Blacklisted IDs (Regex Patterns)

```go
var defaultBlacklistIDs = []string{
    `sidebar`, `nav`, `navigation`, `menu`,
    `footer`, `header`, `comments`, `respond`,
    `ad-`, `ads-`, `advertisement`,
}
```

---

## Step 2: Element Scoring

Score candidate elements to find the main content container.

### Scoring Algorithm

```go
type Scorer struct {
    config *config.Config
}

func (s *Scorer) Score(node *html.Node) float64 {
    if node.Type != html.ElementNode {
        return 0
    }
    
    score := 0.0
    
    // 1. Tag bonuses
    score += s.tagBonus(node)
    
    // 2. Class/ID bonuses
    score += s.classIDBonus(node)
    
    // 3. Text content scoring
    score += s.textDensityScore(node)
    
    // 4. Link density penalty
    score -= s.linkDensityPenalty(node)
    
    // 5. Semantic indicators
    score += s.semanticScore(node)
    
    return score
}
```

### Tag Bonuses

| Tag | Score | Reason |
|-----|-------|--------|
| `article` | +25 | Semantic content tag |
| `main` | +25 | Semantic main content |
| `[role="main"]` | +25 | ARIA main landmark |
| `section` | +10 | Content section |
| `div` | +5 | Generic container |
| `span` | 0 | Usually inline |

### Class/ID Bonuses (Pattern Matching)

| Pattern | Score | Reason |
|---------|-------|--------|
| `content` | +15 | Likely main content |
| `article` | +15 | Article content |
| `post` | +15 | Blog post |
| `entry` | +15 | Entry content |
| `main` | +10 | Main section |
| `body` | +5 | Body content |
| `wrapper` | +3 | Container |

### Class/ID Penalties (Pattern Matching)

| Pattern | Score | Reason |
|---------|-------|--------|
| `sidebar` | -30 | Sidebar content |
| `nav` / `navigation` | -30 | Navigation |
| `footer` | -25 | Footer content |
| `header` | -20 | Header content |
| `comment` | -40 | Comments section |
| `ad` / `advertisement` | -50 | Advertisement |
| `social` / `share` | -40 | Social sharing |
| `related` | -20 | Related posts |
| `menu` | -25 | Menu |

### Text Density Score

Higher text-to-tag ratio indicates content over markup.

```go
func (s *Scorer) textDensityScore(node *html.Node) float64 {
    textLength := float64(countTextLength(node))
    tagCount := float64(countElementTags(node))
    
    if tagCount == 0 {
        return 0
    }
    
    density := textLength / tagCount
    
    // Normalize: good density is 15-50 characters per tag
    switch {
    case density > 30:
        return 20
    case density > 15:
        return 15
    case density > 5:
        return 10
    default:
        return density * 0.5
    }
}

func countTextLength(node *html.Node) int {
    if node.Type == html.TextNode {
        return len(strings.TrimSpace(node.Data))
    }
    
    total := 0
    for child := node.FirstChild; child != nil; child = child.NextSibling {
        total += countTextLength(child)
    }
    return total
}
```

### Link Density Penalty

High link density indicates navigation or link lists, not content.

```go
func (s *Scorer) linkDensityPenalty(node *html.Node) float64 {
    textLength := float64(countTextLength(node))
    linkTextLength := float64(countLinkTextLength(node))
    
    if textLength == 0 {
        return 0
    }
    
    linkDensity := linkTextLength / textLength
    
    // Heavy penalty for high link density
    switch {
    case linkDensity > 0.5:
        return 30  // Very high - likely nav
    case linkDensity > 0.3:
        return 15  // High - likely link list
    case linkDensity > 0.1:
        return 5   // Moderate
    default:
        return 0   // Low - likely content
    }
}

func countLinkTextLength(node *html.Node) int {
    if node.Type == html.ElementNode && node.Data == "a" {
        return countTextLength(node)
    }
    
    total := 0
    for child := node.FirstChild; child != nil; child = child.NextSibling {
        total += countLinkTextLength(child)
    }
    return total
}
```

### Semantic Score

Additional indicators of content quality.

```go
func (s *Scorer) semanticScore(node *html.Node) float64 {
    score := 0.0
    
    // Paragraph count bonus
    pCount := countElementsByTagName(node, "p")
    score += float64(pCount) * 3
    
    // Image presence (content often has images)
    imgCount := countElementsByTagName(node, "img")
    score += float64(min(imgCount, 5)) * 2
    
    // Heading presence (structured content)
    hCount := countHeadings(node)
    score += float64(hCount) * 2
    
    // Very long text blocks (likely content)
    textLength := countTextLength(node)
    if textLength > 1000 {
        score += 15
    } else if textLength > 500 {
        score += 10
    }
    
    return score
}
```

---

## Step 3: Winner Selection

```go
func (e *Extractor) findMainContent(root *html.Node) *html.Node {
    candidates := e.findAllCandidates(root)
    
    if len(candidates) == 0 {
        return root  // Fallback to full document
    }
    
    // Sort by score descending
    sort.Slice(candidates, func(i, j int) bool {
        return candidates[i].score > candidates[j].score
    })
    
    winner := candidates[0].node
    
    // Ensure minimum score threshold
    if candidates[0].score < 10 {
        return root  // No good candidate, use full document
    }
    
    return winner
}

type candidate struct {
    node  *html.Node
    score float64
}
```

---

## Step 4: Cleaning

After selecting the main content container, perform cleanup:

```go
func (e *Extractor) clean(node *html.Node) {
    // Remove remaining blacklisted elements
    e.removeBlacklisted(node)
    
    // Remove empty nodes
    e.removeEmpty(node)
    
    // Unwrap unnecessary divs (optional)
    e.unwrapGenericContainers(node)
}

func (e *Extractor) removeEmpty(node *html.Node) {
    for child := node.FirstChild; child != nil; {
        next := child.NextSibling
        
        if isEmpty(child) {
            node.RemoveChild(child)
        } else {
            e.removeEmpty(child)
        }
        
        child = next
    }
}

func isEmpty(node *html.Node) bool {
    if node.Type == html.TextNode {
        return strings.TrimSpace(node.Data) == ""
    }
    
    if node.Type == html.ElementNode {
        // Self-closing tags are never empty
        if isSelfClosing(node.Data) {
            return false
        }
        
        // Check if all children are empty
        for child := node.FirstChild; child != nil; child = child.NextSibling {
            if !isEmpty(child) {
                return false
            }
        }
        return true
    }
    
    return true
}
```

---

## Whitelist Boosting

Elements matching whitelist patterns get score bonuses:

```go
func (s *Scorer) applyWhitelistBoost(node *html.Node, baseScore float64) float64 {
    tagName := node.Data
    
    // Check if tag is whitelisted
    if contains(s.config.Whitelist.Tags, tagName) {
        baseScore += 20
    }
    
    // Check class attribute
    for _, attr := range node.Attr {
        if attr.Key == "class" {
            for _, pattern := range s.config.Whitelist.Classes {
                if matchesPattern(attr.Val, pattern) {
                    baseScore += 15
                }
            }
        }
        if attr.Key == "id" {
            for _, pattern := range s.config.Whitelist.IDs {
                if matchesPattern(attr.Val, pattern) {
                    baseScore += 15
                }
            }
        }
    }
    
    return baseScore
}
```

---

## Edge Cases

### No Clear Winner

If no element scores above threshold (e.g., 10 points):
- Return the `<body>` tag if present
- Otherwise return the root document

### Multiple High Scorers

If multiple elements have similar scores (within 10%):
- Prefer the earlier element in document order
- Or merge adjacent high-scoring elements (future enhancement)

### Nested Content

If winner contains another high-scoring element:
- Consider using the inner element instead
- Implement "shrinking" to find the most specific container

---

## Implementation Checklist

- [ ] Parse HTML with `golang.org/x/net/html`
- [ ] Implement blacklist filtering
- [ ] Implement scoring algorithm
- [ ] Implement winner selection
- [ ] Implement cleaning step
- [ ] Handle edge cases
- [ ] Add debug mode for score visualization