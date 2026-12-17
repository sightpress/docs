# Analytics

Analytics counts how many people visit your website, what they read, where they come from, what they search for and
which addresses are not found. It also shows which search engines and AI crawlers read the website. It counts on
your own server, without cookies and without anything that identifies a visitor. This guide explains what is counted,
what is never kept, how to read the figures and how long they are kept.

**Who this guide is for:** admins and editors who read the figures, and admins who decide whether the website counts
visits and for how long it keeps them.

**What you need:** the **View analytics** permission to see the figures (admins and editors have it), and **Manage
analytics** to change how long they are kept or delete them (admins have it). Analytics is an optional feature, on
for new websites. For the steps on the Analytics screen, see
[See who visits your website](../how-to/see-who-visits-your-website.md).

## How a visit is counted

When someone reads a page, SightPress sends the page first. Then it notes what was read.

To count each visitor once a day, it makes a **code** from the visitor's internet address and browser details,
mixed with a random key that is made new every day. Only the code is kept, never the address or the browser
details. The same person gets the same code all day, and another code the next day.

Once an hour, SightPress adds up the days that are over. Each finished day becomes a set of totals, and that day's
records and its key are deleted. After that, nobody can work out the codes again or link them to a person or to
another day. Today's figures are counted live.

What this means for the figures:

- A visitor is counted once per day. Visitors over several days are the sum of each day's visitors, so one person
  who comes back on three days counts three times.
- There is no "returning visitors" figure, on purpose.
- Days run from midnight to midnight in your website's time zone, so everyone sees the same figures.

## What is counted

- **Pages read by people**: the normal page and its [Markdown version](seo-and-ai-visibility.md#the-markdown-version-of-a-page),
  with the language of the page and the kind of device (phone, tablet or computer).
- **Where visitors came from**:
    - **Direct or unknown**: no link, or a link from your own website;
    - a **search engine** or an **AI assistant**, by name;
    - **another website**, by its name only, such as `example.org`, never the address of the page that linked;
    - a **campaign**: the label in `utm_source` or `ref` in the address of the link, such as
      `https://example.org/?utm_source=newsletter`. Only the label is kept, in lower case and up to 50 characters.
- **Pages not found**: the address that was asked for (up to 300 characters), so you can add a redirect. Missing
  icons, scripts and pictures are left out, and so are addresses that programs try when they look for weak spots,
  such as ones ending in `.php` or `.env`.
- **Site searches**, while [site search](site-search.md) is on: the words in lower case, cut to 100 characters, and
  the number of results. Searches that look like an email address, a phone number or a long number (six digits or
  more) are counted, but their words are not kept.
- **Search engines and AI crawlers**: programs that read the website, by name and kind (search engine, AI search, AI
  training or other), and what they read: pages, Markdown versions, the sitemap, `robots.txt`, `llms.txt` or
  `llms-full.txt`. They are counted apart and never as visitors.

## What is not counted

- People who are signed in to the website.
- Visitors whose browser asks websites not to track them, with Global Privacy Control or Do Not Track.
- The admin panel, pictures and other files, and pages that a browser only loads in advance.
- Redirects, and requests that only ask whether a page exists.

## What is never kept

- Internet addresses (IP addresses).
- Browser details (the "user agent").
- The part of an address after `?`, apart from a campaign label and the words of a site search.
- The full address of the page a visitor came from.

## Reading the figures

At the top of the Analytics screen, three sentences sum up the days you chose: visitors, page views, and page views
per visitor, each compared with the same number of days before. Below them, each report has its own heading.

Every chart is also written out, so you don't need to see it:

- **Visitors over time** has a sentence that says what the chart shows, such as how much visitors went up or down
  and the busiest day. **Show the data for each day** opens a table with every day.
- The other reports, such as **Pages read most**, **Where visitors came from** and **Devices**, are tables. The small
  bar next to each number is only decoration.
- Each report can be downloaded as a CSV file for a spreadsheet, with every row.

Tips:

- **Pages read most** shows which pages matter to people. Check that they are up to date.
- **Searches that found nothing** shows what people expect to find on your website and can't. Write the page, or
  use the words people use.
- **Pages not found** shows broken links. **Add a redirect** sends people to the right page.

## How long the figures are kept

Daily totals are kept for **25 months** by default, so you can compare two full years. Admins can keep them for
less: on the Analytics screen, under **Keeping analytics**, **Months to keep analytics for** takes a number from 1 to
25. Older figures are deleted within the hour. The setting is `analytics.retention_months`, and each change is in the
audit log.

Admins can also delete every figure at once with **Delete analytics data**. Counting goes on from then.

Turning analytics off on the **Features** screen stops the counting. The figures already counted are kept until they
are deleted.

## From the command line

Whoever runs your SightPress installation can read the same figures, or delete old ones:

- `site:analytics:report <slug>` shows the last 30 days; add `--report=` and `--format=csv` or `--format=json` for
  other reports and files. It warns when the figures haven't been added up for more than two hours, which means
  SightPress isn't [running in the background](../how-to/run-in-the-background.md).
- `site:analytics:purge <slug> --before=YYYY-MM-DD` deletes the figures from before a day.

See the [command line reference](../reference/command-line.md#analytics).

## Privacy and consent

!!! note "Not legal advice"
    This section explains how SightPress works, in plain words. It isn't legal advice. Ask someone who knows data
    protection law about your own case.

Analytics is built to keep nothing that identifies a visitor:

- It sets **no cookie**, runs **no script** in the visitor's browser and sends **nothing to another company**.
- It keeps no internet address, browser details or anything else that identifies a visitor, only a code made with a
  key that is thrown away every day.
- People who are signed in, and browsers that ask not to be tracked, are never counted.

Because nothing is stored on the visitor's device, the cookie rules (in the UK, PECR; in the EU, the ePrivacy rules)
don't ask you for consent to it, so the website needs no cookie banner for it. Until a day is over, its codes may
still count as personal data, because they are made from internet addresses. They are deleted when the day is added
up.

Two things to keep in mind:

- **Search words are kept as typed**, apart from the ones that look like an email address, a phone number or a long
  number. If someone searches for a person's name, the name is kept with the figures. Check **What people searched
  for** now and then, and delete the figures if something should not be there.
- **The web server keeps its own logs.** Whoever hosts your website usually keeps short-lived logs of requests,
  with internet addresses, to keep it secure. That is separate from analytics. Ask your host how long they keep
  them, and add it to your Privacy Policy.

The [Privacy Policy that SightPress writes](../how-to/review-your-privacy-policy.md) says the same, under **What is
collected when you visit**, while analytics is on. When you turn analytics off, the dashboard says **The Privacy
Policy needs a review**, with "No longer there: Visitor statistics". See also
[Privacy and GDPR for website owners](../privacy/for-site-owners.md).
