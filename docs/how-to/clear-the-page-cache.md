# Clear the page cache

**For:** admins, and whoever runs the server. **You need:** the **Manage performance** permission, which admins have.
Editors, contributors and members don't see the *Performance* screen. The command line part needs access to the
server's command line.

SightPress keeps each public page of your website ready after its first visit. The next visitors get it at once,
instead of waiting for it to be made again. This is called the **page cache**. This guide explains when pages update
by themselves, and how to clear the page cache in the rare case you need to.

!!! note "You normally never need this"

    A page updates by itself the moment anything it shows changes, before your change is even saved on the screen.
    You don't need to clear anything after you publish a page, change a menu, the site settings or the theme, or turn
    a feature on or off.

## When pages update by themselves

A kept page is made again at once when you, or anyone working on the website:

- publish a page, take it off the website, schedule it, move it, rename it, delete it or restore it;
- change a published page's text, title, address, summary or picture;
- change a menu, the site settings or the site details (such as your phone number or social media links);
- change the theme or its colours, add or remove a language, or turn a feature on or off;
- add or remove a redirect, or replace or delete a file in the media library.

Even if nothing changes, each page is made again at least once an hour. Whoever runs the server can change this.

Some pages are never kept, so they are always made fresh:

- pages of a members-only website or page;
- search results;
- drafts and previews;
- any page for someone who is signed in.

When you are signed in, you always see the newest version of every page.

## See whether the page cache is on

1. Sign in to the admin panel of the website, for example `http://localhost:8080/admin`.
2. In the admin menu, choose **Site settings**, then **Performance**.
3. Under the heading **Page cache**, you should see either **It is on.** or **It is off.**, followed by what that means
   for your website.

If it is off, every page is made again for each visit. Only whoever runs the server can turn it on.

## Clear the page cache

Clear it only after a change made outside the website. For example, a file was changed on the server and a page still
shows the old version.

1. Go to **Site settings**, then **Performance**, as above.
2. Under the heading **Clear the page cache**, choose the **Clear the page cache** button.
3. You are back on the *Performance* screen. A message at the top says "The page cache is cleared. Each page is made
   again the next time someone visits it." Screen readers read the message out.

Clearing the page cache deletes nothing from your website. Your website may be a little slower for a few minutes,
while each page is made again on its next visit. The **Audit log** records who cleared it and when.

## If a page still looks old

- **In your browser:** reload the page. Browsers always check with the website whether a page has changed, so a
  reload is enough.
- **Through a CDN** (a network that delivers your website from servers near each visitor): whoever runs the server
  may have set one up. It may show a page that is up to an hour old, depending on the setting. The *Performance*
  screen says how long. Wait that long, then reload.

## For whoever runs SightPress

The same can be done from the command line, for one website:

```sh
docker compose exec php bin/sightpress site:cache:clear demo
```

You should see `Cleared the page cache of …` with the website's name. See the
[performance guide](../reference/performance.md) for the cache settings.
