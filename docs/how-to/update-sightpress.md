# Update SightPress

This guide is for whoever looks after a SightPress installation. It shows you how to move it to a newer version of
SightPress, keeping every website, page, account, menu and setting. It covers updates up to **0.8**. An update
usually takes a few minutes, during which visitors see a page saying the website is being updated.

!!! warning "Make a copy first"

    There is no undo button for an update: the way back is the copy you make before it. Follow
    [Back up your websites](back-up-your-websites.md) first: every website's database, the `sites` folder, the
    `.env` file and the `config` folder. Without the `APP_SECRET` from `.env`, SightPress can't open the websites'
    databases. If an update goes wrong, see [Roll back an update](roll-back-an-update.md).

## Update

Type these commands in the `skeleton` folder. On a server without Docker, leave out `docker compose exec php` and
run the commands as the user the web server runs SightPress as.

1. Make a copy, as above.
2. Put every website in maintenance mode, so nobody changes anything while the update runs:

    ```sh
    docker compose exec php bin/sightpress maintenance:on
    ```

    You should see one line per website saying maintenance mode is on. Visitors now get a page saying the website is
    being updated and will be back shortly. If you are updating from 0.7 or earlier, this command doesn't exist yet:
    stop SightPress instead (`docker compose down`), and in the steps below type `docker compose run --rm php` instead
    of `docker compose exec php`.

3. Get the new skeleton and the new version of SightPress:

    ```sh
    git pull
    docker compose exec php composer update
    ```

    If Git says that your changes to `config/tenant.php` or another file would be overwritten, see
    [New settings in 0.3](#new-settings-in-03) and copy the new parts in by hand.

4. See what the update will do, without changing anything:

    ```sh
    docker compose exec php bin/sightpress upgrade --dry-run
    ```

    You should see one line per website with the database migrations it needs and the other steps, or
    "Everything is up to date".

5. Update every website:

    ```sh
    docker compose exec php bin/sightpress upgrade --yes
    ```

    `--yes` says you made the copy. You should see a line for each step and each website, how long each website
    took, and at the end "Upgraded 2 sites to SightPress 0.8.0." (with your numbers). Each website leaves maintenance
    mode as soon as it is done. Running `upgrade` again changes nothing.

6. If you stopped SightPress in step 2, start it again with `docker compose up -d`.
7. Check: open each website, sign in, and look at a few pages, people and menus.

### What `upgrade` does

In this order, and only where something changed: it checks PHP, its extensions and `system:check`; upgrades the list
of websites (`config/sites.php`) to the new format; then, for each website, runs its database migrations, gives its
roles the permissions the new version adds, rebuilds its search index if the index changed, and clears its page cache;
then it publishes the themes' files, records the new version in each website's database and audit log, and ends
maintenance mode. The [command-line reference](../reference/command-line.md#update-sightpress) lists its options.

You can still run the steps one by one, as before 0.8: `site:registry:upgrade`, `site:migrate --all`,
`theme:publish-assets`, `site:search:reindex <site>` and `site:cache:clear <site>`.

### If a website fails

`upgrade` goes on with the other websites, and the one that failed **stays in maintenance mode**, so nobody uses it
half updated. The message says which step failed and why. Fix the problem and run `upgrade --yes` again: it finishes
that website and leaves the others alone. If you can't fix it, [roll back the update](roll-back-an-update.md).

If `upgrade` stops before changing anything because `system:check` found a problem, fix it first. When the problem is
only that the command line's PHP settings (such as upload limits) differ from the web server's, add `--skip-check`.

## What changes for your websites

- **Site search** and **Analytics** are **on** for every website after the update. Turn them off on the
  [Features](turn-features-on-or-off.md) screen if you don't want them.
- The **AI assistant** is **off**. Nothing is sent to any AI service until an admin sets it up; see
  [Use the AI assistant](use-the-ai-assistant.md).
- **Sign-up** is off and every website is still readable by everyone, as before.
- The *Privacy notice* starter page of websites made before the update doesn't describe analytics. Add a section
  about it yourself; [See who visits your website](see-who-visits-your-website.md) explains what is counted.

## New settings in 0.3

- `.env` has a block of **upload limits** (`UPLOAD_MAX_SIZE`, `INPUT_MAX_SIZE` and others). Copy the block from
  `.env.example`; without it, the recommended values are used. See [Fix upload size limits](fix-upload-size-limits.md).
- `config/tenant.php` has two new sections: `modules`, which sets the features of every website (see
  [Turn features on or off](turn-features-on-or-off.md#for-whoever-runs-the-installation)), and `uploads`, which
  tells SightPress the web server's limit.
- `docker-compose.yml` has a **scheduler** service, which publishes scheduled pages and keeps the analytics up to
  date. It runs `bin/sightpress schedule:run` once a minute. On a server without Docker, add this line to the
  crontab of the user that runs SightPress (`crontab -e`), with the path of your project:

    ```text
    * * * * * cd /var/www/my-site && php bin/sightpress schedule:run --no-interaction >> var/log/schedule.log 2>&1
    ```

    Run it in one place only per installation.

## New in 0.4

Follow the same steps. Step 4 is needed for this update. After it:

- **The look of your websites stays the same.** The default theme now comes as its own package, which Composer
  installs. `composer update` also publishes the theme files and previews.
- **Your files stay where they are.** Nothing moves to the cloud unless you [set it up](keep-files-in-the-cloud.md).
- A **published page with a video without captions, or a recording without a transcript, stays published**, but the
  publish check asks for them the next time it is published. See
  [Add captions and transcripts](add-captions-and-transcripts.md).

`config/tenant.php` has new optional sections. Copy them from the new skeleton if Git can't merge them:

- `themes`: which installed themes websites may use, and the theme of new websites.
- `media.limits`: every website's upload limits and the most a website may set.
- `uploads.temp_path` and `uploads.max_chunked_bytes`: where large files wait while their parts arrive, and the largest
  file that can be sent in parts.

## New in 0.5

Follow the same steps, including updating the websites' databases (`site:migrate --all`). After it:

- **Nothing changes for your websites until you choose to.** Text messages are off, so nobody is asked for a mobile
  number and the sign-in page still says "Email address". Two-step confirmation is off. No email or domain policy
  applies. Custom roles, text messages and two-step confirmation are there to set up when you want them: see
  [Create a custom role](create-a-custom-role.md), [Set up text messages](set-up-text-messages.md) and
  [Confirm important changes](confirm-important-changes.md).
- **Modules you install from now on start off** on the websites that already exist; an admin turns them on. See
  [Add a module](add-a-module.md).

`config/tenant.php` has new optional settings. Copy them from the new skeleton if Git can't merge them, or leave them
out to keep the defaults. Each one is described in the [tenant configuration reference](../reference/tenant-config.md):

- `domain_policy`, `email_policy` and `domain_registration`: keep websites and accounts to your organisation's domains
  (see [Keep websites to your organisation](keep-websites-to-your-organisation.md));
- `sms`: a text message provider every website may use, the monthly budget and the limits;
- `two_step`: whether websites may, must or must not ask for a code before important changes.

`.env.example` names `SMS_API_KEY` and `ASSISTANT_API_KEY`, for the keys of providers you set in `config/tenant.php`.

### For module authors

Modules need `sightpress/module-interface` `^0.5`. The events a module listens to moved from core into the contract,
under `SightPress\Module\Event` (for example `SightPress\Module\Event\PageTransitioned`), and values that were enums
are strings there. Change the `use` lines of your subscribers and remove any dependency on `sightpress/core` outside
`require-dev`. The [module interface reference](../reference/module-interface.md) lists every event with its fields.

## New in 0.6

Follow the same steps, including updating the websites' databases (`site:migrate --all`): it adds the tables for
sign-ins, consent, deleted accounts and data downloads. After it:

- **Everyone is signed out once.** Sign-ins used to be files on the web server; they are now kept in each website's
  database, so a website behind several web servers keeps people signed in whichever server answers. People sign in
  again as usual, and nothing else is lost. To keep the files, or to use Redis, see
  [Choose where sign-ins are kept](choose-where-sign-ins-are-kept.md).
- **Personal data is deleted once it is older than the website keeps it**, once a day: old audit log entries,
  accounts never confirmed, old invitations and codes, and the record of text messages sent. Nothing younger than the
  suggested times is deleted. See [Choose how long data is kept](choose-how-long-data-is-kept.md).
- **The dashboard says the Privacy Policy needs a review.** Your Privacy page doesn't change by itself: SightPress
  writes a new text from what the website keeps, and you compare it and use it, or say the page is right. See
  [Review your privacy policy](review-your-privacy-policy.md).
- **People can download their data and delete their account** from *My account*. See
  [Download your data](download-your-data.md), [Delete your account](delete-your-account.md) and
  [Answer a data request](answer-a-data-request.md).
- **Visitors who only read get no cookie**, also on pages with a contact form, and forms that ask for personal data say
  what it is used for, with a link to the Privacy Policy.
- **Text messages come from Twilio only.** If a website or `config/tenant.php` still names Vonage, set up Twilio
  before you update: see [Set up text messages](set-up-text-messages.md).
- **Thirteen new kinds of block**: Quote, List, Callout, Accordion, Questions and answers, Divider, Space, Hero, Buttons
  in a row, Contact details, Links to social networks, Code and Table, and details such as the phone number that fill
  themselves in. Existing pages don't change. See the [blocks reference](../reference/blocks.md).
- **Dates and numbers follow the language**: the page's language on the website, your own admin language in the admin
  and in emails. Prices always show their own currency.
- **A website in one language shows nothing about languages**: no language list on its pages, no translation screens.
  Addresses of a language you removed now lead to the same page in the website's language.
- **People choose a region, not just a language.** People who had chosen Spanish now have **Spanish of Spain**, with
  the same texts. Websites written in Spanish keep their language and their addresses.
- **New languages and regions**: American, Canadian, Australian, New Zealand and Irish English, Brazilian
  Portuguese, the Spanish of Latin America, Mexico, Argentina and the United States, and French, German and Italian
  with their regions. Each was reviewed by a fluent speaker. See [Translate SightPress](translate-sightpress.md).

`config/tenant.php` has new optional settings: `session.store`, `privacy` (how long data is kept, and the waiting time
before an account is deleted) and `admin.draft_languages` (for reviewers). `.env.example` names `SESSION_STORE` and
`SESSION_REDIS_DSN`. Also add `PRIVACY_ERASURE_KEY` to `.env` (at least 32 random characters) and keep it with your
backups' keys: after
restoring a backup, run `bin/sightpress site:privacy:reapply-erasures <site>` for each website, so accounts deleted
since the backup are deleted again. See the [tenant configuration reference](../reference/tenant-config.md).

### For module authors

Modules made for 0.5 keep working: `sightpress/module-interface` 0.6 only adds. To take part in the new features,
require `sightpress/module-interface:^0.6` and see the [module interface reference](../reference/module-interface.md):

- **Personal data:** a module that keeps data about people registers a `PersonalDataProvider` with
  `$registrar->privacy()->addProvider()`, so *Download your data*, *Delete your account*, the retention purge and the
  Privacy Policy include it. Cookies, third parties and what needs consent are declared there too.
- **Details in text:** `$registrar->placeholders()->add()` adds details editors can put in text.
- **Code languages:** `$registrar->blockTypes()->addCodeLanguage()` adds a language to the Code block.
- **Dates, numbers and money:** `LocaleFormats`, `MoneyFormatter` and `SiteLanguages` from the site's container format
  them, and hide language choices, exactly as core does.

Translations are now one file per language and one per region (see the
[translations reference](../reference/translations.md)). Your module keeps working as it is. To take part, rename
`acme.en-GB.xlf` to `acme.en.xlf`, `acme.pt-PT.xlf` to `acme.pt.xlf` and so on, change each `trgLang` to match, add an
empty `acme.en-GB.xlf` and `acme.pt-PT.xlf`, and run `vendor/bin/sightpress-translations translations:check`.

## New in 0.7

Follow the same steps, including updating the websites' databases (`site:migrate --all`): it adds the tables of the
page cache and of the rate limits, and rebuilds the search indexes so search stays quick on large websites. On a large
website this takes a little while. You don't need to run `site:search:reindex` for this update. After it:

- **Pages are faster.** Public pages are kept ready after their first visit, and made again the moment anything they
  show changes. Nobody has to clear anything. Admins see this under **Site settings → Performance**. See
  [Clear the page cache](clear-the-page-cache.md) and the [performance guide](../reference/performance.md).
- **A module's pages are made fresh on every visit**, as before, until the module says they may be kept. Modules made
  for 0.6 keep working.
- **Counts of sign-in tries, codes and forms start from zero once.** They are now kept where the page cache is
  (`cache.store`, by default the same place as sign-ins), so every web server shares them. Nobody is signed out.
- **Text messages stop for the day** when a website has sent 200 message parts (the new daily cap), and its admins
  get an email. Change it with `sms.daily_cap` in `config/tenant.php`.
- **Pages can be written as one document**, in Markdown, HTML or text only, besides the block view. The three editors
  are on; an admin turns them off in the **Page editors** section of **Site settings**. See
  [Turn page editors on or off](turn-page-editors-on-or-off.md).
- **Pictures are sent at the right size for each screen**, and the admin's page list shows one level of pages at a
  time. Nothing to set up.
- **`composer update` may refuse a package version with a known security problem.** The skeleton now includes
  `roave/security-advisories`, so Composer won't install it. Wait for a fixed version, or update the package that
  needs it. `composer audit` lists the advisories.

`config/tenant.php` has new optional settings. Copy them from the new skeleton if Git can't merge them, or leave them
out to keep the defaults. Each one is described in the [tenant configuration reference](../reference/tenant-config.md):

- `cache`: whether the page cache is on, where the caches and the rate limits are kept (`files` for one web server,
  `database` or `redis` for several), how long a page is kept at most, and how long a CDN may keep it;
- `trusted_proxies`: the load balancers, CDNs and other proxies in front of SightPress;
- `sms.daily_cap`: the text message parts a website may send each day.

`.env.example` names `CACHE_REDIS_DSN`, for a Redis server of the cache's own.

!!! warning "Behind a proxy or a load balancer"

    If a load balancer, a CDN or another web server in front of SightPress ends HTTPS, list it in `trusted_proxies`.
    SightPress now believes the headers that say a visitor used HTTPS only from the proxies listed there. Without it,
    links and cookies are made for `http://`, and every visitor seems to come from the proxy. After the update, run
    `bin/sightpress system:check`: its *Proxies* line says which proxies are trusted, and it warns about one that
    seems to be missing. See [What operators must do](../security/operators.md#name-your-proxies).

With more than one web server, choose `database` or `redis` for `cache.store` (not `files`), and give every server the
same `APP_SECRET`, so all of them share the page cache and the rate limits. The *Rate limits* line of
`system:check` says where they are counted.

If your web server is not the skeleton's nginx, let it compress text and keep versioned files for a year: the
[performance guide](../reference/performance.md#php-opcache-and-workers) says what to set.

### 0.7.1

If you already updated to 0.7.0, update to 0.7.1 the same way and run `site:migrate --all` again. Websites that were
made before 0.7.0 never gave their admins the new permission for **Site settings → Performance**, so admins couldn't
open it and didn't see it in the menu. From 0.7.1, `site:migrate` gives every website the permissions a new version
adds, even when there were no tables to update, and says which ones it added. Permissions an admin took away from a
role stay away.

### 0.7.2

Core 0.7.2 and skeleton 0.7.1 are security hardening found in our own review. Update the usual way; there is nothing
else to run.

- `system:check` warns when `APP_DEBUG` is on in production, or when `APP_SECRET` is easy to guess (for example one
  character repeated). The warning doesn't fail the check, and the secret is never printed. If you see it, turn
  debug mode off or make a new random secret, and give every web server the same one.
- Only the theme files SightPress serves are published: CSS, JavaScript, SVG, PNG, JPEG, WebP, icons and WOFF2
  fonts, and no hidden files. The skeleton's nginx sends those with the same headers as core does. If a theme of
  yours used another file type, such as GIF or TTF, convert it to one of these.
- Rate limits and phone number hashes refuse to work without a key, instead of using a fixed one.
- The AI assistant's help answers point to the documentation of this release.

### For module authors

Modules made for 0.6 keep working: `sightpress/module-interface` 0.7 only adds. To let the page cache keep a module's
public pages, require `sightpress/module-interface:^0.7`, mark the route `cacheable: true`, tag what each page shows
with `CacheTags` and purge the tags with `PageCachePurger` when the module's content changes. `ReadCache` keeps a
module's settings and lookups. See
[Keep a module's pages in the page cache](../reference/module-interface.md#keep-a-modules-pages-in-the-page-cache).

Ask for the HTTP client from the site's container to call another server, and declare every host the module calls:
SightPress refuses a request to a host no feature declares, or to a private address. Log through the logger SightPress
gives you: names, email addresses and phone numbers are hidden in the log for you.

### For theme authors

Write the pictures of your own templates, such as the logo, with `image_attributes()`, so they get the right size,
`width` and `height`, and load at the right moment. Give every `<script src>` `defer` or `type="module"`:
`theme:validate` now refuses a template with a script that holds up the page. See
[the performance guide](../reference/performance.md#for-theme-authors).

## New in 0.8

Follow the steps above. If you are updating from 0.7 or earlier, stop SightPress in step 2 instead of using
`maintenance:on`, which comes with 0.8. After it:

- **One command updates every website**: `bin/sightpress upgrade`. See [Update](#update).
- **Maintenance mode**: `bin/sightpress maintenance:on` and `maintenance:off` show visitors a page saying the website is
  being updated, with a message of yours if you add `--message`. Search engines are told to come back later, so the
  website keeps its place in search results.
- **The search index of every website is rebuilt once**, by the first `upgrade`, because each index now records its
  format. On a large website this takes a little while.

## If something goes wrong

**A website shows "is being updated" long after the update**
:   `upgrade` failed for it, so it stayed in maintenance mode. Run `upgrade --yes` again and read the message it
    prints for that website. Once the problem is fixed, `upgrade` ends maintenance mode by itself. To open a website
    anyway, type `bin/sightpress maintenance:off --site=<site>`.

**A website shows an error page after the update**
:   Its database tables are older than the code. Run `upgrade --yes` again (step 5) and read the message it prints.

**Admins can't open Site settings → Performance, or it isn't in the menu**
:   The website was made before 0.7.0. Update to 0.7.1 or later and run `site:migrate --all` again: see
    [0.7.1](#071).

**An error says `config/sites.php` uses an older format version**
:   Run `upgrade --yes` (step 5), or only `site:registry:upgrade`.

**`composer update` fails**
:   Check that you are in the `skeleton` folder and that SightPress is stopped, then try again. Your websites are
    not changed until step 5. If the message names `roave/security-advisories`, a package version Composer wanted
    to install has a known security problem: see [New in 0.7](#new-in-07).

**Links start with `http://` instead of `https://`, or everyone shares one limit on sign-in tries**
:   SightPress doesn't know the proxy in front of it. List the proxy in `trusted_proxies`: see [New in 0.7](#new-in-07).

**Search finds nothing**
:   Pages are added to the search index when they are published or changed. Run
    `bin/sightpress site:search:reindex <site>` to add the pages that were already there.
