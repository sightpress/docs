# Edit a page as Markdown

**For:** contributors, editors and admins. **You need:** permission to edit the page (**Edit own pages** for your own
drafts, or **Edit any page** for other pages), and the Markdown editor turned on for the website. It is on unless an
admin turned it off: see [Turn page editors on or off](turn-page-editors-on-or-off.md).

This guide shows you how to write a whole page as one Markdown document, instead of block by block. Markdown is a
simple way to format text with ordinary characters, such as `**bold**`. It also shows you how SightPress saves the
document back as blocks. Every step works with a keyboard alone and with a screen reader, and without JavaScript.

!!! note "Which version this guide describes"

    The page editors come with version 0.7. Earlier versions only have the block view.

## Open the page as Markdown

1. Open the page in the editor and go to the **Content** section.
2. In the **Edit as** group, choose **Markdown**. If you have changes you haven't saved, you are asked first. Choose
   **Save, then edit as Markdown**, or leave your changes out.
3. You should see the whole page in one text box, **The page as Markdown**. The title, address and search fields stay
   above it, as in the block view. Next time you open a page, it opens in the editor you used last.

The text box is a plain text area: <kbd>Tab</kbd> leaves it, as anywhere else.

## How a page looks as Markdown

Every block of the page sits between a start marker and an end marker. The start marker says what kind of block it is,
and gives its number:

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
  `## headings` and `> quotes`. Some things have no Markdown, such as the language of a phrase or a colour. They stay
  as HTML, for example `<span lang="fr">bonjour</span>`.
- A **heading** block is one line: `##` for a main heading, `###` for one under it, and so on up to `######`.
- **Other blocks** have one line for each field, `name: value`, such as `alt: The front door`. A line break in a value
  is written `\n`.
- A **columns** block has a longer marker (`::::`) and a line such as `@ columns.2` before the blocks of each column.
- The words after the number, such as `spacing=large`, set how the block looks.

## Change the page

- **Change text** anywhere and save. Blocks you didn't change stay exactly as they were.
- **Move a block** by moving its lines, from its start marker to its end marker. It keeps its number and everything in
  it. After you save, the message says how many blocks moved.
- **Add a block** by writing a new one without a number, for example `::: block image`. You can also type text
  between two blocks. A plain `## heading` becomes a heading block, a table becomes a table block, and other text
  becomes a text block.
- **Copy a block** by copying its lines and taking the number out of the copy. The same number twice is a mistake.
- **Remove a block** by deleting its lines. Before it saves, SightPress asks you to confirm and lists every block that
  goes.

## Write a table

A table block has its caption, a line that says whether its first column is headings, and a table drawn with bars:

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
- Every row needs one cell for each column. An empty cell is `| |`. A row with too many or too few cells is a
  mistake: you see its line number, and nothing is saved until you fix it.
- `\|` is a bar inside a cell, and `<br>` is a line break.

## A document without markers

You can also type or paste a page as ordinary Markdown, with no markers at all. Saving it then **replaces every block
of the page** in this language with new blocks made from it. SightPress asks you first, and lists every block that
goes. The page as it was stays in its **Older versions**, so you can restore it.

## When something is wrong

Nothing is saved. The text comes back as you typed it. The problems are listed at the top, each with its line number
and the block it is in, for example "Line 12, block 4 (Image): This block has no field called “colour”.". Choose a
problem to go to the text box, fix it, and save again.

A line that starts with `:::` but can't be read is always a mistake, never ordinary text. So a typing mistake can't
replace your page. To write three colons as text, start the line with `\:::`.

## Preview

Choose **Update the preview** to see the blocks as they will look, without saving. The preview is only for looking: you
can't use a contact form or a button in it.

## Every marker and rule

The [page editors reference](../reference/page-editors.md#markdown) lists the whole notation, with the other two
editors side by side, and the limits of a document.
