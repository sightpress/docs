# Turn page editors on or off

This guide is for site admins. It shows you how to choose which page editors people can use besides the block view.

!!! note "Which version this guide describes"

    The page editors come with version 0.7.

You need the **Manage site settings** permission (site admins have it).

## What the editors are

Besides the block view, people who may edit a page can write it as one document in three editors:
[HTML](edit-a-page-as-html.md), [Markdown](edit-a-page-as-markdown.md) and
[Text only](edit-a-page-as-text.md), a convenience editor without text formats. All three are on when a site is
created. They give nobody new permissions: whoever may edit a page may use the editors that are on.

## Turn one on or off

1. In the admin panel, open **Site settings**.
2. In the **Page editors** section, tick or untick:
    - **Let people edit pages as HTML**
    - **Let people edit pages as Markdown**
    - **Let people edit pages as text only**
3. Choose **Save settings**.

The change is recorded in the **Audit log**, like any setting.

## What happens

- **Pages don't change.** Pages are always kept as blocks, so turning an editor off changes no page and deletes nothing.
- An editor that is off is left out of the **Edit as** group. With all three off, the group isn't shown and everyone
  uses the block view.
- Someone who opens an editor that is off is taken to the block view, with a message.
- If you turn an editor off while someone is writing in it, their save is refused, but their text is shown back so
  they can copy it and finish in another editor.
- The block view can't be turned off.
