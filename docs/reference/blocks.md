# Blocks

**For:** editors, contributors and admins who write pages, and developers who add kinds of block. **You need:**
nothing else to read this page. To add blocks to a page, the **Create pages** or **Edit own pages** permission.

A page's content is a list of **blocks**, shown one after another. Each kind of block holds one kind of content, such
as a heading, some text or a picture. SightPress comes with 26 kinds. Add-on modules can add more.

This page lists every kind, its fields and their limits, and what SightPress checks for accessibility. To add, move
and remove blocks, see [Write and publish a page](../how-to/write-and-publish-a-page.md).

## How blocks are checked

- **When you save**, every block is checked. Every problem is listed at once, at the top of the page, with a link to
  the field, for example "Heading text: Fill in this field." Nothing is saved until every block is fine.
- **When you publish**, SightPress checks the page for accessibility. Problems marked "stops publishing" below must be
  fixed first. Problems marked "suggestion" don't stop publishing.
- **Files** come from the website's media library and must be the right kind, for example a picture for an Image
  block. Visitors only see files that are published in the media library; a page that uses an unpublished file
  can't be published.
- **Every block also has a text version**, which AI search engines and other readers get as Markdown. See
  [Search and AI visibility](search-and-ai.md).

Fields marked *required* must be filled in. All the others are optional.

## Heading

A heading that starts a part of the page.

| Field | Limits |
| --- | --- |
| **Heading text** (required) | Up to 200 characters. |
| **Level** (required) | 2 to 6. Level 2 starts a main part of the page, 3 a part of that, and so on. The page title is the only level 1. |

- Stops publishing: a heading that skips a level, such as a level 4 straight after a level 2.

## Text

Formatted text: paragraphs, lists, links and more.

| Field | Limits |
| --- | --- |
| **Text** (required) | Up to 100,000 characters, written as HTML. |

You can use paragraphs `<p>`, headings `<h2>` to `<h6>`, lists `<ul>`, `<ol>` and `<li>`, links `<a href="…">`,
`<strong>` and `<em>`. Quotes, code, abbreviations and description lists work too, and a text or background colour
written as `style="color: #1a1a1a"` or `style="background-color: #ffeb3b"`. Anything else is removed when you save.
Scripts, embedded frames and pictures are always removed; use an Image block for pictures. Text pasted from other
editors keeps its words.

- Stops publishing: a link with no text; a level 1 heading or a heading that skips a level; a colour that is too
  faint to read (a contrast below 4.5 to 1, in light or dark mode); a language code that isn't real.
- Suggestion: link text that doesn't say where it goes, such as "click here", "read more" or a bare web address.

## Image

One picture from the media library.

| Field | Limits |
| --- | --- |
| **Image** (required) | A picture from the media library. |
| **Alternative text** | Up to 1,000 characters. What the picture shows, for people who can't see it. |
| **The picture is only decoration: screen readers skip it** | Tick it only for a picture that adds nothing to the page. |
| **Caption** | Up to 2,000 characters. Shown under the picture, for everyone. |

- Stops publishing: no alternative text, when the picture isn't marked as decoration.
- Suggestion: alternative text that looks like a file name, starts with "image of", or is longer than 250 characters.

## Gallery

A set of pictures, shown as a list so that screen readers say how many there are.

| Field | Limits |
| --- | --- |
| **Pictures** (required) | 1 to 50 pictures. Each has **Picture**, **Alternative text**, the decoration tick box and **Caption**, as in an Image block. |
| **Caption of the gallery** | Up to 2,000 characters. Shown under all the pictures. |

Every picture is checked like an Image block.

## Video

A video from the media library, with captions and a transcript. It never starts by itself.

| Field | Limits |
| --- | --- |
| **Video** (required) | A video from the media library. |
| **Title** (required) | Up to 200 characters. Names the video for screen readers and search engines. |
| **Captions** | A WebVTT captions file (`.vtt`) from the media library. |
| **Language of the captions** | A language tag such as `en-GB`. Leave it empty for the page's language. |
| **The video has no speech or important sounds, so it needs no captions** | A tick box. |
| **Poster picture** | A picture shown before the video plays. |
| **Transcript** | Up to 100,000 characters. Everything said and shown, as text. Shown under the video behind a **Transcript** button. |

- Stops publishing: a video with speech but no captions; a video marked as having no speech, but with no transcript
  that describes what it shows.
- Suggestion: a video without a transcript.

A captions file is a plain text file whose first line is `WEBVTT`. Upload it to the media library like any other
file.

## Audio

A sound recording from the media library, with a transcript. It never starts by itself.

| Field | Limits |
| --- | --- |
| **Audio** (required) | A sound file from the media library. |
| **Title** (required) | Up to 200 characters. Names the recording for screen readers and search engines. |
| **Transcript** | Up to 100,000 characters. Everything said, as text. Shown under the player behind a **Transcript** button. |

- Stops publishing: no transcript.

## File download

A link to a file from the media library, such as a PDF.

| Field | Limits |
| --- | --- |
| **File** (required) | A file from the media library. |
| **Link text** (required) | Up to 200 characters. What the file is, for example "Annual report 2026". |

SightPress adds the file's type and size to the link, written for the page's language: "Annual report 2026 (PDF,
2.3 MB)".

- Suggestion: link text that says nothing on its own, such as "here" or "details".

## Call to action

A button that leads somewhere.

| Field | Limits |
| --- | --- |
| **Button text** (required) | Up to 80 characters. Say what happens, for example "Book a visit". |
| **Link address** (required) | Up to 2,000 characters. A page of this website, such as `/contact`, a full address such as `https://example.org`, or a `mailto:` or `tel:` address. |
| **Style** | Primary for the main action of the page, secondary for others. |

- Suggestion: button text that doesn't say what happens, such as "click here".

## Columns

Two to four columns side by side on wide screens, one after another on narrow screens and when zoomed in. The
columns are read in order: the first column, then the second.

| Field | Limits |
| --- | --- |
| **Columns** (required) | 2 to 4 columns. |
| **Blocks** in each column | Up to 50 blocks of any kind except Columns. |

Every block in a column is checked as if it were on the page.

## Contact form

A form visitors use to send you a message. It has fields for their name, e-mail address and message.

| Field | Limits |
| --- | --- |
| **Send messages to** (required) | The e-mail address that gets the messages. It is never shown on the page. |
| **Email subject** | Up to 100 characters. The subject of the e-mails you get. |
| **Button text** | Up to 40 characters. |
| **Message after sending** | Up to 300 characters. The thank-you message visitors see. |

- Messages arrive from the website's own address. Reply to them as usual: the reply goes to the visitor.
- Spam is kept out without a puzzle: a hidden field that people never see, and at most 5 messages per visitor every
  10 minutes.
- When something is missing, the visitor comes back to the same page with a list of what to fix, which gets focus,
  and what they typed is kept. After sending, the thank-you message gets focus.
- The form only works on a published, public page.

## Video or map from another site

A YouTube or Vimeo video, or an OpenStreetMap map, shown from its link.

| Field | Limits |
| --- | --- |
| **Link to the video or map** (required) | Up to 2,000 characters. Only YouTube, Vimeo and OpenStreetMap links are accepted. |
| **Title** (required) | Up to 200 characters. Says what it shows, for example "Map of the library". |

- Nothing loads from the other site until the reader presses **Show the video** or **Show the map**. Until then the
  block says who the provider is and links to their privacy policy and to the original. Without JavaScript, the link
  is there.
- YouTube videos use YouTube's privacy-enhanced address, and Vimeo is asked not to track.

## List of pages

A list of pages that keeps itself up to date.

| Field | Limits |
| --- | --- |
| **Which pages** (required) | The pages under a page, or the pages changed most recently. |
| **Under the page at** | The address of a page of this website, such as `/services`. Leave it empty for the top-level pages. |
| **How many pages, at most** | 1 to 12. |
| **Show each page's summary** | A tick box. |

- Shown as a list or as cards (choose under the block's look). Each page has one link.
- It only lists pages everyone may read: members-only pages never appear, not even in the Markdown version, `llms.txt`
  or search results. On a members-only website the list stays empty for now.
- The home page and the page the list is on are never in the list.

## Sign language video

A video in a sign language, such as British Sign Language (BSL), Irish Sign Language or International Sign.

| Field | Limits |
| --- | --- |
| **Video** (required) | A video from the media library. |
| **Title** (required) | Up to 200 characters, for example "This page in British Sign Language". |
| **Sign language** (required) | The sign language the video is in. It is shown under the video. |
| **Captions** (required) | A WebVTT captions file (`.vtt`), for people who don't sign or use another sign language. |
| **Language of the captions** | A language tag such as `en-GB`. Leave it empty for the page's language. |
| **Poster picture** | A picture shown before the video plays. |
| **Transcript** | What is signed, as text. |

## Table

A table of data: a caption, a row of column headings, and rows of cells. Use it for data, such as opening hours or
prices, not to place things side by side (that is what Columns is for).

| Field | Limits |
| --- | --- |
| **Table caption** | Up to 300 characters. The table's name, always shown above it. Screen readers read it first. |
| **The first cell of each row is the row's heading** | Tick it when each row is about one thing, such as a day of the week. |
| **Columns** (required) | 1 to 12. Each has a heading of up to 200 characters and lines up its text at the start (default), in the centre or at the end. |
| **Rows** (required) | 1 to 100, each with exactly one cell for each column. |
| **Cell** | Up to 2,000 characters of formatting that stays in one line: bold, italics, links, abbreviations, code, line breaks and other languages. Paragraphs, lists and headings become lines of text; pictures and scripts are removed. An empty cell keeps its place. |

- A wide table scrolls inside its own area, which you can reach with the keyboard (Tab, then the arrow keys). The page
  itself never scrolls sideways, also on a phone or when zoomed in.
- In the text version, the caption is a paragraph and the table is a Markdown pipe table. Site search finds the
  caption, the headings and the cells.
- Stops publishing: no caption; a column without a heading; a row without its heading, when row headings are on; a
  link with no text.
- Suggestion: link text that doesn't say where it goes; two columns with the same heading; a table with one column
  (a list is easier to read).

## Quote

Someone's words, with who said them and where they come from.

| Field | Limits |
| --- | --- |
| **Quote** (required) | Up to 2,000 characters, without quotation marks. An empty line starts a new paragraph. |
| **Who said it** | Up to 200 characters. |
| **Role or organisation** | Up to 200 characters. |
| **Name of the source** | Up to 200 characters, for example the title of the article or book. |
| **Link to the source** | A page of this site, such as `/about`, or a full address. |

- Screen readers read it as a quotation, with who said it as its caption.
- Suggestion: a source name that doesn't say where the link goes, such as "read more".

## List

A bulleted or numbered list, or a checklist.

| Field | Limits |
| --- | --- |
| **Kind of list** (required) | Bulleted, Numbered or Checklist. |
| **First number** | 0 to 100,000, for a numbered list. It starts at 1 when this is empty. |
| **List items** (required) | 1 to 100 items, each up to 300 characters. An empty item is refused. |
| **Done** | For a checklist: whether the item is done. |

- It is a real list, so screen readers say how many items it has. Each item of a checklist says "Done" or "To do" in
  words, not only with a tick.

## Callout

A box that stands out: information, a tip, a warning, or something that went well.

| Field | Limits |
| --- | --- |
| **Kind of callout** (required) | Info, Tip, Warning or Success. Shown as a word and an icon at the start of the box. |
| **Title** | Up to 200 characters, shown after the word, for example "Warning: The lift is closed". |
| **Text** (required) | Up to 100,000 characters of formatted text, as in a Text block. |

- The word says which kind it is; the colour never does on its own. A callout doesn't interrupt a screen reader.
- Stops publishing: a link with no text. Suggestion: link text that doesn't say where it goes.

## Accordion

Parts of a page that open and close under their titles, such as directions or details few people need.

| Field | Limits |
| --- | --- |
| **Parts** (required) | 1 to 50, each with a **Title** (up to 200 characters) and its **Text** (formatted, up to 100,000 characters). |

- Each part opens with Enter or Space, and works without JavaScript. The browser's find-in-page opens a closed part
  that holds what you look for. The text version (Markdown) has every part, open.
- Stops publishing: a link with no text. Suggestion: link text that doesn't say where it goes.

## Questions and answers

Like an accordion, for frequently asked questions.

| Field | Limits |
| --- | --- |
| **Questions** (required) | 1 to 50, each with a **Question** (up to 200 characters) and its **Answer** (formatted, up to 100,000 characters). |

- Search engines get the questions and answers as a schema.org `FAQPage`. A page has one: the questions of every
  Questions and answers block on it go together.
- Stops publishing: a link with no text. Suggestion: link text that doesn't say where it goes.

## Divider

A line between two parts of a page. It has no fields. Screen readers announce it as a separator.

## Space

Empty space between two blocks, in the theme's sizes.

| Field | Limits |
| --- | --- |
| **Size** (required) | Small, Medium or Large. |

- Only decoration: nothing is read out. To start a new part of a page, a heading is better.

## Hero

A large opening for a page: a heading, a short lead, up to two buttons, and a picture beside the text or behind it.

| Field | Limits |
| --- | --- |
| **Heading** (required) | Up to 200 characters. |
| **This heading is the title of the page** | Only in the first block. The hero's heading then takes the place of the page's own title, as its only level 1 heading. |
| **Lead** | Up to 300 characters: one or two short sentences under the heading. |
| **Layout** (required) | Only text, Picture before the text, Picture after the text, or Picture behind the text. |
| **Picture** | A picture from the media library. Not shown in the layout with only text. |
| **Alternative text** | Up to 1,000 characters. Needed for a picture beside the text, unless it is only decoration. |
| **The picture is only decoration: screen readers skip it** | Tick it only for a picture that adds nothing. |
| **Buttons** | Up to two, each with a **Button text** (up to 80 characters), a **Link address** and a **Style** (Primary or Secondary). |

- A picture behind the text is only decoration, and is always darkened enough for the text to be readable: editors
  can't turn that off, and the theme's colours are checked for it. In forced colours (such as Windows high contrast)
  the picture behind the text is left out. Nothing moves.
- On a narrow screen, a picture beside the text moves under it.
- Stops publishing: more than one primary button; a picture beside the text with no alternative text.
- Suggestion: button text that doesn't say where it goes, such as "Read more".

## Buttons in a row

Two or three buttons side by side, such as "Book a visit" and "Opening hours".

| Field | Limits |
| --- | --- |
| **Buttons** (required) | 2 or 3, each with a **Button text** (up to 80 characters), a **Link address** and a **Style** (Primary or Secondary). |

- The buttons are a list, so screen readers say how many there are. They wrap onto more lines when there isn't room.
- Stops publishing: more than one primary button. Suggestion: button text that doesn't say where it goes.

## Contact details

The website's name, address, phone number and email address, from **Site settings** (*Who runs the site*), with opening hours.
Change the settings once, and every page follows.

| Field | Limits |
| --- | --- |
| **Leave out the name**, **the address**, **the phone number**, **the email address** | Tick to leave one out on this page. |
| **Opening hours** | Up to 1,000 characters, one line for each day or group of days, for example "Monday to Friday, 10:00 to 18:00". |

- The phone number and the email address are links to call and to write. A detail the settings don't have is left
  out.

## Links to social networks

Links to the website's profiles on other sites, from **Site settings** (*Profiles on other sites*), with
their icons.

| Field | Limits |
| --- | --- |
| **Colour of the icons** (required) | The colour of the text, Brand colours (where they are easy to see), or Badges in brand colours. |
| **Names of the networks** (required) | Shown next to the icons, or only for screen readers. |
| **Changes to links** | Up to 30: for a profile (its address exactly as in the settings), a **Name to show** (up to 100 characters) or an **Icon** name, such as `mastodon`, when the address doesn't say which network it is. |

- Every link is named in words, shown or only for screen readers. A brand colour that is hard to see on the
  background takes the text colour instead.
- Suggestion: brand colours that are hard to see on the website's background (choose badges to keep them all).

## Code

A snippet of code, in one language or in up to ten, which readers choose between with tabs. For guides and
documentation.

| Field | Limits |
| --- | --- |
| **Versions** (required) | 1 to 10: the same code in each language you want to show. |
| **Programming language** | Plain text, Shell session, and about 40 more, such as HTML, CSS, JavaScript, PHP, Python, SQL, JSON and YAML. Modules can add more. |
| **Name of the version** | Up to 60 characters, shown on its tab. The name of the language when this is empty. |
| **File name** | Up to 200 characters. |
| **Code** (required) | Up to 100,000 characters, shown exactly as you write it: spaces and line breaks are kept, and nothing in it ever runs. |
| **Lines to highlight** | Numbers and ranges, for example `3-5,9`. |
| **Caption** | Up to 500 characters, shown under the code for everyone. |
| **Show line numbers**, **Number of the first line** | Line numbers are never copied. |
| **Wrap long lines instead of scrolling sideways** | Otherwise a long line scrolls inside its own area, which you can reach with the keyboard. |

- The tabs work with the arrow keys, Home and End. When a reader picks a language, the other code blocks of the
  website follow; the choice stays in their browser (no cookie, nothing is sent). Without JavaScript, every version is
  on the page, after its name.
- The **Copy** button says when the code is copied. From a *Shell session*, only the commands are copied, not their
  output.
- The colours of the highlighting have enough contrast in light and dark mode, and bold and italics say the same, so
  nothing depends on colour. Highlighted lines also have a border, and screen readers say "highlighted".
- In the text version, each version is a Markdown code block, after its name.
- Stops publishing: two versions with the same name. Suggestion: a version without a language among several.

## The look of a block

Under **Look of block n**, each block can have its own look. A choice changes only that block.

| Choice | Values | Offered on |
| --- | --- | --- |
| **Style** | Named looks, for example *Rounded corners* for a picture or *Card* for a form. Modules can add more. | Image, Table (*Plain*, *Striped*, *Compact*), Quote (*Plain*, *Large*, *Card*), Code (*Plain*, *Card*), Contact form, List of pages, and module blocks |
| **Text alignment** | Start (default), Centre, End. Start and End flip in right-to-left languages. | Heading, Text, Call to action, Quote, Hero, Buttons in a row, Links to social networks |
| **Background** | None (default), Surface, Muted, Accent, in the theme's colours. | Text, Columns, Contact form, Quote, List, Accordion, Questions and answers, Hero, Contact details, Links to social networks |
| **Width** | Text width (default), Wide, Full width. | Text, Image, Columns, Gallery, Video, Table, Quote, List, Callout, Accordion, Questions and answers, Divider, Hero, Contact details, Code |
| **Space above and below** | Medium (default), None, Small, Large. | Every block |
| **Form layout**, **Form size**, **Button position** | Labels above or beside the fields; small, medium or large; button at the start, the end or full width. | Contact form |

- Text always has enough contrast: backgrounds come from the theme, and SightPress checks every theme's colours.
- Labels beside the fields go back above them when there isn't room, such as on a phone or when zoomed in.
- Centred text gets a hint, because it is harder to read over more than a few lines.

## Details in text

Text can show details that are kept in one place, such as the website's phone number. Change the setting once, and
every page that shows it follows. In a text field, choose **Insert detail** (the button after the field) and pick a
detail; or type it between double braces:

```text
Call us on {{ site.phone }}.
```

The braces and the name are replaced when the page is shown. What each detail says now is shown under the field.

| Detail | What it shows |
| --- | --- |
| `site.name`, `site.legal_name`, `site.description`, `site.email`, `site.phone`, `site.address`, `site.url` | What **Site settings** says under **Who runs the site**. |
| `year` | The year it is. |
| `page.title`, `page.updated` | The page's title, and the day it last changed. |
| `user.first_name`, `user.display_name` | The name of the person reading. Only on pages for members only. |

- **Fallback:** `{{ site.phone | "the number on our contact page" }}` shows the text in quotes while the detail is
  empty.
- **In links:** `mailto:{{ site.email }}` and `tel:{{ site.phone }}` work as link addresses.
- A detail that doesn't exist, such as `{{ site.fax }}`, is refused when you save. Publishing warns about details that
  would show nothing.
- The names of readers stay private: pages for everyone show the fallback, and names are never in the text version,
  search engines, the website's search, or anything a browser or a proxy keeps.
- Code is never changed: in a Code block, or code inside a Text block, `{{ … }}` stays as written.
- Modules can add details of their own (`$registrar->placeholders()->add()`, see the
  [module interface reference](module-interface.md)).

## For developers

A module adds a kind of block with `$registrar->blockTypes()->add(MyBlock::class)`, a class that implements
`SightPress\Module\Block\BlockType`. Names of other modules' kinds need a vendor prefix, such as `acme.event_card`.

The fields come from the block's JSON Schema (draft 2020-12). Give every field a `title` (its label) and a
`description` (its hint). Core enforces only these keywords, and refuses a schema with any other, so no rule is ever
skipped without notice: `type`, `properties`, `required`, `additionalProperties`, `enum`, `minLength`, `maxLength`,
`pattern`, `minimum`, `maximum`, `items`, `minItems`, `maxItems`, `format` and `contentMediaType: text/html` (rich
text, cleaned on save). The formats are `link`, `email`, `code` (text kept exactly as typed), `media`, `media-image`,
`media-video`, `media-audio`, `media-document`, `media-captions` and `inline`.

`inline` goes with `contentMediaType: text/html` and only with it: rich text that stays inside one line, such as a
table cell. When it is saved, core keeps emphasis, links, abbreviations, code, line breaks, `lang` and text colours,
and takes away paragraphs, lists, headings, quotes, pictures and table parts (their words stay, with a line break
where a paragraph or list item ended). The editor shows it in a smaller text area.

```json
{
  "type": "string",
  "title": "Opening times",
  "contentMediaType": "text/html",
  "format": "inline",
  "maxLength": 2000
}
```

Core's own kinds are named `heading`, `rich_text`, `image`, `gallery`, `video`, `audio`, `file_download`,
`call_to_action`, `columns`, `contact_form`, `embed`, `page_list`, `sign_language_video`, `table`, `quote`, `list`,
`callout`, `accordion`, `faq`, `divider`, `spacer`, `hero`, `button_group`, `contact_details`, `social_links` and
`code`.
