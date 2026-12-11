# Edit a page as Markdown

This guide shows you how to write a whole page as one Markdown document instead of block by block, and how it is
saved back as blocks. Every step works with a keyboard alone and with a screen reader, also without JavaScript.

!!! note "Which version this guide describes"

    The page editors come with version 0.7. Earlier versions only have the block view.

You need an account that can edit the page, and the Markdown editor must be on for the site (it is, unless an admin
turned it off: see [Turn page editors on or off](turn-page-editors-on-or-off.md)).

## Open the page as Markdown

1. Open the page in the editor and go to the **Content** section.
2. In the **Edit as** group, choose **Markdown**. If you changed something and haven't saved it, you are asked first:
   **Save, then edit as Markdown**, or leave your changes out.
3. The page is now in one text box, **The page as Markdown**. The title, address and search fields stay above it, as
   in the block view. Next time you open a page, it opens in the editor you used last.

The text box is a plain text area: <kbd>Tab</kbd> leaves it, as anywhere else.

## How a page looks as Markdown

Every block of the page is between a start marker and an end marker. The start marker says what kind of block it is
and its number:

```markdown
::: block heading b1
## Opening hours
:::

::: block rich_text b2
We are open **every day**, except on [public holidays](/holidays).
:::

::: block image b3 spacing=large
media: 12
alt: The front door, with a ramp to the left
:::
```

- A **text** block is Markdown: paragraphs, `**bold**`, `*italics*`, `[links](/address)`, lists with `- ` or `1. `,
  `## headings` and `> quotes`. What Markdown can't say, such as the language of a phrase or a colour, stays as HTML,
  for example `<span lang="fr">bonjour</span>`.
- A **heading** block is one line: `##` for a main heading, `###` for one under it, and so on up to `######`.
- **Other blocks** have one line for each field, `name: value`, such as `alt: The front door`. A line break in a value
  is written `\n`.
- A **columns** block has a longer marker (`::::`) and a line such as `@ columns.2` before the blocks of each column.
- The words after the number, such as `spacing=large`, are the block's looks.

## Change the page

- **Change text** anywhere and save. Blocks you didn't change stay exactly as they were.
- **Move a block** by moving its lines, from its start marker to its end marker. It keeps its number and everything in
  it. After saving, the message says how many blocks moved.
- **Add a block** by writing a new one without a number, for example `::: block image`. You can also just type text
  between two blocks: a plain `## heading` becomes a heading block, a table becomes a table block, and other text
  becomes a text block.
- **Copy a block** by copying its lines and taking the number out of the copy. The same number twice is a mistake.
- **Remove a block** by deleting its lines. Before saving, you are asked, and every block that goes is listed.

## Write a table

A table block has its caption, whether its first column is headings, and a table with bars:

```markdown
::: block table b7
caption: Opening hours
row_headings: yes

| Day | Opens | Closes |
| --- | ---: | ---: |
| Monday | 09:00 | 17:00 |
| Sunday | Closed | |
:::
```

- The second line says how each column lines up: `---` at the start, `:---:` in the centre, `---:` at the end.
- Every row needs one cell for each column; an empty cell is `| |`. A row with too many or too few cells is a mistake
  with its line number, and nothing is saved until it is fixed.
- `\|` is a bar inside a cell, and `<br>` a line break.

## A document without markers

You can also type or paste a page as ordinary Markdown, with no markers at all. Saving it then **replaces every block
of the page** in this language with new blocks made from it. You are asked first, and every block that goes is
listed. The page as it was stays in its **Older versions**, so you can restore it.

## When something is wrong

Nothing is saved. The text comes back as you typed it, and the problems are listed at the top, each with its line
number and the block it is in, for example "Line 12, block 4 (Image): This block has no field called “colour”.".
Choose a problem to go to the text box, fix it, and save again.

A line that starts with `:::` but can't be read is a mistake, never ordinary text, so a typing mistake can't replace
your page. To write three colons as text, start the line with `\:::`.

## Preview

Choose **Update the preview** to see the blocks as they will look, without saving. The preview is only to look at: a
contact form or a button in it can't be used.

## Every marker and rule

The [page editors reference](../reference/page-editors.md#markdown) lists the whole notation, with the other two
editors side by side, and the limits of a document.
