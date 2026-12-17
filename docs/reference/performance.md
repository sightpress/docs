# Performance guide

**For:** whoever runs the server, and theme authors. **You need:** access to the server's command line and its
configuration files. For the second part, a theme of your own (see [Create a theme](../tutorials/create-a-theme.md)).

SightPress is fast without any setup: a single server with SQLite and files is a supported, fast way to run it. This
guide explains what SightPress keeps ready and when it updates it, the few settings there are, and what to change when
you run several servers or a CDN. The second part is for theme authors.

For people who write pages, see [Keep your website fast](../how-to/keep-your-site-fast.md) and
[Clear the page cache](../how-to/clear-the-page-cache.md).

## For operators

### What is kept ready

SightPress has two caches, both per website:

- **The page cache** keeps public pages after their first visit, so the next visitors get them without SightPress making
  them again. A page from the cache is the same, byte for byte, as a freshly made one (apart from the security nonce of
  its scripts), and visitor statistics count it the same way.
- **The read cache** keeps what nearly every request reads and rarely changes: the site settings and site details,
  menus, which features are on, redirects and permissions. Modules can use it too. It is always on.

The page cache keeps: public pages (HTML and their Markdown version), sitemaps, `robots.txt`, `llms.txt` and
`llms-full.txt`, "not found" and "gone" pages, and permanent redirects. A module's pages only when the module says so.

It **never** keeps:

- anything for someone with a SightPress cookie: signed in, or "keep me signed in";
- members-only websites and pages, drafts and previews, search results, and pages that show the visitor's own details;
- `/` on a website with several languages, which sends each visitor to their language;
- requests with a query string the page uses. Marketing parameters such as `utm_source`, `gclid` or `fbclid` are left
  out (the statistics still read them), so they don't make a page miss the cache.

### When pages update

Before the request that changes something has finished, on every server that shares the cache:

- publishing, taking off, scheduling (also when the scheduled time comes), moving, deleting or restoring a page, and
  every change of a published page's text, title, address, summary or picture;
- menus, site settings and site details, the theme and its colours, features turned on or off, languages, redirects,
  and files replaced or deleted in the media library;
- whatever a module purges itself.

Otherwise a page is made again after `cache.ttl` seconds (one hour by default). `schedule:run` removes expired entries
once a day at 03:17 UTC.

Browsers get `Cache-Control: public, max-age=0, must-revalidate` and an `ETag`: they always ask, and get a quick
`304 Not Modified` when nothing changed. Pages for signed-in people are never kept by a browser or a CDN.

### Settings

All in `config/tenant.php`, under `cache`. Every key is optional; SightPress checks them when it starts.

```php
'cache' => [
    'enabled' => true,          // the page cache; the read cache is always on
    'store' => 'database',      // files, database or redis; by default the same as session.store
    'ttl' => 3600,              // seconds a page is kept at most: 60 to 45,000
    'shared_max_age' => 0,      // seconds a CDN in front may keep a page: 0 (none) to 3,600
],
```

See the [tenant configuration reference](tenant-config.md#page-and-read-caches) for each key. `ttl` can't be more
than 45,000 seconds (12.5 hours), half the time a contact form's security token lasts, so a form on a kept page can
always be sent.

### Choose a store

| Store | Where things are kept | Choose it when |
| --- | --- | --- |
| `files` | In files on this server | You have exactly one web server. A page from the cache then reads nothing from the database. |
| `database` | Pages in files on each server; what changed in each website's database | You have several web servers and no Redis. Every server sees a change at once. |
| `redis` | In a Redis server (`CACHE_REDIS_DSN`, or `SESSION_REDIS_DSN`) | You already run Redis, or your websites are very busy. |

By default the cache follows `session.store` (see
[Choose where sign-ins are kept](../how-to/choose-where-sign-ins-are-kept.md)), so with several servers it is already
shared. With `files` on several servers, each server keeps its own pages and a change on one server doesn't reach the
others until `ttl` runs out: don't use `files` with more than one server.

A store that can't be reached never breaks a page: SightPress makes every page fresh and writes why to the log.

### Clear the caches

`bin/sightpress site:cache:clear <site>` clears one website's page cache and read cache on every server that shares the
store, and records it in the website's audit log. Website admins have the same button under *Site settings →
Performance*. Neither is needed after a change made through SightPress; use them after a change made outside it.
`bin/sightpress cache:clear` is something else: it empties the installation's own cache folder (`cache_dir`), for
example after installing a theme.

### A CDN in front of your websites

A CDN can keep public pages too, but SightPress can't tell it when a page changes. So by default it tells CDNs not to
keep pages at all, and only browsers revalidate. To let a CDN keep pages for a short time, set
`cache.shared_max_age`, for example `60`: pages then also get `s-maxage=60`, and a change may take up to a minute to
reach visitors. Website admins see this on the *Performance* screen.

Set the CDN to follow the `Cache-Control` the website sends, to forward the `Host` header, and to bypass its cache for
requests with cookies. Theme, admin and module files carry a version in their address and are sent with
`Cache-Control: public, max-age=31536000, immutable`, so a CDN and browsers keep them for a year and get the new
version at once after an update. For pictures and other files in cloud storage, see
[Keep your files in the cloud](../how-to/keep-files-in-the-cloud.md).

### PHP: OPcache and workers

- **OPcache** is part of PHP and on by default for the web server. On a production server, give it room for
  SightPress and its packages, for example `opcache.memory_consumption=256` and
  `opcache.max_accelerated_files=20000`. With `opcache.validate_timestamps=0` PHP stops checking files for changes,
  which is a little faster: then restart PHP after every update of SightPress.
- **Preloading** (`opcache.preload`) isn't needed: SightPress doesn't ship a preload script, and OPcache alone gives
  nearly all of the gain.
- **PHP-FPM workers**: each worker handles one request at a time. A starting point for `pm.max_children` is the
  memory you can give PHP divided by the memory one worker uses (watch it under load, typically 40 to 80 MB), and
  never more than that. With the page cache on, most visits are answered in a few milliseconds, so a few workers serve
  many visitors.
- Compression (gzip, or Brotli where the web server has it) is the web server's job. The skeleton's nginx sends text
  compressed and keeps versioned files for a year; its configuration has the lines to uncomment for Brotli.

### How SightPress checks its speed

Every change to SightPress is tested against budgets: a number of database queries per page and admin screen, search
answering in under 200 ms on a 10,000-page website on every database engine, and Lighthouse on every kind of public
page (performance at least 90, accessibility and SEO 100, main content within 2.5 s, no layout shift, every
interaction answered within 200 ms). The admin screens read one screenful at a time, so they stay quick with
thousands of pages, files or people.

## For theme authors

### Pictures: `image_attributes()`

Content blocks write their own pictures with every attribute a fast page needs. A theme writes the pictures of its own
templates, such as the logo, with the `image_attributes()` Twig function:

```twig
<img class="logo" {{ image_attributes(branding_logo, {loading: 'eager'}) }}>
```

- The first argument has `url` (or `src`) and optionally `width`, `height`, `srcset` and `alt`.
- `loading`: `lazy` (the default) for pictures further down, `eager` for a logo or a picture near the top, `priority`
  only for the page's main picture, once per page.
- `sizes`: how wide the picture is shown, when it has a `srcset` (default `100vw`).
- `alt`: replaces the picture's own text; `''` for decoration.

It writes `src`, `srcset`, `sizes`, `width` and `height` (so the page doesn't jump), `loading`, `decoding` and
`fetchpriority`. A picture without an address, or a wrong `loading` or `sizes` value, is an error, so it shows up in your
preview. Needs SightPress 0.7 or later. The blocks' `sizes` assume a text column about 50rem wide and a page up to
72rem, like the default theme's; with very different widths they still work, as upper bounds.

### Fonts

- Bundle `woff2` files in `assets/fonts/` with `font-display: swap`, and keep them under about 150 KB a page in total:
  one or two families, only the weights you use. System fonts cost nothing.
- Preload only the one or two files the first screen uses, in the shell's `head` block, and nothing else:

    ```twig
    {% block head %}<link rel="preload" href="{{ asset('fonts/body.woff2') }}" as="font" type="font/woff2" crossorigin>{% endblock %}
    ```

### Scripts and styles

- Link every file with `asset()`, never a fixed `/assets/…` address: the address gets the version that lets browsers
  keep it for a year.
- Every `<script src>` needs `defer` or `type="module"`, so it never holds up the first paint. `theme:validate`
  refuses a template with a script that would.
- Don't move things after the page has drawn without keeping their room: a menu that a script closes should be
  closed in CSS while scripting is on (`@media (scripting: enabled)`), or the page shifts.
- No build step is needed. If you use one (Vite, for example), commit its output to `assets/`; see the theme
  template's README.

### Check your theme with Lighthouse

Themes made from the theme template run Lighthouse on their preview page in every pull request: performance at least
95, accessibility and SEO 100, best practices at least 95. To run it on your computer, with Node.js installed:

```sh
vendor/bin/sightpress-theme theme:preview . --out=build/theme-preview
npm install --no-save playwright@1 lighthouse@13 && npx playwright install chromium
node tools/lighthouse.mjs build/theme-preview
```

You should see a table with the scores on a phone and on a desktop, and "The preview page is within its Lighthouse
budgets." The full reports are in `build/lighthouse/`. See [Create a theme](../tutorials/create-a-theme.md).
