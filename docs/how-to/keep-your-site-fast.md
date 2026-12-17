# Keep your website fast

**For:** everyone who writes pages. **You need:** nothing. There is nothing to set up.

SightPress makes fast pages by itself:

- it keeps pages ready for visitors;
- it sends each picture at the right size for the screen;
- it loads the pictures further down a page only when a reader gets near them.

A few habits when you write pages keep them fast, especially for people on a phone or a slow connection.

## Pictures

**Upload the picture you have, at full size.** SightPress makes smaller copies of every picture you upload, from 320
to 1,920 pixels wide. Each reader's browser takes the smallest copy that is sharp on their screen. You never need to
make the picture smaller yourself. For a picture across the whole width of a page, upload one at least 1,920 pixels
wide, so that it is sharp on large screens too.

**Your description (alt text) stays the same.** Every copy of a picture uses the description you wrote. People who
use a screen reader hear the same thing, whatever size their browser takes. Describe the picture as you always would:
nothing about speed changes it.

**Put the main picture near the top.** The first picture of a page, if it is in one of the first four blocks, loads
first, before everything else on the page. Readers then see it straight away. Pictures further down load only when the
reader scrolls near them. So:

- start a page with one large picture (or a hero block with a picture) rather than a gallery. In a gallery, only the
  first picture loads first, and the others wait;
- don't put a picture you don't need at the very top, such as a small icon above the main picture.

**Pictures never make the page jump.** SightPress tells the browser the size of each picture before it arrives. The
text keeps its place while pictures load. This matters to people who zoom in or use a screen magnifier: if a page
jumps, they lose their place.

## How many blocks

A page can hold as many blocks as you need, and the page editor stays usable with 200 of them. But a long page is
slow to read as well as slow to load, especially on a phone:

- if a page has several separate topics, give each its own page and link them with a page list block;
- use questions and answers, or parts that open and close, for details only some readers need.

## Videos and recordings

- **Uploaded videos and recordings** load only a few details, such as their length, until the reader presses play.
  Add captions and transcripts as usual (see [Add captions and transcripts](add-captions-and-transcripts.md)). They
  don't slow the page down.
- **Videos and maps from another website** (YouTube, Vimeo, OpenStreetMap) load nothing from that website until the
  reader asks for them. So they don't slow the page down, and nothing is shared with that website before the reader
  chooses.
- For a long video, putting it on another website is often better than uploading it. That website sends it in the
  best quality for each reader's connection.

## Changes show at once

When you publish or change a page, everyone sees the new version straight away. SightPress makes the kept pages again
at once, so you don't need to clear anything. See [Clear the page cache](clear-the-page-cache.md) for the rare
exception.

## Check a page's speed

Anyone can check a public page, without signing in. Use the free Lighthouse tool built into Google Chrome and
Microsoft Edge:

1. Open the page in Chrome or Edge, in a private (incognito) window, so you are not signed in.
2. Open the developer tools (press F12), then choose the **Lighthouse** tab.
3. Choose **Analyze page load**.
4. After a few seconds you should see four scores out of 100. SightPress's own pages score 90 or more for
   performance, and 100 for accessibility. A lower performance score usually names a picture, or a video from another
   website. The advice above shows what to change.
