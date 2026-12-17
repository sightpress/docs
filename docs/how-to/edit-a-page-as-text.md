# Edit a page as text only

**For:** contributors, editors and admins. **You need:** permission to edit the page (**Edit own pages** for your own
drafts, or **Edit any page** for other pages), and the text-only editor turned on for the website: see
[Turn page editors on or off](turn-page-editors-on-or-off.md).

This guide shows you how to write a page quickly as plain text, and **what the text-only editor loses**. Every step
works with a keyboard alone and with a screen reader, and without JavaScript.

!!! note "Which version this guide describes"

    The page editors come with version 0.7. Earlier versions only have the block view.

!!! warning "Text only has no formatting"

    The text-only editor doesn't keep formatting such as bold, colours or the language of a phrase. Any text block or
    table you change in it **loses its formatting**, even in the parts you didn't touch. Blocks you don't
    change keep theirs. To keep formatting, use the block view, [HTML](edit-a-page-as-html.md) or
    [Markdown](edit-a-page-as-markdown.md).

## Open the page as text

In the page editor's **Content** section, in the **Edit as** group, choose **Text only (no formatting)**. You should
see the page in one text box. Above it, a notice says what the editor doesn't keep. Screen readers read the notice
with the text box.

## How a page looks as text

The words of the markers and labels are in your admin language:

```text
[Block 1: Heading]
Level: 2
Opening hours
[End of block 1]

[Block 2: Text]
We are open every day, except on public holidays </holidays>.
[End of block 2]

[Block 3: Image]
Look, Space above and below: Large
Image: 12
Alternative text: The front door, with a ramp to the left
[End of block 3]
```

- A **text** block is plain paragraphs, separated by an empty line, lists with `- ` or `1. `, and links written as
  their words followed by the address in angle brackets.
- A **heading** block has a `Level:` line, then its words.
- **Other blocks** have one `Label: value` line for each field, with the labels of the block view.
- In a **columns** block, a line such as `[Column 2]` comes before the blocks of that column.
- **Look** lines right after the start marker set how the block looks.

To add a block, write `[New block: Text]` and end it with `[End of new block]`. Text you type outside any marker
becomes text blocks. Moving, copying and removing blocks work as in the other editors.

## Write a table

```text
[Block 7: Table]
Caption: Opening hours
First column is headings: Yes
Alignment: start | end
Columns: Day | Opens
Row: Monday | 09:00
Row: Sunday | Closed
[End of block 7]
```

Cells are split by `|`. `\|` is a bar inside a cell and `\n` is a line break. Every row needs one cell for each
column. A new table starts with `[New block: Table]`. Lines with bars outside a marker are just text.

## Before saving: what is lost

If saving would lose formatting, **the screen asks first**. It lists each block with what it loses, for example
"block 2 (Text) loses: bold and italics". Losing **the language of a phrase** is listed on its own, because screen
readers may then read those words in the wrong voice. The same question lists blocks that would be removed. To
cancel, go back to the text box. Nothing is saved until you confirm.

A page saved by mistake can be restored from its **Older versions**.

## Every marker and rule

The [page editors reference](../reference/page-editors.md#text-only) lists the whole notation, with the other two
editors side by side, and the limits of a document.
