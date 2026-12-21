# MowlView

**English** | [Deutsch](README.de.md)

A Markdown viewer (Lister plugin) for [Total Commander](https://www.ghisler.com), 32 and 64 bit.
Press F3 on a Markdown file and see it the way it is meant to look – with headings, tables, code, images and links – or, with one click, as source code with syntax highlighting.
Native and fast: no browser engine, no runtime, nothing to install besides the plugin.

![MowlView showing a Markdown document](docs/screenshot.png)

## Supported files

- **Markdown:** `.md`, `.markdown`, `.mdown`, `.mkd`, `.mkdn`, `.mdwn`, `.mdtxt`, `.mdtext`, `.mdx`, `.livemd`
- **R Markdown and Quarto:** `.rmd`, `.qmd` – YAML front matter as a collapsible box
- **Jupyter notebooks:** `.ipynb` – Markdown cells, code cells with execution count, text and image outputs
- **Gemini Gemtext:** `.gmi`, `.gemini`

## Features

- CommonMark with the GitHub extensions: tables, task lists, strikethrough, autolinks, footnotes and alerts (NOTE, TIP, IMPORTANT, WARNING, CAUTION)
- Highlighted text: `==marked==` or `<mark>marked</mark>`
- Inline HTML and HTML blocks: `kbd`, `sub`, `sup`, centred images and collapsible `details` sections, and styled boxes (`<div style="background-color: ...; padding: ...; border-radius: ...">`)
- Syntax highlighting in code blocks (C/C++, C#, Java, JavaScript/TypeScript, Python, Rust, Go, JSON, diff and many more)
- Math formulas: `$…$` inline, `$$…$$` or `math` code blocks as centred formulas, drawn natively – fractions, roots, sums and integrals with limits, Greek letters and symbols, matrices, `cases`, aligned equations; a formula that uses something unsupported is shown as its source
- Emoji in color, typed directly or as GitHub shortcodes such as `:smile:`
- Diagrams: Mermaid in `mermaid` code blocks is drawn as pictures – flowcharts (all directions, node shapes, line styles, labels, subgraphs, `style` and `classDef`), sequence, class, state, entity relationship, Gantt, timeline, Git graph, mind map, pie, quadrant, XY (bar and line), user journey, radar, packet, kanban, Sankey, block, requirement, C4 and architecture diagrams; a file that contains only a diagram (no code fence) is drawn as the diagram
- Pictures from local files: PNG, JPEG, GIF, BMP, TIFF, ICO (WebP/HEIC with the Windows codecs), scaled in high quality
- Pictures from the internet (`https`; `http` links are loaded over `https`): off by default, switch *Pictures from the internet* on in the preview – until then a placeholder with the alt text is shown; SVG pictures such as badges are drawn too; the setting is saved
- Reading column: the preview shows the text in a column of comfortable line length (about 38 em, like in eReader; `NarrowWidth` in `MowlView.ini` sets the width in em) or in the full window width – button next to the views, Ctrl+R or context menu → *Narrow text column*; the slider and the − / + buttons next to it change the width with the mouse, and can move to the status bar (context menu → *Width controls in the status bar*)
- Right-to-left text (Arabic, Hebrew, Persian) is detected per paragraph and gets its own font
- Clickable links: jumps within the document, to other Markdown files (opened in the viewer; Alt+Left, Backspace or the mouse back button returns) and web addresses; *Go to heading* in the context menu; link and picture titles (`[text](url "Title")`, `![alt](src "Title")`) appear as a tooltip; headings accept an explicit id (`## Title {#my-id}` or `## Title (#my-id)`)
- Text cursor: switch it on with Ctrl+K or a click into the text, move with the arrow keys, Home/End and Ctrl+arrows, select with Shift. Switched on with Ctrl+K or the menu it stays on (`TextCursor=1`)
- Selectable fonts for text, right-to-left text and code (code: monospaced fonts; `AllFonts=1` offers every font)
- Code view: right-to-left lines are laid out and selected correctly; optional toolbar buttons for left / right alignment (context menu → *Alignment buttons (code)*)
- Light and dark design: automatic like Windows, like Total Commander, or fixed – in the Windows 11 look
- Color schemes: 24 included (Catppuccin, Gruvbox, Solarized, Tokyo Night, One, GitHub and more) in the `Themes` folder, VS Code color theme format; context menu → Color scheme… opens a list that shows every scheme at once (OK keeps it, Cancel restores the previous one), one for light and one for dark, your own files are picked up too
- Buttons at the top, in the status bar or hidden (*Buttons* in the context menu)
- **Search field** (optional, off by default): `Search=1` in `MowlView.ini` shows a search field with arrows in the toolbar, `Search=2` only a search button that opens it, `Search=3` a small overlay in the top right corner of the text (Esc closes it first, a second Esc closes the Lister). Enter = next match, Shift+Enter = previous; all matches are highlighted. The `.*` button searches with a regular expression (remembered as `SearchRegex=`). Ctrl+Shift+F jumps to the field (`SearchKey=` changes it, e.g. `F` for Ctrl+F). Next to the field the number of the current match and of all matches is shown ("3 / 12", red "Not found"); the search text of Total Commander's own search (F7) is taken over into the field.
- **Edit the file:** F4 or Ctrl+E (`EditKey=` changes the letter, empty = only F4) or context menu → *Open in editor* opens the file in an editor you choose with `Editor=` in `MowlView.ini` (program and parameters; empty = Total Commander's editor, else Notepad). `EditorArgs=` replaces the parameters so the editor can open the file where you are reading: `%1` or `%FILE%` is the file, `%LINE%` and `%COL%` the position of the text cursor (else of the selection, else of the top of the view), counted from 1 – for example `EditorArgs="%FILE%:%LINE%:%COL%"` for editors that accept `file:line:column`, such as [Mowl](https://github.com/naderi/mowl) (WYSIWYG Markdown editor, version 2.5.0 or newer) and Syntax.
- Status bar with format, encoding and word or line count
- Printing (File > Print): the rendered document (or the source, in source view) on white paper at print size, broken between lines, with page numbers; paper A4 by default (the paper you choose is remembered, `PaperSize` in `MowlView.ini`: 9 = A4, 1 = Letter); margins from Total Commander's print settings, or `PrintMargins` in `MowlView.ini` (mm, one value or left,top,right,bottom) to override them; `PrintPageNumbers=0` switches the numbers off
- Text encodings: UTF-8, UTF-16 (with or without BOM), Windows-1252
- User interface in eleven languages (see [Languages](#languages))

## Download and installation

1. Download **`MowlView.zip`** from the [latest release](https://github.com/naderi/tc-mowlview/releases/latest).
2. Open the ZIP in Total Commander (Enter on the file) and confirm the question whether to install the plugin.

Settings are stored in `MowlView.ini` next to the plugin.

## Keys

| Key | Action |
|---|---|
| Ctrl+1 / Ctrl+2 | *Preview* / *Code* |
| Ctrl+W | *Word wrap* (in *Code*) |
| Ctrl+plus / Ctrl+minus / Ctrl+0 | Zoom in / out / reset (also Ctrl+mouse wheel) |
| Ctrl+A, Ctrl+C | Select all, copy |
| F7 | Find (Total Commander's search) |
| Ctrl+Shift+F | Jump to the search field (if enabled) |
| F4 / Ctrl+E | Open the file in the editor |
| F1 | About |

More options – *Theme*, *Buttons*, *Font*, *Go to heading* – are in the context menu (right click).

## Languages

MowlView speaks English, German, Spanish, French, Russian, Ukrainian, Chinese (Simplified and Traditional), Hindi, Portuguese and Persian. It follows the Windows display language; to pick another one, use the right-click menu (*Interface language*) or set `Language=<name or code>` in `MowlView.ini` (for example `Persian` or `fa`; `auto` follows Windows, `tc` follows Total Commander's own language – also the entry *Like Total Commander*).

The texts are plain `.lng` files in the `Languages` folder. To add a language, copy `Languages\Template.lng`, translate the right-hand sides and save it under a new name – it appears in the language list.

Corrections and new translations from native speakers are very welcome – please send them as an [issue](https://github.com/naderi/tc-mowlview/issues) on this repository.

## License

Freeware – free to use, but **not for sale**. See [LICENSE](LICENSE).

## Support

If MowlView saves you time, you can support its development on Ko‑fi. ☕

<a href='https://ko-fi.com/N7N123QIX0' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi2.png?v=6' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

---

© 2026 [Ali Naderi](https://github.com/naderi) · [digitalent.dev](https://digitalent.dev/en/)
