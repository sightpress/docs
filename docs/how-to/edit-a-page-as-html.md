# Edit a page as HTML

This guide shows you how to write a whole page as one HTML document, or paste one, and how it is saved back as blocks.
Every step works with a keyboard alone and with a screen reader, also without JavaScript.

!!! note "Which version this guide describes"

    The page editors come with version 0.7. Earlier versions only have the block view.

You need an account that can edit the page, and the HTML editor must be on for the site (see
[Turn page editors on or off](turn-page-editors-on-or-off.md)).

## Open the page as HTML

In the page editor's **Content** section, in the **Edit as** group, choose **HTML**. The page is now in one text box,
**The page as HTML**; the title, address and search fields stay above it. <kbd>Tab</kbd> leaves the text box.

## How a page looks as HTML

Every block is an `<sp-block>` element with its number (`ref`) and its kind (`type`):

```html
<sp-block ref="b1" type="heading">
<h2>Opening hours</h2>
</sp-block>

<sp-block ref="b2" type="rich_text">
<p>We are open <strong>every day</strong>.</p>
</sp-block>

<sp-block ref="b3" type="image" spacing="large">
<sp-field name="media">12</sp-field>
<sp-field name="alt">The front door, with a ramp to the left</sp-field>
</sp-block>
```

- A **text** block is its HTML: `<p>`, `<h2>` to `<h6>`, lists, links, `<strong>`, `<em>`, `lang` and the rest of what
  the block view allows.
- A **heading** block is one `<h2>` to `<h6>`.
- **Other blocks** have one `<sp-field>` for each field. Blocks inside a **columns** block are in
  `<sp-place name="columns.1">`, `<sp-place name="columns.2">` and so on.
- Other attributes of `<sp-block>`, such as `spacing="large"`, are the block's looks.

Moving, adding, copying and removing blocks work as in the Markdown editor: move a block's element to move it, leave
`ref` out for a new block or a copy, and delete it to remove it (you are asked first, with the list).

## Write or paste a table

A table block is a real table:

```html
<sp-block ref="b7" type="table">
<table>
<caption>Opening hours</caption>
<thead><tr><th>Day</th><th align="end">Opens</th></tr></thead>
<tbody>
<tr><th>Monday</th><td>09:00</td></tr>
</tbody>
</table>
</sp-block>
```

- The heading row is the `<thead>` row, or a first row made only of `<th>`. If a pasted table has neither, its
  headings are left empty and the publish checks ask for them: a row of data is never turned into headings.
- When every row starts with `<th>`, those cells are the rows' headings.
- `align="end"` (or a pasted `style="text-align: right"`) lines a column up at the end.
- Merged cells (`colspan`, `rowspan`), a table inside a cell and a second heading row are mistakes that name the cell.
- Rows in `<tfoot>` become the table's last rows.

A table pasted outside any `<sp-block>` becomes a new table block.

## What is taken out

Some HTML can't be kept in a page: scripts, `onclick` and other event handlers, links to `javascript:` addresses,
pictures in text (use an Image block) and elements the block view doesn't allow. **Before saving, the screen lists
everything that will be taken out** and asks you to confirm. Nothing is dropped without telling you.

## A document without blocks, mistakes and preview

- HTML with no `<sp-block>` at all **replaces every block of the page** after you confirm, as in
  [the Markdown editor](edit-a-page-as-markdown.md#a-document-without-markers).
- A mistake saves nothing: the problems are listed at the top with their line numbers, and your text stays as you typed
  it. `&lt;sp-block&gt;` is text; an `<sp-block>` tag is always a block.
- **Update the preview** shows the blocks as they will look, without saving. The preview is only to look at: a
  contact form or a button in it can't be used.

## Every marker and rule

The [page editors reference](../reference/page-editors.md#html) lists the whole notation, with the other two
editors side by side, and the limits of a document.
