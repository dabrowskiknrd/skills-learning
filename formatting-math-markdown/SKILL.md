---
name: formatting-math-markdown
description: Use when writing LaTeX formulas in a chat reply or in a Markdown file (.md) that must render in the Claude app or on GitHub, or when a formula appears as raw `$...$` text, loses its backslashes or braces, or turns the surrounding text italic.
---

# Formatting Math in Markdown

## Overview

A renderer decides whether `$…$` is a formula before the TeX engine receives it. The Claude app rejects an inline formula that fails its heuristics and prints it as raw text. GitHub runs Markdown first, which deletes backslashes before punctuation and pairs `*` and `_` into italics.

**Core rule: the display block is the safe form. Inline is reserved for short formulas built from safe characters.**

## Choose the form

| Formula | Write |
|---|---|
| A number alone (0, 1, 12) | plain text, no dollars |
| At most 50 characters, and it passes the inline rules | `$…$` |
| Anything else, and anything in doubt | display block |

## Display block

```markdown
Text before.

$$
\pi(\mathrm{d}x_1, \mathrm{d}x_2) = (\varpi_1) _ \ast\pi(\mathrm{d}x_1) \cdot \pi^{\varpi_1}(\mathrm{d}x_2 \mid x_1)
$$

Text after.
```

- `$$` stands alone on its line, with a blank line before the block and after it, and no blank line inside.
- Several lines use `\begin{aligned} … \end{aligned}` with `\\` at each line end.
- No line inside begins with `-`, `+`, `*`, `>`, `#` or `1.`; end the previous line with the operator, or begin the line with `&`.
- Inside a list item, a blank line precedes the block and the block is indented to the item text. It is never indented four spaces outside a list.

## Inline rules

**Around the dollars.** Before the opening `$`: a space, the line start or `(`. After the closing `$`: a space, the line end, or one of `. , ; : ! ? )`. A formula never touches a letter, digit, hyphen, slash, colon before it, or apostrophe after it. Rephrase: "not $\sigma$-finite" for `non-$\sigma$-finite`, "the law of $X$" for `$X$'s law`.

**Inside the dollars.**

- At most 50 characters (the Claude app prints anything over 60 as raw text), on one line, with no space after the opening `$` or before the closing `$`.
- It is a single letter, or it contains at least one of: a `\command`, `^`, `=`, `<`, `>`, `+`, a subscripted letter such as `x_1`. `$XY$`, `$2n$` and `$0$` stay raw; write `$X \cdot Y$`, `$2 \cdot n$` and 0.
- It does not end with an operator, a comma or an opening bracket.
- It does not begin with `{`. It begins with `(` only when it contains a `\command` or `^`: `$x = (x_1, x_2)$` or `$\left(x_1, x_2\right)$`, not `$(x_1, x_2)$`.
- A word of four or more letters is placed in `\text{…}` or `\operatorname{…}`: `$\operatorname{rank}(A) = n$`.
- Brackets are balanced.

## Characters to replace, inline and display

| Do not write | Write | Reason |
|---|---|---|
| `*` | `\ast`, `\cdot`, `\times` | GitHub pairs two `*` into italics |
| `\{` `\}` | `\lbrace` `\rbrace` | GitHub deletes the backslash |
| `\|` | `\lVert` `\rVert` | GitHub deletes the backslash; the Claude app prints the formula raw |
| `\,` `\;` `\!` | `\thinspace`, `\quad`, or nothing | GitHub deletes the backslash |
| `\%` `\#` `\&` `\_` | the word, outside the formula | GitHub deletes the backslash |
| `a<b` | `a < b` | read as an HTML tag |
| `"` `@` `#` and backticks | nothing | the Claude app prints the formula raw |

`\\` is written only at the end of a line inside a display block.

## Underscores in files for GitHub

An underscore next to `}`, `)`, `{` or `\` can pair with another one in the same paragraph; the text between them turns italic and both formulas stay raw (`$\hat{\theta}_n$ … $\theta_{0}$`). In a `.md` file for GitHub, write such an underscore with a space on each side: `$\hat{\theta} _ n$`, `$\theta _ {0}$`, `$(\varpi_1) _ \ast\pi$`. An underscore between two letters or digits (`x_1`, `x_i`) is safe as it stands. The Claude app does not need the spaces.

## Labelled block (card, definition, theorem)

```markdown
**Card: disintegration**

$$
\pi(\mathrm{d}x_1, \mathrm{d}x_2) = (\varpi_1) _ \ast\pi(\mathrm{d}x_1) \cdot \pi^{\varpi_1}(\mathrm{d}x_2 \mid x_1)
$$

- Why: the kernel integrated against the marginal recovers the joint distribution.
- Here: the kernel factor $\pi^{\varpi_1}(\mathrm{d}x_2 \mid x_1)$.
```

The title is a bold line of its own, the statement is a display block, and each remark is a list item. The statement is never placed inline after the bold title.

## Checking

- **A `.md` file for GitHub.** `gh api markdown -f mode=gfm -F text=@FILE.md` returns GitHub's HTML. Every formula appears inside a `<math-renderer>` element; a `$` outside those elements marks a formula that failed. The command sends the file text to GitHub, so it is used only for files meant for GitHub.
- **A chat reply.** No local check exists. When the user reports raw `$…$` text, move that formula to a display block.

## Common mistakes

| Symptom | Cause | Fix |
|---|---|---|
| A long inline formula shows as raw text in the Claude app | more than 60 characters | display block |
| `$0$` or `$XY$` shows the dollars | no math marker inside | plain 0; `$X \cdot Y$` |
| Text between two formulas is italic on GitHub | `*` or `_` paired | `\ast`; spaces around the underscore |
| Braces or thin spaces are missing on GitHub | backslash deleted | `\lbrace`, `\thinspace` |
| `$$` lines appear as text on GitHub | no blank line around the block, or a line begins with `-`, `>` or `#` | blank lines; move the operator |

## Basis

- **Claude desktop app:** rules read from the inline parser bundled with the app build of 2026-12-11 and run on test cases; confirmed on screen once (an inline formula of 109 characters stayed raw, the display block rendered). Display blocks inside block quotes and lists were not tested in the app. An app update can change these rules.
- **GitHub:** each rule was tested through GitHub's Markdown API on 2026-12-13.
- **VS Code, Obsidian, Jupyter:** not tested.
