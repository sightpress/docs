# Page editors reference

**For:** editors, contributors and admins who write pages as one document. **You need:** the **Edit own pages** or
**Edit any page** permission, and the editor turned on in the site settings (it is on unless an admin turned it off).

Besides the block view, a page can be written as one document in three optional editors: **Markdown**, **HTML** and
**text only**. This page lists the notation of each, side by side, and the rules they share. For a step-by-step guide,
see [Edit a page as Markdown](../how-to/edit-a-page-as-markdown.md),
[Edit a page as HTML](../how-to/edit-a-page-as-html.md) and [Edit a page as text only](../how-to/edit-a-page-as-text.md).

!!! note "Which version this page describes"

    The page editors come with version 0.7. Earlier versions only have the block view.

## How a document becomes blocks

Pages are always stored as blocks. An editor opens every block of the page in one language as one document, and
saving reads the document back into blocks. The same rules hold in each editor:

- **Every block has a number**, its *ref*: `b1`, `b2` and so on, in reading order, blocks inside columns too. The
  numbers only mean something for the page as it was when you opened it.
- **A block you didn't change is kept exactly**, with all its formatting, also when you moved it.
- **A changed block with a number** is the same block with the new content and looks.
- **A block without a number is new.** Text outside any block becomes new blocks: in Markdown and HTML a plain heading
  becomes a Heading block, a table a Table block, and the text between them Text blocks. In the text-only editor,
  text outside any marker becomes Text blocks.
- **A number missing from the document is a removed block.** Saving asks first and lists each block that goes.
- **A document without any block notation** replaces every block of the page in that language, after the same
  question. The page's older versions keep the old one.
- **Mistakes save nothing**: a number used twice or not on the page, a changed block type, a type that isn't
  installed, a field or a look the block doesn't have, an unclosed or unreadable marker. The text comes back as you
  typed it, with each problem's line and block at the top.
- **A save against a page whose blocks changed** since you opened it is refused, with your text kept to copy.
- The result goes through the same checks, cleaning and accessibility rules as the block view.
- **Update the preview** shows the blocks as they will look, without saving. The preview is only to look at: forms
  and buttons in it can't be used.

### Locked blocks

A block that can't be written as text is *locked*: only its marker is shown, without fields. Locked blocks are those
of a feature (module) that is off or not installed, blocks whose content doesn't fit their own description, and
blocks with lists inside lists. A locked block can be moved or removed; its content always comes from the saved page.
Writing fields in a locked block is a mistake.

### Limits

| Limit | Value |
| --- | --- |
| Length of a document | 1,000,000 characters |
| Blocks in a document | 1,000 |
| Blocks inside blocks | 4 deep |
| Items of one list in a block (for example the pictures of a gallery) | 999 |

## The notation of each editor

| | Markdown | HTML | Text only |
| --- | --- | --- | --- |
| A block | `::: block image b4` … `:::` | `<sp-block ref="b4" type="image">` … `</sp-block>` | `[Block 4: Image]` … `[End of block 4]` |
| A new block | `::: block image` … `:::` | `<sp-block type="image">` … `</sp-block>` | `[New block: Image]` … `[End of new block]` |
| The block's kind | its type, such as `image` or `rich_text` | `type="…"`, such as `type="image"` | its name in the block view, such as `Image` or `Text` |
| A field | `alt: …` | `<sp-field name="alt">…</sp-field>` | `Alternative text: …` (the label in the block view) |
| A field of a list item | `images.2.alt: …` | `<sp-field name="images.2.alt">…</sp-field>` | the item's label and number, then the field's |
| Yes or no | `yes`, `no` | `yes`, `no` | `Yes`, `No` |
| Looks | `key=value` after the number: `::: block image b4 spacing=large` | attributes: `<sp-block … spacing="large">` | `Look, Space above and below: Large` lines right after the start marker |
| Blocks inside columns | a longer fence outside (`::::`), and `@ columns.2` before the blocks of the second column | `<sp-place name="columns.2">` … `</sp-place>` around them | a `[Column 2]` line before them |
| A Heading block | one line, `##` to `######` | one `<h2>` to `<h6>` | a `Level:` line, then its words |
| A Text block | Markdown | its HTML | plain paragraphs, separated by an empty line |
| A Table block | `caption:` and `row_headings:` lines, then a pipe table | a `<table>` with `<caption>` | `Caption:`, `First column is headings:`, `Alignment:`, `Columns:` and `Row:` lines |

In the text-only editor, the words of the markers and labels are in your admin language; the British English words are
always understood too. The other two editors use the same names in every language.

## Markdown

- **Markers.** A start marker is three or more colons, `block`, the type, the number and the looks:
  `::: block image b4 spacing=large`. An end marker is the same number of colons alone on a line. A block that holds
  blocks (columns) needs more colons than the blocks inside it.
- **Text blocks** are Markdown: paragraphs, `**bold**`, `*italics*`, `[links](/address)`, lists with `- ` or `1. `,
  headings from `##` and `> quotes`. What Markdown can't say stays as HTML: the language of a phrase
  (`<span lang="fr">bonjour</span>`), abbreviations and colours.
- **Taken out, and listed before saving**: pictures in text (use an Image block), horizontal lines (use a Divider
  block) and the titles of links. A level-1 heading (`#`) is a mistake: the page title is the only one.
- **Tables**: a heading row, a separator row and one line per row, with bars between the cells. The separator says how
  each column lines up: `---` at the start, `:---:` in the centre, `---:` at the end. A row with too many or too few
  cells, a line without bars right after a table, or a separator that doesn't match the headings is a mistake with
  its line.

| To write | Write |
| --- | --- |
| Three colons at the start of a line, as text | `\:::` |
| `@ ` at the start of a line inside columns, as text | `\@ ` |
| A line break in a field | `\n` |
| A backslash in a field | `\\` |
| A bar inside a table cell | `\|` |
| A line break inside a table cell | `<br>` |

## HTML

- **Markers** are three elements: `<sp-block>` (attributes `ref`, `type` and the looks), `<sp-field name="…">` and
  `<sp-place name="…">`. They are read before any HTML, and never stored.
- **Text blocks** are their HTML, with what the block view allows: `<p>`, `<h2>` to `<h6>`, lists, links, `<strong>`,
  `<em>`, `lang` and the rest.
- **Tables** are real tables with a `<caption>`. The heading row is the `<thead>` row, or a first row made only of
  `<th>`; a row of data is never turned into headings. When every row starts with `<th>`, those cells are the rows'
  headings. `align="end"` (or a pasted `style="text-align: right"`) lines a column up at the end. Rows in `<tfoot>`
  become the last rows. Merged cells, a table inside a cell and a second heading row are mistakes that name the cell.
- **Taken out, and listed before saving**: scripts, event handlers such as `onclick`, `javascript:` links, pictures in
  text and elements the block view doesn't allow.
- **Escaping** is HTML's own: `&lt;sp-block&gt;` is text, and `<`, `>` and `&` in a field are written `&lt;`, `&gt;`
  and `&amp;`.

## Text only

The text-only editor has **no formats**: a Text block or Table you change in it loses its bold, italics, colours and
the language of its phrases. Blocks you don't change, or only move, keep everything. Before saving, the screen
lists each block and what it loses, with *the language of a phrase* named on its own.

- **Markers**: `[Block 4: Image]` and `[End of block 4]`, `[New block: Table]` and `[End of new block]`. Inside columns,
  a block's marker also says where it was, such as `[Block 5, Column 2, block 1: Text]`; where you write it decides
  where it goes.
- **Text blocks**: paragraphs separated by an empty line, lists with `- ` or `1. `, and links as their words followed by
  the address in angle brackets, `public holidays </holidays>`. Read back, a link's words are those since the last
  `.`, `,`, `;`, `:`, `!`, `?` or bracket.
- **Tables**: cells split by `|`, one cell for each column on every `Row:` line. `Alignment:` has `start`, `center` or
  `end` for each column.

| To write | Write |
| --- | --- |
| A line in square brackets, as text | start it with `\[` |
| A line break in a field or a cell | `\n` |
| A bar inside a cell | `\|` |
| A backslash | `\\` |

## Turning editors on and off

Each editor has its own site setting, on by default: *Let people edit pages as Markdown*, *Let people edit pages as
HTML* and *Let people edit pages as text only*, in the **Page editors** section of the site settings. Turning one off
changes no page; someone who had it open is sent to the block view. See
[Turn page editors on or off](../how-to/turn-page-editors-on-or-off.md).

## For developers

The editors are in core's `SightPress\Core\Page\Admin\Document` namespace; the decision is
[ADR-0095](https://github.com/sightpress/core/blob/main/docs/adr/0095-page-editors-block-documents.md). Blocks of a
module are written with the generic field notation; only core's Table block has a table notation.
