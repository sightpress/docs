# Insert site details in your text

This guide shows you how to put details such as your phone number or address in a page so that they stay right when
they change. You change the detail once, in the site settings, and every page that shows it follows.

!!! note "Which version this guide describes"

    Details in text come with version 0.6.

You need an account that can edit the page.

## Check the details first

1. Choose **Site settings** in the admin menu.
2. Under **Who runs the site**, check the name, email address, phone number and address, and fill in what is
   missing. Choose **Save settings**.

## Put a detail in a page

1. Open the page in the editor and go to a text field, such as the text of a Text block.
2. Put the cursor where the detail should go.
3. Choose **Insert detail**, the button after the field, and pick the detail, for example the phone number. You
   should hear or see "Inserted:" and the detail. The text now has `{{ site.phone }}` where the cursor was.
4. Under the field, you can read what the detail says now.
5. Choose **Save page**.

Without JavaScript, open **Details you can put in the text** in the editor: it lists every detail. Type the one you
want between double braces, for example `Call us on {{ site.phone }}.`

## Useful extras

- **Something to show when a detail is empty:** write it in quotation marks after a bar, for example
  `{{ site.phone | "the number on our contact page" }}`.
- **Links:** `mailto:{{ site.email }}` and `tel:{{ site.phone }}` work as link addresses.
- **The year:** `{{ year }}` always shows the current year, for example in a copyright line.
- **The reader's name:** `{{ user.first_name }}` greets a member by name, on pages for members only. On other pages,
  the text in quotation marks is shown instead. Names are never shared with search engines.

A detail that doesn't exist, such as `{{ site.fax }}`, is refused when you save, and publishing warns you about a
detail that would show nothing. See [Details in text](../reference/blocks.md#details-in-text) for the full list.
