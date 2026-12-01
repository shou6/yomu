# Change Log

All notable changes to this extension are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.5.1]

### Fixed

- Wide tables no longer show a shadow on the edge that continues. The scrollbar shows that the table scrolls sideways.

## [0.5.0]

### Added

- Body width and margins: the body fills the window except for the left and right margins, so it grows and shrinks with the window. The margins are a percentage of the window width, set with `yomu.layout.margin` (default `10`, at least 16px).
- A **Body Width and Margins** button in the reader's title bar chooses the side margins and the maximum width. **Widen Body** and **Narrow Body** change the margins in steps of 5%. Yomu saves the values to your settings.
- Keyboard shortcuts while the reader is active: `Ctrl+Alt+F` toggles focus mode, `Ctrl+Alt+]` and `Ctrl+Alt+[` widen and narrow the body (`Cmd` on macOS).
- Code blocks have a **Copy** button, shown on hover and focus.

### Changed

- `yomu.layout.maxWidth` now defaults to `0` (no limit), so the body follows the window width. It still works as an upper limit.
- `yomu.layout.margin` (percentage) replaces `yomu.layout.padding` (pixels). Set `yomu.layout.margin` if you had changed the padding.
- Wide tables stay within the body width. The table itself scrolls sideways instead of the page, with a shadow on the side that continues. Tables are as wide as their content instead of the full body width, and short cells stay on one line.
- Nested lists: more space before the next item after a nested group, the same line height as the body, and lighter bullets and numbers.
- Nested task lists line up under the text of their parent task, and numbered lists with two or more digits get a wider left margin so the numbers stay inside the page.
- Jumping to a heading leaves a little space above it.
- Screen readers announce the close button of the zoom view in your display language.

## [0.4.0]

### Added

- Inline decoration tags from raw HTML: `<span>`, `<b>`, `<i>`, `<u>`, `<s>`, `<strike>`, `<em>`, `<strong>`, `<mark>`, `<ins>`, `<del>` and `<small>` work in text. On these and the other inline tags (`<kbd>`, `<sub>`, `<sup>`), the `style` attribute keeps text color and decoration only: `color`, `background-color`, `font-weight`, `font-style`, `text-decoration` and `font-size`, with plain values such as `red`, `#ff0000` or `rgb(…)`. Other properties, other attributes and block tags such as `<div>` are still dropped or shown as text.

## [0.3.1]

### Changed

- Marketplace: added the Visualization category and more search keywords (Mermaid, KaTeX, math, outline, focus mode, PDF, Japanese terms and others). This release does not change the extension itself.

## [0.3.0]

### Added

- Front matter: YAML front matter at the top of a file (between `---` lines) is shown as a collapsed "Front matter (N)" section with a key and value table. Lists such as `tags` appear as small labels. Set `yomu.frontMatter` to `expanded` or `hidden` to change this. Before, the front matter turned into a horizontal rule and a heading, and the heading appeared in the outline.
- Collapsible sections and a few inline tags from raw HTML: `<details>` and `<summary>` fold content as on GitHub, and `<kbd>`, `<sub>`, `<sup>` and `<br>` work in text. Attributes are dropped except `open` on `<details>`. Other tags are still shown as text, and HTML comments are hidden.
- Footnotes: `[^1]` references become superscript links, and the notes are listed at the end of the document with links back.
- Math: `$...$` inline, `$$...$$` blocks and `math` code blocks are typeset with KaTeX, the same syntax as GitHub. Prices such as `$100 and $200` stay as text, and a formula with an error shows the message in place.

### Fixed

- Tables: numbers and code in narrow columns no longer break in the middle (for example `9876543210` split over two lines). Japanese text in cells still wraps between characters as before.
- Heading anchors match GitHub when a heading has symbols between spaces: `## Setup / API` gets the ID `setup--api`, so links written for GitHub jump to the heading.

## [0.2.1]

### Fixed

- State diagrams: the two arrows between a pair of states (one each way) are drawn as smooth arcs again, instead of hooked lines that detour around their labels. Yomu now bundles Mermaid 11.17.0, the same version as VS Code's built-in Markdown preview, so diagrams look the same in both.

## [0.2.0]

### Added

- Mermaid diagrams: code blocks with the `mermaid` language are drawn as diagrams (flowcharts, sequence, class, state, Gantt, pie and more). Colors follow the reader theme, and a syntax error shows the message with the source instead of a blank area. mermaid.js is loaded only for documents that contain a Mermaid block.
- Zoom for images and diagrams: click an image or a Mermaid diagram to open it full screen. Scroll to zoom around the pointer, drag to pan, double-click to fit, and press Esc or click the backdrop to close. Diagrams stay sharp at any zoom level.
- Focus mode: dims everything except the blocks you are reading (between 30% and 55% down the screen). Turn it on with `yomu.focusMode` or the command "Yomu: Toggle Focus Mode".
- Long code blocks fold: blocks longer than `yomu.code.foldLines` (20 by default, 0 to disable) show that many lines with a "Show all N lines" button.
- Print and PDF: "Yomu: Open in Browser to Print" (also in the reader tab's ... menu) opens the document in your browser with print styles and the print dialog. Save it as PDF from there. VS Code webviews cannot print, so Yomu hands the page to the browser.
- Outline view: the Yomu icon in the activity bar opens an Outline view with the headings of the active reader tab. Click a heading to jump to it; the heading you are reading is selected as you scroll. Set `yomu.outline.revealOnOpen` to open it automatically when you open a reader tab.
- Bundled mincho font: `BIZ UDPMincho` (Regular and Bold, SIL Open Font License). Set `yomu.font.family` to `Georgia, 'BIZ UDPMincho', serif` to read in mincho. The package is now about 17 MB.
- More themes: `solarized-light`, `solarized-dark`, `github-light`, `github-dark`, `nord`, `catppuccin-latte` and `catppuccin-mocha`. Mermaid diagrams use dark colors with the dark ones.
- Links between documents: a relative link to a `.md` file opens it in the reader, and `other.md#heading` scrolls to that heading. Other files open in the text editor. Use VS Code's Go Back / Go Forward (Alt+Left / Alt+Right) to move between them.
- Reading progress: the status bar shows how far you have read the active reader tab (e.g. 42%). Yomu remembers the position for each document (up to 50) and continues from there next time. The Reading History view in the Yomu side bar lists recent documents with their progress; click one to continue.
- Reader tab title bar buttons: focus mode on/off (the icon shows the current state), print, and open in the text editor. Opening in the text editor puts the cursor on the line you were reading.

### Fixed

- Text diagrams drawn with box-drawing characters (─ │ ┌ ▶ ▼) now line up in code blocks, including diagrams that contain Japanese. The default code font is a Japanese monospace font whose Latin and Japanese widths are exactly 1:2 (BIZ UDGothic on Windows, Osaka-Mono on macOS, Noto Sans Mono CJK JP on Linux). Box-drawing characters, arrows and geometric shapes are drawn from a Latin monospace font narrowed to exactly half width, because Japanese fonts draw them full width.

## [0.1.0]

First release (MVP).

### Added

- Reader tab: open `.md` files in a read-only custom editor via the title bar icon, the Command Palette (`Yomu: Open in Reader`), or "Reopen Editor With...". The default editor is left untouched.
- Rendering with markdown-it: CommonMark, GFM tables, strikethrough and task lists, heading anchors, local and remote images. Raw HTML is disabled.
- Syntax highlighting for all highlight.js languages, with a language label on each code block.
- Links: in-document anchors scroll in place, relative links open in the text editor, external links open in the browser.
- Live update when the document changes in the text editor. Scroll position survives tab switches.
- Settings under `yomu.*`: theme, maximum width, alignment, padding, font family, code font, font size, line height and a custom CSS file. Changes apply to open reader tabs immediately.
- Themes: `paper` (default), `sepia`, `dark` and `vscode`. High-contrast VS Code themes always use the VS Code colors.
- Bundled Japanese fonts under the SIL Open Font License: BIZ UDPGothic (Regular, Bold) and Noto Sans JP (variable).
- Japanese typography: separate Latin and Japanese fonts, comfortable line height, and `text-spacing-trim` for punctuation.
- English and Japanese UI strings.
