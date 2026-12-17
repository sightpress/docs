# Translate SightPress

**For:** anyone who wants to help and is fluent in a language. **You need:** a translation tool or a text editor, and
an email address or a GitHub account to send your work. You don't need to be a developer.

The admin panel, the website screens (sign-in, search, error pages) and the emails can be translated.

## Languages and regions

SightPress keeps the texts of a language in **one file with every text**, written the way the language's main country
writes it, and a **small file for each region** with only the texts that are different there.

| Language | Its file is written as in | Regions |
| --- | --- | --- |
| English (`en`) | the United Kingdom (the original texts) | `en-GB`, `en-US`, `en-CA`, `en-AU`, `en-NZ`, `en-IE` |
| Portuguese (`pt`) | Portugal | `pt-PT`, `pt-BR` |
| Spanish (`es`) | Spain | `es-ES`, `es-419` (Latin America), `es-MX`, `es-AR`, `es-US` |
| French (`fr`) | France | `fr-FR`, `fr-BE`, `fr-CH`, `fr-CA` |
| German (`de`) | Germany | `de-DE`, `de-AT`, `de-CH` |
| Italian (`it`) | Italy | `it-IT`, `it-CH` |

For example, the Brazilian Portuguese file only has the words Brazil says differently, such as *arquivo* for
*ficheiro*. Everything else comes from the Portuguese file. Mexico, Argentina and the other countries of Latin America
first take the Latin American Spanish file, then the Spanish one. A region's file may be empty. The file of the main
country's region always is.

People choose a region, never a bare language: the language list in the admin panel groups the regions under their
language, such as **Español** › **Español de España**.

## Which ones you can choose

Every language and region that comes with SightPress has been reviewed by a fluent speaker and can be chosen:

- **English**: British, American, Canadian, Australian, New Zealand and Irish.
- **Portuguese**: European and Brazilian.
- **Spanish**: of Spain, of Latin America, Mexican, Argentine and of the United States.
- **French**: of France, Belgium, Switzerland and Canada.
- **German**: of Germany, Austria and Switzerland.
- **Italian**: of Italy and Switzerland.

A language or region added later comes as a draft first. It comes with SightPress but can't be chosen until a fluent
speaker has reviewed it. Until then, people get the closest language they can choose, or British English.

## Review a language or a region

When texts change or new ones are added, they need a review again.

1. Download the file of the language, such as
   [messages.fr.xlf](https://github.com/sightpress/core/blob/main/resources/translations/messages.fr.xlf), or of the
   region, such as
   [messages.fr-CA.xlf](https://github.com/sightpress/core/blob/main/resources/translations/messages.fr-CA.xlf). The
   original texts are in
   [messages.en.xlf](https://github.com/sightpress/core/blob/main/resources/translations/messages.en.xlf).
2. Open it in a translation tool that reads XLIFF 2.0 files (the format of these files), such as Poedit, OmegaT or
   Virtaal, or in a text editor. Each text is a `<source>`, and its translation is the `<target>` next to it.
3. Read each translation. Correct what needs correcting. When a translation is right, change `state="translated"` to
   `state="final"` on the `<segment>` around it. That is how a review is recorded.
4. Some languages (German, French and Italian so far) have a list of the words they use for things in SightPress,
   the [glossary](https://github.com/sightpress/core/tree/main/resources/translations/glossary). Keep to it, so the same
   thing always has the same name.
5. Send the file back (see [Send your work](#send-your-work)).

You can also see the drafts in the admin panel while you review. Ask whoever runs your SightPress to set
`admin.draft_languages` to `true` in `config/tenant.php`. They should do this on a test installation, never on a live
website. The drafts then appear in the language list.

## What goes in a region's file

Only what someone in that region would say differently: spelling (*color*, *organization*), words (*celular*,
*courriel*), the form of address (Argentina's *vos*), example phone numbers and time zones. If a text reads well in the
language's own file, leave it out of the region's file. SightPress refuses a region's file that repeats the
language's text.

## Rules for every translation

- Keep the words in curly brackets, such as `{name}` or `{count}`, exactly as they are: SightPress puts a name or a
  number there. Keep any HTML, such as `<strong>`, too.
- Use ’ for an apostrophe in a text that has curly brackets, never '. A straight apostrophe before a curly bracket
  makes SightPress show the brackets instead of the name.
- A text with `{count, plural, one {…} other {…}}` changes with the number. Translate the words in each branch. You may
  add the forms your language needs, such as `few` or `many`, but keep `other` and any `=0`.
- Text messages (the codes sent by SMS) should only use letters from the SMS alphabet (GSM-7). This keeps them short
  and cheap. Don't use ’, « » or no-break spaces in them.
- Use the words people use every day, as the English does. Short sentences are better than long ones.

## Translate into a new language

1. Copy [messages.en.xlf](https://github.com/sightpress/core/blob/main/resources/translations/messages.en.xlf) and
   name it after the language, for example `messages.nl.xlf`. Change `trgLang="en"` to `trgLang="nl"`.
2. Write each translation in its `<target>`, with `state="translated"`.
3. Make an empty file for the main country, for example `messages.nl-NL.xlf`, and one for each region that says
   things differently.
4. Send your work. A second fluent speaker reviews it before people can choose it. Right-to-left languages, such as
   Arabic and Hebrew, also get a visual check of every screen.

## Send your work

- By email to <contribute@sightpress.org>, saying which language or region it is; or
- as a pull request (a proposed change) to the [core repository](https://github.com/sightpress/core), if you know
  GitHub. The files go in `resources/translations/`. Run `bin/sightpress-translations translations:check --report`
  first. It says what is missing and how much is reviewed (see the
  [translations reference](../reference/translations.md)).

Translating the documentation is not possible yet: it is written in British English only.
