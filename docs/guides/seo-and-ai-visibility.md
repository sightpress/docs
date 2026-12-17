# SEO and AI visibility

Search engines such as Google and Bing, and AI services such as AI search engines and assistants, read your website
and show it to people. SEO (search engine optimisation) means helping them understand your pages and show them well.
SightPress does most of the work for every public page. This guide explains what it does, what you write yourself,
and the choices you have.

**Who this guide is for:** people who write pages, and admins who choose how AI services may use the website.

**What you need:** an account on the website. To change the website's settings you need the **Manage site
settings** permission (admins have it). The exact list of fields, files and settings is in the
[Search and AI visibility reference](../reference/search-and-ai.md).

## How search engines and AI services find your pages

They follow links, and they read files that SightPress makes for them:

- the **sitemap**, a list of every page they may show;
- **`robots.txt`**, which asks them to stay out of some parts of the website;
- **`llms.txt`** and **`llms-full.txt`**, a list and the full text of your pages for AI services;
- a **Markdown version** of each page: the page as plain text, which AI services read best.

They only ever get pages that are published, public, and not marked to be left out. Drafts, pages for members only
and pages in the trash are never in these files.

## Write titles, summaries and descriptions

Open a page in the page editor. The **Search & AI** section has the fields that decide what search engines and AI
services see. Below them, **How a search result could look** shows a preview; choose **Update the previews** after a
change.

| Field | What people see | Tips |
| --- | --- | --- |
| **Title** (in **About the page**) | The title of the search result, followed by the website's name, such as "About us - Riverside Library". | Say what the page is about in a few words. Give each page its own title. |
| **Title in search results** | Replaces the title in search results only. | Fill it in only when the title on the page would be unclear on its own. Search engines show about 60 characters. |
| **Description for search engines** | The text under the title in search results, and when the page is shared on social networks. | One or two sentences that tell people what they will find. Search engines show about 160 characters, so put the important words first. |
| **Summary** | Lists of pages on your website, and AI services: it is at the top of the page's Markdown version. | One or two sentences, up to 300 characters. Write it for someone who will not read the page. |

When a page has no description, SightPress uses its summary, and when it has neither, its first words. That is why
a page without them can still appear, but rarely with the best text.

Good to know:

- Before you publish, the page's checks warn you when the description or summary is missing, when the description is
  longer than 160 characters, and when another page in the same language has the same title. They are warnings: you
  can still publish.
- Write the text for people, not for machines. Repeating a word many times doesn't help.
- If the AI assistant is on, the **Suggest** buttons under these fields draft them for you to check. See
  [AI assistant](ai-assistant.md).

## Choose what AI services may do

AI services read websites for two reasons:

- **AI search and assistants** read a page to answer someone's question, with a link back to the page.
- **AI training** collects pages to teach new AI models. People don't get a link back.

Admins choose between them in **Site settings**, in the **Search & AI** section, with **AI crawlers**:

- **Allow all: AI search, AI assistants and AI training may read the public pages** (the default). `robots.txt`
  says nothing extra.
- **AI search only: AI search and assistants may read the public pages and link to them, but AI training may not.**
  `robots.txt` asks the crawlers that train AI models, such as GPTBot, ClaudeBot, Google-Extended and CCBot, to stay
  out of the whole website.
- **Block all: no AI service may read the pages, and llms.txt and the Markdown versions of the pages are switched
  off.** `robots.txt` asks every AI crawler SightPress knows to stay out of the whole website, `llms.txt`,
  `llms-full.txt` and the Markdown versions included. The files are still there for people and other programs.

Things to know before you choose:

- Search engines are never affected. Google Search and Bing keep listing your pages whatever you choose.
- `robots.txt` is a request. Well-behaved crawlers follow it, but it is not a lock. To keep pages private, make them
  [members-only](../how-to/make-a-site-members-only.md).
- The full list of AI crawlers is in the [reference](../reference/search-and-ai.md#ai-crawlers).

## The Markdown version of a page

Every page has a Markdown version for AI services: add `.md` to its address, such as `/about.md`, or `/index.md` for
the home page (`/pt-pt/index.md` for the home page in another language). It has the title, the summary, the text of
every block, pictures with their alternative text, and recordings with their transcripts. So the time you spend on
alt text and transcripts helps AI services as well as people.

For developers:

- A request for the page's normal address whose `Accept` header prefers `text/markdown` gets the same Markdown.
- The answer has a `Link` header with the page's canonical address (`rel="canonical"`) and `Vary: Accept`
  (`Vary: Accept, Accept-Language` for the home page of a website in several languages).
- A page that search engines shouldn't list says `X-Robots-Tag: noindex`.
- Pages that may be listed point to their Markdown version with `<link rel="alternate" type="text/markdown">`.

## Websites in several languages

- Each page tells search engines about its translations (`hreflang` links), and names the website's main language as
  the one to show when no language fits (`x-default`). Only translations that may be listed are named.
- `/sitemap.xml` becomes a list of one sitemap per language, such as `/sitemap-en-gb.xml` and `/sitemap-pt-pt.xml`.
- `llms.txt` lists the pages under a heading for each language.

## Pages that are left out

- **Pages for members only** ask search engines not to list them or follow their links. They are left out of the
  sitemap, `llms.txt` and `llms-full.txt`. On a members-only website, `robots.txt` asks every crawler to stay out.
- **Ask search engines and AI search engines not to list this page**, in the page editor, keeps a public page out of
  search results, the sitemap, `llms.txt` and `llms-full.txt`. Your own site search can still find it, unless you
  also tick **Leave this page out of the site’s own search** (see [Site search](site-search.md)).
- **Address of the original** is only for a page that copies a page on another website. Search engines are sent to
  the original, and the copy is left out of the sitemap.
- While SightPress doesn't run in production (for example on your own computer), every page asks not to be listed,
  and `robots.txt` asks every crawler to stay out.

## What search engines learn about your website

Each page carries structured data: facts in a form that search engines read. It says what the page is, that it is
part of your website, and where it sits among the pages above it (a `BreadcrumbList`, which search results can show
instead of the address).
The pictures, videos and recordings on the page are described too. The details under **Who runs the site** in **Site
settings** say who publishes the website. While [site search](site-search.md) is on, the website also tells search
engines how to search it (a `SearchAction`).

**Tell search engines at once when a page is published or unpublished (IndexNow)** is off by default. When you turn
it on, the website sends the address of each page that is published or taken down to the search engines that use
IndexNow, such as Bing and Yandex. Nothing about people is sent. Your Privacy Policy then lists IndexNow among the
companies that get data.

## Check a website

Whoever runs your SightPress installation can check what search engines will find. In the `skeleton` folder (replace
`demo` with your website's short name):

```sh
docker compose run --rm --no-deps php bin/sightpress site:seo:check demo
```

It reports:

- a note when SightPress doesn't run in production, so every page asks not to be listed;
- titles longer than 60 characters ("the title for search engines has 72 characters; they show about 60");
- pages with no description or summary, and descriptions longer than 160 characters;
- every page left out of search, and why: `members only`, `noindex`, or `a copy of` another address;
- pages in the same language with the same title. This is the only problem: the command then ends with an error.

The last line says how many pages are in the sitemap, and how many problems there are to fix.

## Related pages

- [Write and publish a page](../how-to/write-and-publish-a-page.md)
- [Search and AI visibility reference](../reference/search-and-ai.md): every field, file and setting
- [Add captions and transcripts](../how-to/add-captions-and-transcripts.md)
