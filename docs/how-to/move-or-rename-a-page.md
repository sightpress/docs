# Move or rename a page without breaking links

**For:** editors and admins. **You need:** the **Edit any page** permission. It also opens the **Redirects** screen.

When a published page gets a new address, or moves somewhere else on the website, SightPress remembers its old
address. Anyone who follows an old link or bookmark is taken to the new address. Search engines are told that the
page has moved for good. This is called a **redirect**. You don't need to do anything for it to happen.

## Give a page a new address

1. Choose **Pages** in the admin menu, then the page.
2. In **Address**, type the new last part of the address, for example `opening-times` instead of `hours`. Use
   lower-case letters, digits and hyphens.
3. Choose **Save page**.
4. Check: open the old address, for example <http://localhost:8080/hours>. You should land on
   <http://localhost:8080/opening-times>.

Pages under it move with it: `/hours/holidays` becomes `/opening-times/holidays`, and its old address leads there
too.

## Move a page somewhere else on the website

In the page editor, the **Place in the site** section has these buttons:

- **Move up** and **Move down** change the order of pages at the same level, for example in a menu of pages.
- **Move under the page before it** puts the page one level down, under the page just above it.
- **Move out to the level above** puts the page one level up.
- **Move to**: choose **The top level of the site** or a page in the list, then choose **Move the page**. The list
  only shows pages at the top level. To move the page under a lower page, first type part of that page's title in
  **Find where to move it** and choose **Find pages**. **Move to** then lists up to 20 pages that match.

After each move, a message says where the page is now, and focus stays in the section. Pages under it move with it.
Every old address leads to the new one.

## See and change the redirects

1. Choose **Redirects** in the admin menu. You should see the table **Old addresses and where they lead**, with each
   **Old address**, its **Language** and where it **Leads to**. A page that was deleted for good shows "Gone: the
   page was deleted".
2. To stop an old address leading anywhere, choose **Remove the redirect from** followed by that address.
3. To add your own, for example for a page from an old website, go to **Add a redirect**. Fill in **Old address**
   (such as `/old-news`) and **New address** (such as `/news`), then choose **Add redirect**. The new address must
   be in the same language.

A few rules keep this tidy:

- If a page moves twice, its oldest address leads straight to the newest one, never through a chain.
- A redirect that would go round in a circle is refused.
- A new page that uses an old address wins: the redirect stops and visitors see the new page.

The **Pages not found** report on the *Analytics* screen lists addresses people asked for that don't exist, with a
link to add a redirect for each. See [See who visits your website](see-who-visits-your-website.md).
