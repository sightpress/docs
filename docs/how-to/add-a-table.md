# Add a table

**For:** contributors, editors and admins. **You need:** permission to edit the page: **Edit own pages** for your own
drafts, or **Edit any page** for other pages. To start a page, see
[Write and publish a page](write-and-publish-a-page.md).

This guide shows you how to put a table of data on a page, such as opening hours or prices. It also shows you how to
change the table's rows and columns. Every step works with a keyboard alone and with a screen reader, and without
JavaScript.

!!! note "Which version this guide describes"

    Tables come with version 0.6. Earlier versions have no Table block.

## When to use a table

Use a table for **data**: things you compare along rows and columns, such as days and times, or tickets and prices.
Don't use a table to put text or pictures side by side: use the **Columns** block for that. A list of single things
is easier to read as a **List** block.

## Add the table

1. Open the page in the editor and go to the **Content** section.
2. In **Type of block to add**, choose **Table**, then choose **Add block**. You should hear or see "Added a Table
   block." A new table has 2 columns and 2 rows, all empty.
3. In **Table caption**, give the table a name, for example `Opening hours`. It is shown above the table, and screen
   readers read it first.
4. Under **Columns**, each column has a group, "Column 1 of 2" and so on. In **Heading of column 1**, type the
   column's heading, for example `Day`. Every column needs a heading.
5. In **Line up the text of column 2**, choose **At the end of the line** for numbers and times, so they line up.
6. Tick **The first cell of each row is the row's heading** when each row is about one thing, such as a day.
7. Fill in the cells in the **Cells** table. Each text box is named by its row and column, for example "Row 2,
   Opens". You can use bold, italics, links and line breaks in a cell, written as simple HTML such as
   `<strong>Closed</strong>`.
8. Choose **Save page**.

## Change rows and columns

- **Add a row** and **Add a column** add one at the end. Focus moves to the new row's first cell, or to the new
  column's group.
- Each row has **Move up**, **Move down** and **Remove** buttons in its last cell. Each column has **Move left**,
  **Move right** and **Remove** in its group. Moving a column moves its heading and its cell in every row together.
- After each button you hear or see what changed, for example "Moved column Opens right. It is now column 3 of 3."
- **Removing a row or column that has text asks first**, and quotes the text. The buttons name what they
  act on: choose **Remove row 2** to remove it, or **Keep row 2** to go back.
- A table has 1 to 12 columns and 1 to 100 rows.

!!! warning "The buttons don't save"

    The row and column buttons only change the form. Choose **Save page** to keep the changes.

## Before you publish

You can save an unfinished table in a draft. But the page can't be published until:

- the table has a caption
- every column has a heading
- every row has its heading, when row headings are on
- every link has text.

The publish checks link to each problem. See the [blocks reference](../reference/blocks.md#table) for every check.

## What visitors get

- A real table, with its caption and headings, that screen readers announce as they move from cell to cell.
- On a phone or when zoomed in, a wide table scrolls sideways inside its own area. Reach it with <kbd>Tab</kbd> and
  scroll with the arrow keys. The rest of the page never scrolls sideways.
- The text version of the page has the table in Markdown, and the site search finds the words in it.

## See what changed

In **Older versions**, a row added at the top shows as one added row, not as every row changed. A changed cell is
named by its row and column, such as "Row 3, Opens", and a row or column that moved says where it was.
