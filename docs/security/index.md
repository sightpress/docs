# Security

**For:** whoever runs the server, module and theme authors, and security researchers. **You need:** nothing: nobody
needs to sign in to read this section.

This section explains how SightPress keeps websites and the people who use them safe. It says what SightPress does for
you, and what you must do yourself. It is for:

- **operators**: whoever installs SightPress on a server and looks after it;
- **module and theme authors**: what SightPress checks for you, and what stays your job;
- **security researchers and testers**: what is in scope, and how to tell us about a problem.

If you write pages or run a website in the admin panel, start with the plain guides instead:
[Keep your website secure](../how-to/keep-your-site-secure.md) and
[Report a security problem](../how-to/report-a-security-problem.md).

The pages in this section:

- this page: the security model, in plain words;
- [What operators must do](operators.md): HTTPS, the secret keys, updates, backups and proxies;
- [Report a vulnerability](report-a-vulnerability.md): how, and what happens next;
- [Supported versions and fixes](supported-versions.md): which versions get security fixes, and how fixes are
  released and announced;
- [Scope for security testing](scope.md): what anyone who tests SightPress may test, and how.

## What SightPress protects

| What | What it is | What we stop |
| --- | --- | --- |
| Accounts | People, their roles, passwords, mobile numbers and two-step settings | Someone taking over an account, or signing in as someone else |
| Sign-ins | The records that keep people signed in | Someone using another person's sign-in, or staying signed in after being signed out |
| Personal data | Contact messages, consent records, text message records, analytics, the audit log, data downloads | Personal data reaching the wrong person or the wrong website, or kept after an account is deleted |
| Separate websites | One installation runs many websites, each with its own database, files and settings | One website's data or admin panel reached from another website |
| Content | Pages, older versions, drafts, scheduled and members-only pages | A draft or a members-only page shown to the public; text that runs as code in visitors' browsers |
| Files | Uploads, captions, transcripts, theme files, logos and icons | A file that runs as code on the website's address; reading files outside the website's own storage |
| Secret keys | `APP_SECRET`, `PRIVACY_ERASURE_KEY`, the keys of storage, text message and AI services | Forged codes, forms or file links; someone else using the website's paid services |

## Who can do what

SightPress trusts each kind of person or service only with what it needs.

| Who | What they can reach | Trusted with |
| --- | --- | --- |
| A visitor | Public pages, search, the contact form, the sign-in and sign-up pages | Nothing |
| Contributor, editor, admin | The admin panel, as far as their [role](../reference/roles-and-permissions.md) allows | Their own work (contributor), the content (editor), one website (admin) |
| The operator | The command line tool, the configuration files and the server | The whole installation |
| A module | Code that runs inside SightPress, through the module contract | As much as SightPress itself: install only modules you trust |
| A theme | Page layouts, styles, pictures and colour tokens | How pages look; a theme has no PHP code |
| An AI service | The text the assistant sends it | That text only; its answers are treated as untrusted |
| A text message service | Mobile numbers and the text of messages | Those numbers; what it sends back is checked first |

## Where the boundaries are

1. **Each request belongs to one website.** SightPress finds the website from the web address that was asked for. An
   address it doesn't know gets "not found". Every website has its own database, storage and sign-ins.
2. **Websites on one installation stay apart.** Signed values, such as the links to files and the contact form's
   token, include the website they were made for, and work for no other.
3. **Modules use the contract only.** The module contract is the agreed set of ways a module can plug into
   SightPress. Through it, a module adds routes (web addresses it answers), blocks, tables and listeners. SightPress
   checks each route's permission itself, and a module that is off answers "not found". A module that fails to load
   is skipped, and the websites keep working. A module only gets the services it may use. That guards against
   mistakes, but not against a module written to do harm: a module is trusted code.
4. **Themes are checked before use.** A theme can't load anything from another server, and SightPress hands it
   text that is already made safe.
5. **Files leave through signed links.** Files that aren't public are only sent with a link that is signed for that
   file and that website, and that stops working after a while.
6. **Requests to other servers go through one guarded door.** SightPress only calls servers that a feature of the
   website has declared. A module's server must be on the public internet. Only the operator's own services, such as
   storage, may be on a private network.

## What is on for every website

You don't need to set any of these up:

- **Strict browser rules on every page.** Each page tells the browser what it may load, and that it must not be
  shown inside another website. Over HTTPS, it also tells the browser to keep using HTTPS.
- **Visitors who only read get no cookie.** Signed-in people get a cookie that scripts can't read, which is renewed
  when they sign in and removed when they sign out.
- **Forms only work on their own website**, and only for a while after they were opened.
- **Codes, never links.** Every email and text message that checks an address or a number has a
  [6-digit code](../how-to/codes-we-send-you.md) to type on the website, so a fake message with a link is easy to
  spot.
- **Limits on guessing.** Too many tries at a password or a code, and too many forms or text messages, are refused
  for a while. A code stops working after five wrong tries. From 0.7, tries are counted per account and per internet
  address, and every web server shares the counts. So an attacker gets nowhere by trying one account from many
  addresses, or many accounts from one address. A website also stops sending text messages for the day once it
  reaches a daily limit.
- **Text is cleaned before it is shown.** Rich text is cleaned when it is saved, everything else is escaped when a
  page is made, and a page is only shown to the people allowed to see it.
- **Uploads are checked by what they contain**, not by their name. Pictures are drawn again, and files that could
  run in a browser are refused or sent as downloads.
- **No third parties by default.** The default theme and the admin panel load nothing from other servers.
- **No personal data in errors.** Error pages in production never show technical details, and the log hides email
  addresses, phone numbers, internet addresses and names.
- **Important changes can need a second step.** Admins can ask for a code by text message before important changes:
  see [Confirm important changes](../how-to/confirm-important-changes.md).

## How SightPress is checked

- **Every change is checked before it is added to SightPress.** Automatic checks look for packages with a known
  security problem. They also look for places where something a visitor typed could reach a page, a database query, a
  file path or a request to another server.
- **The code is reviewed area by area**: websites and how they stay apart; sign-in and accounts; who may do what;
  content; files and uploads; themes and modules; the assistant, text messages, search, analytics, the contact form
  and email; privacy tools; and what the operator sets up.
- **Attacks are tested again and again.** Tests send what an attacker would send (to uploads, to the sign-in page, to
  the page cache, to the assistant and to requests to other servers) on every change, and for longer every week.
- **Every problem found gets a test** that fails before the fix and passes after it, so it can't come back.

Problems found in a version that was already released are kept private until a fixed release is out: see
[Supported versions and fixes](supported-versions.md).

## What is outside SightPress

SightPress can't protect what it doesn't control:

- **The server, HTTPS, DNS and cloud accounts** are the operator's. [What operators must do](operators.md) says what
  that means.
- **Modules and themes from other people.** SightPress checks what the contract lets a module or a theme do, not what
  a particular module or theme does with it. Install only modules and themes you trust, as you would any software.

## For module and theme authors

SightPress does this for you:

- checks the permission of every route that has one, and answers "not found" for the routes of a module that is off;
- escapes text in page layouts, and gives you helpers that return HTML that is already safe;
- sends your requests to other servers through its guarded client, to the hosts you declared, on ports 80 and 443,
  without following redirects;
- hides personal data in everything written to the log.

Your module runs with the same access as SightPress. Operators install it only if they trust you, so keep it worth
that trust. These stay your job:

- give every route that isn't meant for everyone a permission, and check that a person may act on the item they
  asked for, not only that they may use the route;
- never print text from a request without escaping it;
- use the HTTP client SightPress gives you, and never make your own connections;
- never put a person's name or details into an error message: put them in the log message's context, where they are
  hidden;
- declare every service you send personal data to.

The [module interface reference](../reference/module-interface.md), the
[theme contract](../reference/theme-contract.md) and the tutorials [Create a module](../tutorials/create-a-module.md)
and [Create a theme](../tutorials/create-a-theme.md) show how. Developers can read the full threat model in core's
[decision record 0094](https://github.com/sightpress/core/blob/main/docs/adr/0094-threat-model-and-security-review-map.md).
