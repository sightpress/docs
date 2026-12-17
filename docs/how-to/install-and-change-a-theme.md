# Install and change a theme

**For:** whoever runs the server, to install themes, and admins, to choose a website's theme. **You need:** access to
the server's command line to install or remove a theme, and the **Apply themes** permission to choose a theme or
change its colours.

A **theme** decides how your websites look: colours, fonts, spacing and the layout of the pages. Every SightPress
installation has the **default theme**, and you can install more. Each website then uses one of the installed
themes, and you can change it at any time. Your pages and their content stay the same: only the look changes.

!!! note "No theme is installed from the admin panel"

    For safety, themes are never uploaded through the website. They are installed on the server, the same way as
    SightPress itself.

## Install a theme

You need the name of the theme's package, for example `acme/theme-harbour`. Run these commands in your project folder.
With Docker, put `docker compose run --rm --no-deps php` in front of each one, as in
[Try the command line tool](try-the-command-line-tool.md):

1. Install the package: `composer require acme/theme-harbour`.
2. Let SightPress notice it: `bin/sightpress cache:clear`.
3. Check it: `bin/sightpress theme:validate acme-harbour`. You should see "The theme … passes". If it fails, the
   message says what is wrong. For example, two colours that are too hard to read together, with the colours and
   their contrast ratio. A theme that fails can't be used until its author fixes it.
4. See every theme: `bin/sightpress theme:list`. Each line shows the theme, its version, whether websites may use it,
   and which websites use it.

## Choose which themes websites may use

By default, every installed theme can be used by every website, and new websites start with the default theme. To
change that, edit `config/tenant.php`:

```php
'themes' => [
    // Only these themes can be chosen; null means every installed theme.
    'allowed' => ['default', 'acme-harbour'],
    // The theme of new websites. It must be one of the allowed themes.
    'default' => 'acme-harbour',
],
```

If the default theme isn't one of the allowed themes, SightPress won't start and says why.

## Change the theme of a website

In the admin panel (you need the **Apply themes** permission, which admins have):

1. In the admin menu, choose **Appearance**.
2. You should see one section for each installed theme. Each has the theme's name as a heading, what it is like, and
   its **Status** in words, for example "The site's theme" or "Available". If a picture of the theme was made, it is
   there with a description. Otherwise the description is written out.
3. To look first, choose **Preview …**. It opens in a new tab: a sample page with every kind of block in that theme.
4. Choose **Use …**. If some pages use a layout the theme doesn't have, a page lists them first. Those pages will be
   shown in the standard layout, and keep their own layout for later. Choose **Use …** again to go ahead, or
   **Keep the current theme**.
5. A message at the top says the theme is now the site's theme. Screen readers read the message out.

Whoever runs the server can do this from the command line instead: `bin/sightpress site:theme:apply demo acme-harbour`
(the website's short name, then the theme). SightPress checks the theme again before it applies it, and the
website's audit log records the change.

Open the website: it now has the new look. The other websites keep theirs.

## Change the colours of the theme

1. On the **Appearance** screen, choose **Change the colours of the site's theme**.
2. You should see two groups, **Light mode** and **Dark mode**, each with the background, text, links, buttons and
   highlights, text on buttons, borders and the focus outline. Each colour is written as `#` and six digits or
   letters, for example `#0a57c2`.
3. Change a colour and choose **Save the colours**.
4. If the colour is too hard to read against the colours next to it, SightPress refuses it. It says which colours
   clash and by how much, for example "on-primary on primary has a contrast of 2.14:1 in light mode; it needs at
   least 4.5:1". What you typed is kept, so you can adjust it.
5. To undo your changes, choose **Use the theme's own colours**.

The admin panel keeps its own colours whatever you choose.

## Choose a layout for each page

Themes offer layouts such as **Landing page**, **Page with a side column** and **Wide page**. See
[Choose a page layout](choose-a-page-layout.md).

## Pictures of each theme

The command `bin/sightpress theme:publish-assets` makes the pictures and previews on the **Appearance** screen, on the
server. It runs after every `composer install` and `composer update`. Pictures need Node.js and the Chromium browser
on the server. Without them, the screen describes each theme in words and still links to its preview.

## Remove a theme

1. Run `bin/sightpress theme:list` to see which websites use the theme.
2. Give those websites another theme first (see above).
3. Remove the package: `composer remove acme/theme-harbour`, then `bin/sightpress cache:clear`.

If a website still used the theme, nothing breaks: the website is shown in the default theme. Its admins see
"Your site is shown in the default theme" on the dashboard, with the reason. The server log notes it too.
Choosing a theme for the website again makes the message go away.

## The admin panel keeps its look

The admin panel always uses the look of the default theme, whatever theme a website has. Admins can always find
their way around, and the admin panel keeps its contrast.
