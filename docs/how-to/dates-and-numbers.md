# How dates and numbers follow the language

**For:** everyone who writes pages or uses the admin panel. **You need:** nothing. There is nothing to set up.

This guide explains how SightPress writes dates, times and numbers, and why prices always show their own currency.
It follows the languages you already chose.

!!! note "Which version this guide describes"

    This is how version 0.6 and later work.

## One rule: the language the person chose

One language decides all of these:

- month and day names;
- the order of day, month and year;
- the 12- or 24-hour clock;
- the first day of the week;
- the separators in numbers.

Which language it is depends on where the date or number appears:

| Where | Which language |
| --- | --- |
| The website's pages, its search and the emails sent from the contact form | The language of the page. Every visitor of that page sees the same. |
| The admin panel, your account screens, and the emails and texts sent to you | Your own admin language. See [Choose your language and region](choose-your-language-and-region.md). |
| Files for computers: downloads of data, sitemaps, the information for search engines | Always the international form, such as `2026-11-27`. |

Sometimes there is no choice, because the website has one language or the installation offers one admin language.
Then the main language is used.

For example, the same day is written `27 November 2026` in British English, `November 27, 2026` in American English
and `27. November 2026` in German. The number one thousand two hundred and thirty-four point five is `1,234.5` in
British English, `1.234,5` in German and `1’234.5` in Swiss German.

## Forms with a date

A date or time field uses your browser's own date picker. The hint next to it shows the form it expects, for example
"for example 27/11/2026".

## Prices always show their own currency

A price is written the way its own currency is written, whatever the language of the page. `£12.50` is `£12.50` on an
English page and on a German one. A price in euros is `12,50 €` everywhere. SightPress never changes a price from one
currency to another, and a website has no default currency.
