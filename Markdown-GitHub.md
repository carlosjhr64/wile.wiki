# Markdown (GitHub)

The reference for the Markdown this wiki is written in: GitHub-Flavored
Markdown (GFM) as rendered by GitHub wikis. Everything on this page is
in use somewhere in these pages, or is the house style for adding new
ones. For the complete specification, see GitHub's own docs,
[GitHub Flavored Markdown Spec](https://github.github.com/gfm/) and
[Basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).

## Wiki pages and links

- A page is a Markdown file in the wiki repository. The file name is
  the page name with spaces replaced by hyphens: this page is
  `Markdown-GitHub.md`, and its title reads "Markdown GitHub".
- Link between wiki pages with the wiki syntax, display text first,
  file name second:

  ```markdown
  [[Wile Sysexits|Wile-Sysexits]]
  [[Home]]
  ```

  `[[Home]]` needs no target when the display text *is* the page name.
- Link out to the web with ordinary Markdown:
  `[text](https://example.com)`.
- Link within a page with an anchor: `[Gates](#gates)`. Anchors are
  the heading text, lowercased, with spaces as hyphens and punctuation
  removed.
- Reference-style links keep long URLs out of the prose:

  ```markdown
  See the [sysexits reference][exit-codes].

  [exit-codes]: Exit-Codes
  ```

## Headings and structure

```markdown
# Page title (exactly one per page)
## Section
### Subsection
```

Leave a blank line before and after every heading, list, and code
block. The blank lines are for the reader — but one case is not
just style: `---` on the line after a paragraph is not a rule at
all, it is a setext heading for the paragraph above it. Keep the
blank lines and `---` stays a rule.

## Text formatting

| Syntax | Result |
|---|---|
| `*italic*` or `_italic_` | *italic* |
| `**bold**` | **bold** |
| `` `code` `` | `code` — for commands, file names, and values |
| `~~struck~~` | ~~struck~~ |
| `\*escaped\*` | \*escaped\* — a backslash disarms any marker |

Quote with `>`:

> Blockquotes are for quoting. This wiki prefers them sparingly —
> paraphrase and cite instead.

## Lists

- Hyphen bullets, two spaces of indent per nesting level.
- A numbered list renumbers itself; write `1.` for every item and
  let the renderer count.
- Task lists render as checkboxes in issues and pull requests:

  ```markdown
  - [x] Landed
  - [ ] Still open
  ```

A list item that wraps onto the next line aligns its continuation
with the item text, the way the items in this list do.

## Code

Inline code uses single backticks, as in `wile install`. Fenced
blocks take a language name for syntax highlighting:

````markdown
```ruby
puts 'Hello'
```

```console
$ wile oscheck
```
````

Use `console` for terminal sessions (with the `$` prompt), `ruby` for
Ruby, `bash` for shell scripts, and no language for plain output.
Inside a fenced block nothing is formatting — backticks, brackets,
and `[[wiki links]]` all stay literal, which is why the examples on
this page are shown in fences. To fence a fence, wrap it in a longer
run of backticks (four, as above).

## Tables

```markdown
| Column | Column |
|---|---|
| left | right |
```

The dashes row sets alignment: `|:---|` left, `|---:|` right,
`|:---:|` centered. Keep cell text short; a table is a summary, not a
paragraph store. Escape a literal pipe inside a cell as `\|`.

## Images

An image committed to the wiki repository is referenced by file
name, and renders inline:

```markdown
![Alt text](fluffy.png)
```

Size and placement need raw HTML, which GitHub allows in Markdown:

```html
<img src="fluffy.png" width="120" align="right" alt="Fluffy">
```

Always write alt text — it is what shows when the image cannot, and
what a screen reader reads.

## The rest of the toolkit

- **Horizontal rule:** `---` on its own line, blank lines around it.
- **Collapsible detail:** the `<details>`/`<summary>` HTML pair,
  for material a reader may want but shouldn't have to scroll past.
- **Alerts** (rendered as coloured callouts):

  ```markdown
  > [!NOTE]
  > Background worth knowing.
  ```

  GitHub defines `NOTE`, `TIP`, `IMPORTANT`, `WARNING`, and
  `CAUTION`.
- **Autolinks:** a bare URL or a commit SHA pasted into prose links
  itself on GitHub — but in a wiki page, prefer a named link; the
  reader should know where a link goes before following it.

## House style for this wiki

- One `#` title per page, matching the page's sidebar entry or
  carrying a subtitle beyond it.
- Cross-reference liberally with `[[wiki links]]` — a fact lives on
  one page, and other pages link to it rather than repeating it.
- Code, commands, exit codes, and file paths in backticks.
- Dates as `YYYY-MM-DD` when a claim was verified or a decision was
  made; a fact without a date rots silently.
