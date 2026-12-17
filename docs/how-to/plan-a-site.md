# Plan your website

**For:** anyone planning a new website, and whoever will run the server. **You need:** nothing yet: no account and no
installation. You don't need to be technical.

This guide helps you decide how to set up a SightPress website before you build it. Answer a few questions about what
the website needs. The guide then suggests the settings to choose and the content to write. Some choices are made by
whoever runs your SightPress installation, and this guide says which ones.

!!! note "Which version this guide describes"

    This guide describes version 0.7. If you run 0.6, update first. Version 0.6 has no page cache, counts sign-in
    tries on each server apart, and has no Markdown, HTML or text-only page editors. Version 0.5 also has no privacy
    tools, no shared sign-ins for several servers, and fewer blocks and admin languages. See
    [Update SightPress](update-sightpress.md).

## Step 1: Answer these questions

Write down your answers. Each one points to a choice in the next steps.

| Question | Why it matters |
| --- | --- |
| Who is the website for, and what must they be able to do? | Decides your pages and calls to action. |
| Is it public, or only for members? | Decides who can read it and whether search engines can find it. |
| Who will write, check and publish pages? | Decides the roles you give people. |
| Which languages do you need? | Decides how much translation to plan for. |
| Will you publish large videos, audio or many files? | Decides file storage and upload limits. |
| Do you expect a few visitors or a lot? | Decides the database, one web server or several, and whether you need a CDN (a service that delivers files from near each visitor). |
| How will people write pages: with blocks, or as Markdown, HTML or plain text? | Decides which page editors to leave on. |
| Who will look after the server? | Decides who keeps it up to date and secure. |
| Will you run one website or several? | Decides what to set for every website and what to set for each one. |
| Do you want visitor figures, an AI assistant or features from other modules? | Decides which optional features to turn on. |
| Should only people from your organisation join? | Decides the email policy and whether colleagues can register themselves. |
| Will people want texts, or to sign in with their phone? | Decides whether to set up text messages, and their cost. |
| What personal data will you keep, and for how long? | Decides your privacy settings and what your Privacy Policy says. |

## Step 2: Start from the closest kind of website

Pick the row closest to yours. You can change every choice later.

| Kind of website | Database | Files | Access | People | Features |
| --- | --- | --- | --- | --- | --- |
| Personal website or portfolio | SQLite | On the server | Public | One admin | Search off if there are few pages |
| Small business | SQLite | On the server | Public | One admin, perhaps an editor | Search and analytics |
| Charity or community group | SQLite or MariaDB | On the server | Public, with some members-only pages | Admin, editor, volunteer contributors | Search and analytics |
| Podcast or media project | MariaDB or PostgreSQL | Cloud storage and a CDN | Public | Admin and editors | Search and analytics |
| School, library or museum | MariaDB or PostgreSQL | Server, or cloud storage if there is a lot of media | Public | Web editor, staff as contributors | Search and analytics |
| Public service or health information | MariaDB or PostgreSQL | Server or cloud storage | Public | Editors approve every page | Search, and analytics if your policy allows it |
| Private club or staff website | SQLite or MariaDB | On the server | Members-only, perhaps with colleagues registering by work email | Admin, editors, members | Search |
| Agency or group of websites | MariaDB or PostgreSQL | Cloud storage per website | Set per website | Separate people per website | Defaults set for all websites |

## Step 3: Choose your options

### Database

Each website has its own database. You choose it when you [create the website](create-a-site.md).

| Choose | When |
| --- | --- |
| **SQLite** | One small or medium website on one server. It is a single file and needs nothing else. |
| **MariaDB or MySQL** | Several people edit at once, the website is busy, or your host already provides it. |
| **PostgreSQL** | Your organisation already uses it, or the website is large and busy. |

You can move later, but SightPress doesn't copy the data for you. See `site:db:change` in the
[command line reference](../reference/command-line.md).

### File storage

| Choose | When |
| --- | --- |
| **On the server** (the default) | Pictures and documents, and a server with enough disk space. |
| **Cloud storage** | Lots of media, large files, or more than one server. Works with AWS, Cloudflare and other S3-compatible services. |
| **Cloud storage with a CDN** | Visitors in many countries, or popular audio and video. A CDN delivers public files from near each visitor. |

Whoever runs the installation sets up cloud storage with the command line tool. This example uses AWS in London:

```sh
bin/sightpress site:storage:provision demo --provider=aws --region=eu-west-2 --dry-run
bin/sightpress site:storage:provision demo --provider=aws --region=eu-west-2
bin/sightpress site:storage:s3 demo --bucket=your-bucket --region=eu-west-2
bin/sightpress site:storage:migrate demo
bin/sightpress site:storage:cdn demo --url=https://files.example.org
```

- The first command only shows the plan. It creates nothing and contacts nobody.
- The second needs your provider's keys in the server's environment: `SIGHTPRESS_AWS_ACCESS_KEY_ID` and
  `SIGHTPRESS_AWS_SECRET_ACCESS_KEY`. For Cloudflare, use `--provider=cloudflare` with
  `SIGHTPRESS_CLOUDFLARE_ACCOUNT_ID` and `SIGHTPRESS_CLOUDFLARE_API_TOKEN`.
- The third needs keys limited to this bucket, in `SIGHTPRESS_S3_ACCESS_KEY` and `SIGHTPRESS_S3_SECRET_KEY`. For a
  provider other than AWS, also give its address with `--endpoint`.
- The website keeps using its current files until `site:storage:migrate` has copied them.

### Upload limits

| Kind of website | Suggested setup |
| --- | --- |
| Brochure website, or shared hosting | The **Small or shared hosting** values |
| Most websites | The **Standard** values, which need no change |
| Podcast, video or photography | The **Lots of media** values, with higher audio and video limits for that website |

[Choose upload limits](choose-upload-limits.md) gives the exact values. To add many files at once, or very large ones,
use `site:media:import`, which applies the same safety checks.

### Who can read and join

- **Public** is the default. Search engines and AI services can find the pages.
- **Some pages for members** suits reports or resources for a group. See
  [Make a website or a page members-only](make-a-site-members-only.md).
- **The whole website for members** hides every page from search engines and AI services.
- **Open sign-up** suits communities. Keep new people as **Member**. See [Let people sign up](let-people-sign-up.md).
- **Invitation only** is the default, and suits most teams and private websites.
- **Only your organisation's email addresses** can be set for every website by whoever runs the installation. On
  members-only websites, colleagues can then register with their work email without an invitation. See
  [Keep websites to your organisation](keep-websites-to-your-organisation.md).

### Roles

Give each person the lowest role that lets them do their work. Try to have at least two people who can publish, so
that someone can cover absences.

| Role | Give it to |
| --- | --- |
| **Admin** | The one or two people responsible for the website. |
| **Editor** | People who check and publish pages. |
| **Contributor** | People who write, such as volunteers or staff, whose pages need approval. |
| **Member** | People who only read members-only pages. |

If none fits, [create a custom role](create-a-custom-role.md) with exactly the permissions someone needs, such as an
"Events editor". See [Roles and permissions](../reference/roles-and-permissions.md).

### Text messages and two-step confirmation

Text messages are off until whoever runs the installation sets up a provider (Twilio, or one a module adds). Each
message costs money, so set a monthly budget.

| Use | Good for | Think about |
| --- | --- | --- |
| [Notifications by text](text-message-notifications.md) | Editors who need to know at once when a page waits for review. | People choose it themselves, and can reply STOP. |
| [Sign in with your phone](sign-in-with-your-phone.md) | People who find a mobile number easier than an email address. | Only verified numbers work. |
| [Confirm important changes](confirm-important-changes.md) | Any website where a wrong change would do harm, such as giving someone the admin role. | Everyone who makes such changes needs a mobile number. |

A mobile number is personal data: say why you ask for it in your Privacy Policy. See
[Set up text messages](set-up-text-messages.md).

### Languages

Choose one main language. Add others only when someone can keep them up to date. A page without a translation is
better than an old one. A website with one language shows nothing about languages, and you can add one later. See
[Add a language](add-a-language.md) and [Run a website in one language](run-a-site-in-one-language.md).

The admin panel is available in English, Portuguese, Spanish, French, German and Italian, each with its regions, and
each person chooses their own: see [Choose your language and region](choose-your-language-and-region.md). A website can
publish in other languages too. Dates and numbers follow the language of the page, and prices always show their own
currency: see [How dates and numbers follow the language](dates-and-numbers.md).

### Privacy and personal data

SightPress keeps as little as it can, and visitors who only read get no cookie. Plan:

- **How long to keep data.** Under **Site settings**, **Privacy**, choose how long the audit log, accounts never
  confirmed and other records are kept. The suggested times suit most websites. See
  [Choose how long data is kept](choose-how-long-data-is-kept.md).
- **Your Privacy Policy.** SightPress writes it from what the website keeps and the features that are on. Read it,
  add what only you know, and review it when the dashboard says a feature changed it. See
  [Review your privacy policy](review-your-privacy-policy.md).
- **Who answers data requests.** People can [download their data](download-your-data.md) and
  [delete their account](delete-your-account.md) themselves. Decide who helps when they ask you instead: see
  [Answer a data request](answer-a-data-request.md).

### One web server or several

Most websites need **one web server**. With the page cache, one server answers many visitors. SQLite with files on
the server is a supported, fast way to run SightPress. Choose several servers only when one isn't enough, or the
website must keep running while one server is down.

Whoever runs the installation chooses where SightPress keeps what all the servers must share: sign-ins, the page
cache and the counts of sign-in tries and codes (the rate limits).

| Setup | Keep sign-ins, the cache and the rate limits in | Also |
| --- | --- | --- |
| **One web server** | The database (the default), or `files` on the server | Nothing else. |
| **Several web servers** | The database (the default) or Redis; never `files` | Give every server the same `APP_SECRET`, and use cloud storage or a shared folder for uploads. |
| **Behind a load balancer or a CDN** | As above | List it in `trusted_proxies`, so each visitor's own address counts and links use `https://`. |

With `files` on several servers, each server keeps its own pages and its own counts. A change on one server can then
take up to an hour to reach the others, and someone guessing a password gets more tries. See
[Choose where sign-ins are kept](choose-where-sign-ins-are-kept.md), the
[performance guide](../reference/performance.md#choose-a-store) and
[What operators must do](../security/operators.md#name-your-proxies).

### Speed

Pages are fast without any setup. SightPress keeps each public page ready after its first visit. It makes the page
again the moment anything on it changes, so you never clear anything after publishing. Its own pages score 90 or more for
performance in Lighthouse on a phone. Pages for people who are signed in, members-only pages and search results are
always made fresh, so they are a little slower.

- **Pictures:** upload the picture you have, at full size. SightPress makes copies from 320 to 1,920 pixels wide and
  each browser takes the one it needs. For a picture across the whole page, upload one at least 1,920 pixels wide.
- **The top of the page:** put the main picture in the first blocks, and start with one large picture rather than a
  gallery. Pictures further down load when the reader gets near them.
- **A CDN** helps when visitors are far from your server, or the website is very busy. Put your files behind one
  first (see [File storage](#file-storage)). A CDN may also keep pages for a short time if whoever runs the
  installation sets `cache.shared_max_age`, for example to 60 seconds: a change may then take up to that long to
  reach visitors.

See [Keep your website fast](keep-your-site-fast.md) and the [performance guide](../reference/performance.md).

### Page editors

Besides the block view, people who may edit a page can write it as one document. Each editor is on until an admin
turns it off in the **Page editors** section of **Site settings**. Turning one off changes no page.

| Editor | Leave it on when | Think about |
| --- | --- | --- |
| **Markdown** | People write in Markdown elsewhere, or paste long text. | They learn a short notation for blocks that aren't text. |
| **HTML** | People paste from other websites or tools that give HTML. | What isn't allowed is taken out on saving, and listed first. |
| **Text only** | People want to correct words quickly, or find a plain text box easier. | A text block or table changed in it loses its bold, italics, colours and the language of its phrases. Turn it off if your pages mix languages. |

See [Turn page editors on or off](turn-page-editors-on-or-off.md) and the
[page editors reference](../reference/page-editors.md).

### Who looks after the server

Someone must be responsible for the server, not only the website. Before the website goes on the internet, they:

- set up HTTPS with a certificate that renews itself, and run SightPress in production mode;
- make the secret keys, keep a copy apart from the backups, and give every server the same `APP_SECRET`;
- list the load balancers and CDNs in front of SightPress in `trusted_proxies`;
- back up the databases, files and settings, and test that a backup can be restored;
- update SightPress when a new version comes out, and run `bin/sightpress system:check` after each change.

[What operators must do](../security/operators.md) explains each one.

### Look and layout

Start with the default theme. You can install other themes and change the colours on the **Appearance** screen.
SightPress checks that they stay readable. Choose a layout for each page:

| Layout | Good for |
| --- | --- |
| **Home page** | The first page, with a large introduction. |
| **Standard page** | Most pages. |
| **Landing page** | A single campaign or call to action. |
| **Page with a side column** | A section with several related pages. |
| **Wide page** | Wide galleries and tables. |

See [Choose a page layout](choose-a-page-layout.md) and [Install and change a theme](install-and-change-a-theme.md).

### Optional features

| Feature | New websites | Turn it on when | Think about |
| --- | --- | --- | --- |
| [Site search](search-your-website.md) | On | The website has more than a handful of pages. | Leave private or duplicate pages out of the search. |
| [Analytics](see-who-visits-your-website.md) | On | You will act on the figures. | You can keep them for 1 to 25 months. |
| [AI assistant](use-the-ai-assistant.md) | Off | You want help drafting, and have an API key and a budget. | Check where the service processes data. A person checks every suggestion. |
| [Modules from others](add-a-module.md) | Off | You need a feature SightPress doesn't have, such as events. | Install only modules you trust, and turn each one on only where it is needed. |

If you run several websites, set the defaults for all of them in `config/tenant.php`. See
[Turn features on or off](turn-features-on-or-off.md).

### Search engines and AI services

In **Site settings**, under **Search & AI**, choose whether AI services may read your pages:

- **Allow all** suits most websites that want to be found.
- **AI search only** lets AI assistants link to you, and asks crawlers that train AI models to stay out.
- **Block all** asks every AI crawler to stay out.

See [Search and AI visibility](../reference/search-and-ai.md).

## Step 4: Plan your content

Every new website starts with a home page, About, Contact, a privacy notice, terms of use and an accessibility
statement. These are starting points. **Read and rewrite each one**, especially the privacy notice and terms, so they
are true for your organisation.

| Kind of website | Suggested pages | Most useful blocks |
| --- | --- | --- |
| Personal website | Home, About me, Projects, CV, Contact | Text, Image, File download |
| Portfolio | Home, Work, one page per project, About, Commissions | Gallery, Columns, Video, Contact form |
| Small business | Home, What we offer, Prices, About us, Find us, Contact | Hero, Table for prices, Contact details, Contact form |
| Charity or community group | Home, What we do, Get involved, Donate or volunteer, Annual reports, Contact | Call to action, Video, File download, List of pages |
| Podcast or media project | Home, Episodes, one page per episode, Guests, About | Audio with a transcript, File download |
| School, library or museum | Home, Visit us, Opening hours, What's on, Accessibility, Policies, Contact | Table for opening hours, Questions and answers, Video, Video or map from another site |
| Public service or health information | Home, one page per service, How to apply, Forms, Accessibility, Contact | Questions and answers, Callout, File download, Sign language video |
| Private club or staff website | Home, News, Guides, Documents, People, Contact | Text, File download |

!!! tip "Tables, questions and details that stay right"

    Opening hours, prices and timetables can go in a **Table** block: plan a short caption for each table and a
    heading for every column, and keep tables for data. See [Add a table](add-a-table.md). Frequently asked questions
    go in a **Questions and answers** block ([guide](add-questions-and-answers.md)), and guides for users can show
    [code examples](add-a-code-example.md). Write your phone number, email and address once in **Site settings** and
    [insert them as details](insert-site-details.md), so every page stays right when they change.

For every website, plan to:

- write one clear purpose for each page, and put the most important thing first;
- use short headings in order, so that screen reader users can move through the page;
- write alternative text for every picture that carries meaning;
- add captions to videos and transcripts to audio before you publish;
- use link text that says where the link goes, never "click here";
- offer important PDF content as a page too;
- give every page its own title and description for search engines.

## Step 5: Check before you launch

- [ ] The name, logo, contact details and time zone are right in **Site settings**.
- [ ] Every ready-made page has been read and rewritten.
- [ ] The contact form reaches the right person.
- [ ] Each person has the right role, and at least two people can publish.
- [ ] Every page passes the accessibility checks.
- [ ] You have tried the main tasks with a keyboard alone, and with a screen reader if you can.
- [ ] `site:seo:check` reports no duplicate titles.
- [ ] Whoever runs the installation has a copy of the `sites` folder, the databases and `APP_SECRET`.
- [ ] Whoever runs the server has read [What operators must do](../security/operators.md), and
  `bin/sightpress system:check` says "No problems found."
- [ ] The main picture of each important page is near its top, and only the page editors you need are on.
- [ ] The Privacy Policy has been read, completed and published, and someone knows how to answer a data request.
- [ ] Someone is responsible for updates, and has read [Update SightPress](update-sightpress.md) and
  [Keep your website secure](keep-your-site-secure.md).

## What to plan around today

SightPress doesn't do the following yet. If your website depends on one of them, plan another way or wait.

- **A guide for a public server.** Getting started covers your own computer. Have someone experienced set up HTTPS,
  backups and updates; [What operators must do](../security/operators.md) lists what that involves.
- **Uploads on several web servers.** Sign-ins are shared, but files kept on a server's disk aren't: the servers must
  share the upload folder, or use cloud storage.
- **Shops and payments, event booking, or a blog with an RSS feed.** Podcasts can publish episodes as pages, but
  SightPress doesn't produce a podcast feed.

## Where to go next

1. Follow [Getting started](../getting-started.md) to run SightPress.
2. [Create your website](create-a-site.md) with the choices you made.
3. [Write and publish your first page](write-and-publish-a-page.md).
