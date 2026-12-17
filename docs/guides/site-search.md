# Site search

Site search is your website's own search box. It finds your published pages in the language the visitor is reading,
on your own server, without sending anything to another company. This guide explains what it finds, how it matches
words and orders the results, and its limits.

**Who this guide is for:** people who write pages and want them to be found, and admins who decide whether the
website has search.

**What you need:** nothing to start: site search is on for new websites. To turn it off you need to be an admin. To
rebuild the search you need access to the command line of your SightPress installation. For the steps of searching
and leaving a page out, see [Search your website](../how-to/search-your-website.md).

## What it finds

Every published page, in each language it is published in:

- its title and its summary;
- the text of its blocks;
- the alternative text and captions of its pictures, the transcripts of its videos and recordings, and the names of
  its downloads.

Not found:

- drafts, pages waiting for review, archived pages and pages in the trash;
- a translation that is still a draft, even when the page itself is published;
- pages where **Leave this page out of the site’s own search** is ticked, in the page editor's **Search & AI**
  section. You choose it for each language of the page.

Pages for members only, and every page of a members-only website, are found only by people who are signed in.

Pages that ask search engines not to list them (**Ask search engines and AI search engines not to list this page**)
are still found by your own site search. The two settings are separate on purpose: a page can be useful to your
visitors without being in Google.

Modules you add can put their own content in the search, or replace how it searches. Their documentation says so.

## How words are matched

- Capitals and accents don't matter: `cafe` finds "Café", and `acessivel` finds "acessível".
- Words are reduced to their stem, so `libraries` finds "library". This works in English, Portuguese, Spanish,
  French, German, Italian, Dutch, Danish, Norwegian, Swedish, Finnish, Catalan, Romanian and Russian. In other
  languages, words are matched as they are written.
- Very common words, such as "the", "of", "de" or "und", are left out of the search in English, Portuguese, Spanish,
  French, German, Italian and Dutch. A search for `the library` searches for "library".
- Chinese, Japanese and Thai are written without spaces between words. Site search splits the text into words, so
  you can search for one word in a longer sentence.
- The last word you type also finds longer words that start with it: `accessib` finds "accessibility". This helps
  when you aren't sure how a word ends.

## How results are ordered

1. Pages that have every word come first. When no page has every word, the results page says so and shows the pages
   that have some of them.
2. A word in the title counts most, then a word in the summary, then a word in the text.
3. Rare words count more than words that are on many pages.
4. Newer pages get a small boost.

So a clear title and a summary help people find a page, as they do with search engines. See
[SEO and AI visibility](seo-and-ai-visibility.md#write-titles-summaries-and-descriptions).

## Limits

- A search uses the first 200 characters and the first 10 different words typed.
- The first 100,000 characters of each page's text are searched. Few pages are longer than that.
- Each page of results has 10 results.
- Each visitor can search 30 times a minute. After that, a **Too many searches** page says how many minutes to wait
  (for developers: HTTP status 429, with a `Retry-After` header). This keeps the website fast for everyone.

## Search engines and the results pages

Results pages ask search engines not to list them, but to follow their links (`noindex, follow`). They are never in
the sitemap or `llms.txt`. While site search is on, every page tells search engines how to search your website (a
`SearchAction`).

## Privacy

Site search keeps only the text of published pages, never anything about accounts or visitors. It doesn't store
what people search for.

When [analytics](analytics.md) is on, it counts the searches, without anything that identifies the person who
searched, so you can see what people look for and what they don't find. Searches by people who are signed in, or
whose browser asks not to be tracked, are not counted.

## Keeping the search up to date

The search follows every change as it is saved: publishing, unpublishing, saving, moving and deleting pages, and
changing a picture's alternative text or a recording's transcript.

Some changes affect the whole website: adding or removing a language, changing the main language, making the whole
website members-only, or turning search back on. After them, SightPress rebuilds the search within a minute, as long
as it [runs in the background](../how-to/run-in-the-background.md). A new website's search is built the same way.

Whoever runs your installation can check the search, or rebuild it straight away. In the `skeleton` folder (replace
`demo` with your website's short name):

```sh
docker compose run --rm --no-deps php bin/sightpress site:search:status demo
```

You should see one line per language, such as `en-GB: 12 documents, last indexed 2026-12-17 10:04 UTC.` If the
search is waiting to be rebuilt, a last line says "The index is out of date". To rebuild it now:

```sh
docker compose run --rm --no-deps php bin/sightpress site:search:reindex demo
```

Add `--locale=pt-PT` to rebuild one language only. The
[command line reference](../reference/command-line.md#site-search) lists the other search commands.

## Turning search off

Site search is a feature: an admin can turn it off on the **Features** screen. The search box, the results pages and
the `SearchAction` are then gone, and the **Leave this page out of the site’s own search** box is no longer shown in
the page editor. See [Turn features on or off](../how-to/turn-features-on-or-off.md).
