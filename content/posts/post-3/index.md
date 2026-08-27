+++
title = 'Post 3: Markdown Feature Showcase'
date = 2023-03-15T11:00:00-07:00
draft = false
tags = ['markdown', 'showcase', 'typography', 'red', 'green', 'blue']
+++

This post serves as a comprehensive showcase of Markdown syntax, typography elements, and formatting features supported by Hugo and the **smpl** theme.

---

## Typography & Inline Formatting

Markdown allows rich inline text styling for readability and emphasis:

- **Bold text**: `**bold**` renders as **bold text**
- *Italic text*: `*italic*` or `_italic_` renders as *italic text*
- ***Bold & Italic***: `***bold & italic***` renders as ***bold and italicized text***
- ~~Strikethrough~~: `~~strikethrough~~` renders as ~~deleted or struck-through text~~
- Inline Code: `` `const answer = 42;` `` renders as `const answer = 42;`
- Highlighted text: `<mark>highlighted</mark>` renders as <mark>highlighted text</mark>
- Keyboard shortcuts: `<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>` renders as <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>
- Superscript & Subscript: `H<sub>2</sub>O` renders as H<sub>2</sub>O, and `E = mc<sup>2</sup>` renders as E = mc<sup>2</sup>
- Hyperlinks: [Hugo Website](https://gohugo.io "The world's fastest framework for building websites") and auto-linked URLs like <https://github.com>.

---

## Headings Hierarchy

Organizing content into semantic heading levels provides clean structure:

### Heading Level 3

Paragraph introducing a subtopic under heading 3. It flows naturally into subsections and provides clear visual separation.

#### Heading Level 4

Detailed subsection covering specific points or technical breakdown.

##### Heading Level 5

Fine-grained point or parameter breakdown.

###### Heading Level 6

Lowest-level heading, useful for minor notations or dictionary definitions.

---

## Blockquotes & Citations

Blockquotes are ideal for callouts, citations, and excerpts.

> "Simplicity is prerequisite for reliability."
> 
> — **Edsger W. Dijkstra**

### Multi-paragraph & Nested Quotes

> Markdown is intended to be as easy-to-read and easy-to-write as is feasible.
>
> Readability, above all else, is emphasized. A Markdown-formatted document should be publishable as-is, as plain text, without looking like it’s been marked up with tags or formatting instructions.
>
> > *Nested quote*: John Gruber, creator of Markdown.

---

## Code Blocks & Syntax Highlighting

Hugo provides fast, built-in Chroma syntax highlighting across multiple programming languages.

### TypeScript / JavaScript

```typescript
interface UserProfile {
  id: string;
  username: string;
  isActive: boolean;
  roles: string[];
}

function formatGreeting(user: UserProfile): string {
  const greeting = user.isActive ? "Welcome back" : "Hello";
  return `${greeting}, ${user.username}! (Roles: ${user.roles.join(", ")})`;
}

const currentUser: UserProfile = {
  id: "usr_101",
  username: "alex_dev",
  isActive: true,
  roles: ["admin", "editor"],
};

console.log(formatGreeting(currentUser));
```

### Python

```python
from dataclasses import dataclass
from typing import List

@dataclass
class Article:
    title: str
    tags: List[str]
    word_count: int

    @property
    def reading_time_minutes(self) -> float:
        """Estimate reading time based on average 200 WPM."""
        return round(self.word_count / 200, 1)

post = Article(title="Markdown Deep Dive", tags=["web", "hugo"], word_count=1250)
print(f"'{post.title}' estimated reading time: {post.reading_time_minutes} min")
```

### Git Diff

```diff
- const theme = "dark-mode";
+ const theme = "system-preference";
+ const autoSwitch = true;
```

---

## Lists

### Unordered & Nested Lists

* Web Development
  * Static Site Generators
    * Hugo (Fastest in Go)
    * Astro
    * 11ty
  * Modern CSS
    * Tailwind CSS
    * PostCSS
* Content Design
  * Typography & Hierarchy
  * Semantic HTML Elements

### Ordered Lists with Steps

1. **Install Hugo**: Download the extended version from GitHub releases or your package manager.
2. **Initialize Site**: Run `hugo new site my-blog --format toml`.
3. **Add Theme**: Clone or submodule your chosen theme into the `themes/` directory.
4. **Publish Content**: Create posts with `hugo new content posts/my-first-post.md`.

### Interactive Task Lists (GFM Checkboxes)

- [x] Configure Hugo template engine and typography plugin
- [x] Create reusable partials for header, footer, and navigation
- [x] Add syntax highlighting and code block styling
- [ ] Implement full-text client-side search
- [ ] Add RSS feed autodiscovery link in `<head>`

---

## Tables

GitHub Flavored Markdown tables support column alignment (left, center, right):

| Feature | Syntax | Status | Support Level |
| :--- | :---: | :---: | ---: |
| **Headings** | `# H1` to `###### H6` | ✅ Ready | Native CommonMark |
| **Tables** | `\| col \| col \|` | ✅ Ready | GFM Extension |
| **Task Lists** | `- [x] item` | ✅ Ready | GFM Extension |
| **Footnotes** | `[^1]` | ✅ Ready | Goldmark Extension |
| **Math / LaTeX** | `$$\sum x$$` | ⚙️ Optional | Passthrough / KaTeX |

---

## Bundled Images & Figures

Leaf bundles allow co-locating images directly inside the post's folder.

![Bryce Canyon National Park](bryce-canyon.jpg "Bryce Canyon National Park amphitheater and hoodoos")

*Figure 1: Bryce Canyon National Park, showcasing natural rock amphitheaters and towering red rock hoodoos.*

---

## Collapsible Content (Details & Summary)

HTML `<details>` and `<summary>` tags can be used in Markdown for expandable sections:

<details>
<summary><strong>Click here to view advanced configuration tips</strong></summary>

Here are some extra details that stay hidden until toggled:

- You can customize Goldmark options in `hugo.toml` under `[markup.goldmark.renderer]`.
- Set `unsafe = true` if you want raw HTML inside Markdown files to render directly.
- Enable `[markup.tableOfContents]` to generate automatic tables of contents.

</details>

---

## Footnotes

Footnotes are an effective way to provide supplementary references without interrupting reading flow[^1].

You can reference multiple footnotes throughout your article[^2] and Hugo automatically compiles them at the bottom of the page with back-links.

---

[^1]: Markdown was originally created in 2004 by John Gruber with substantial contributions from Aaron Swartz.
[^2]: Hugo uses Goldmark as its default Markdown parser, which is fast, compliant with CommonMark, and extensible.
