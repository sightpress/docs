# Tenant configuration reference

**For:** whoever runs the server. **You need:** access to the server's command line, to edit the project's files and
its `.env` file.

`config/tenant.php` holds the settings for **every website** of a SightPress installation. (A *tenant* is one of the
websites an installation runs.) It returns a PHP array.
Every key is optional: a missing key gets the default shown here. SightPress checks the file each time it starts, and
a value it can't use stops it with a message that names the key and says what it should be.

Keys and passwords never go in this file. They come from environment variables (in the `skeleton` folder, from
`.env`), which are listed at the end.

## Where things are

| Key | Default | What it is |
| --- | --- | --- |
| `registry.path` | `config/sites.php` | The site registry: every website, its domains and its database. Only `bin/sightpress site:*` commands write it. |
| `sites_dir` | `sites` | Where websites keep their files, when they are stored locally. |
| `cache_dir` | `var/cache/<APP_ENV>` | The cache. `bin/sightpress cache:clear` empties it. |
| `log.path` | `var/log/<APP_ENV>.log` | The log file. A stream such as `php://stderr` also works. |
| `log.level` | `notice` | The least important messages that are written: `debug`, `info`, `notice`, `warning`, `error` … |
| `session.store` | `database` | Where sign-ins (sessions) are kept: `database` (each website's own database, shared by every web server), `redis` (a Redis server, set with `SESSION_REDIS_DSN`), `files` (in `session.path`, one web server only) or the name of a PHP class implementing `SightPress\Core\Http\Session\SessionStore`. Changing it signs everyone out once. See [Choose where sign-ins are kept](../how-to/choose-where-sign-ins-are-kept.md). |
| `session.path` | `var/sessions` | The folder for sign-ins when `session.store` is `files`. |
| `session.idle_timeout` | `7200` | Seconds without a request after which someone is signed out (at least 60). |

## Page and read caches

| Key | Default | What it is |
| --- | --- | --- |
| `cache.enabled` | `true` | The page cache: public pages kept ready after their first visit and updated the moment anything they show changes. The read cache (settings, menus, permissions) is always on. |
| `cache.store` | the same as `session.store` (`database` when that is a class of your own) | Where both caches, and from 0.7 the rate limits (how many sign-in tries, codes and forms each visitor has left), are kept: `files` (on this web server only), `database` (pages in files on each server, what changed in each website's database, so every server sees a change) or `redis` (a Redis server, set with `CACHE_REDIS_DSN` or else `SESSION_REDIS_DSN`; needs PHP's redis extension). With more than one web server, choose `database` or `redis`, and give every server the same `APP_SECRET`, so the rate limits are shared. |
| `cache.ttl` | `3600` | Seconds a page is kept at most, 60 to 45,000. Pages are also made again at once whenever they change. |
| `cache.shared_max_age` | `0` | Seconds a CDN in front of the websites may keep a page, 0 (none) to 3,600. |

See the [performance guide](performance.md) and [Clear the page cache](../how-to/clear-the-page-cache.md).

## Proxies

| Key | Default | What it is |
| --- | --- | --- |
| `trusted_proxies` | `[]` | From 0.7. The load balancers, reverse proxies and CDNs in front of SightPress, as IP addresses or ranges, for example `['10.0.0.0/8', '2001:db8::/32']`. Only from these does SightPress believe `Forwarded` or `X-Forwarded-For`, `-Proto` and `-Host`, so each visitor's own address counts for rate limits and analytics, and HTTPS ended at the proxy still gives `https://` links. `bin/sightpress system:check` warns when requests came through a proxy on a private or local address that isn't listed. |

See [What operators must do](../security/operators.md#name-your-proxies).

## Language, time and email

| Key | Default | What it is |
| --- | --- | --- |
| `admin.default_locale` | `en-GB` | The language of the admin panel when nobody chose one. |
| `admin.draft_languages` | `false` | Also offer the interface languages and regions nobody has reviewed yet, for reviewers. Never on a live website. See the [translations reference](translations.md). |
| `timezone` | `UTC` | The time zone of new websites, as a name such as `Europe/London`. |
| `mail.from` | `no-reply@localhost` | The address emails come from. |
| `mail.from_name` | `SightPress` | The name emails come from. |

## Features and themes

| Key | Default | What it is |
| --- | --- | --- |
| `modules.defaults` | `[]` | Which optional features (modules) new websites start with, for example `['analytics' => false]`. Websites that already exist keep their choice. |
| `modules.locked` | `[]` | Features turned on (`true`) or off (`false`) for every website; admins see "Set by your organisation". An unknown id stops SightPress. |
| `themes.allowed` | `null` | The theme ids websites may use; `null` means every installed theme. |
| `themes.default` | `default` | The theme of new websites. It must be allowed. |

See [Turn features on or off](../how-to/turn-features-on-or-off.md), [Add a module](../how-to/add-a-module.md) and
[Install and change a theme](../how-to/install-and-change-a-theme.md).

## Files and uploads

| Key | Default | What it is |
| --- | --- | --- |
| `uploads.proxy_body_limit` | none | The web server's request size limit, which PHP can't read. `bin/sightpress system:check` compares it with the other limits. |
| `uploads.temp_path` | `var/uploads` | Where large files wait while their parts arrive. Never under `public/`; several web servers must share it. |
| `uploads.max_chunked_bytes` | `5G` | The largest file that can be sent in parts. |
| `media.limits` | `[]` | The largest file of each kind for every website, for example `['image' => '20M']`, and under `max` the most a website's own limit can be. |

See [Choose upload limits](../how-to/choose-upload-limits.md) and [Upload large files](../how-to/upload-large-files.md).

## Your organisation's domains

| Key | Default | What it is |
| --- | --- | --- |
| `domain_policy` | `any` | `['subdomain_of' => 'example.org']`: websites must use that domain or a name under it. |
| `email_policy` | `any` | `['domains' => ['example.org']]`: only addresses at exactly these domains can be invited, sign up or change to a new address. |
| `domain_registration` | `off` | On members-only websites, people at these domains may make their own account even when sign-up is off: `'on'` (the domains of `email_policy`) or `['domains' => [...]]`. Each website can turn it off. |

Making a policy stricter removes nothing: `bin/sightpress system:check` lists what is outside it. See
[Keep websites to your organisation](../how-to/keep-websites-to-your-organisation.md).

## AI assistant

| Key | Default | What it is |
| --- | --- | --- |
| `assistant.provider` | none | A provider every website may use without a key of its own. Its key is `ASSISTANT_API_KEY`. |
| `assistant.model` | none | The model of that provider. |
| `assistant.base_url` | none | The address of a provider with a custom endpoint. |
| `assistant.site_keys` | `true` | Whether a website's admins may enter a key of their own. |
| `assistant.allow_private_hosts` | `false` | Allow a provider on a private or local network address, such as a model server in the office. |
| `assistant.monthly_budget` | `0` | Tokens a website may use each month; `0` means no limit. |

See [Use the AI assistant](../how-to/use-the-ai-assistant.md).

## Text messages

| Key | Default | What it is |
| --- | --- | --- |
| `sms.provider` | none | A text message provider every website may use: `twilio`, or a module's. Its key is `SMS_API_KEY`. |
| `sms.account` | none | That provider's account or key id. |
| `sms.sender` | none | Who messages come from: a number such as `+447700900123`, or a name of 3 to 11 letters and digits. |
| `sms.region` | none | The provider's region, for providers that have regions. |
| `sms.site_providers` | `false` | Whether a website's admins may set up a provider of their own. |
| `sms.require_for_existing` | `false` | Whether people who already have an account must add a mobile number at their next sign-in, instead of being allowed to skip it. |
| `sms.monthly_budget` | `1000` | Message parts a website may send each month; `0` means no limit. |
| `sms.daily_cap` | `200` | From 0.7. Message parts a website may send each day (UTC); `0` means no daily cap. Once a website reaches it, nothing more is sent until midnight UTC and the admins who may manage text messages get an email. A website with its own provider can have its own, with `site:sms:set … --daily-cap=`. |
| `sms.reserved_for_codes` | `50` | The part of the budget only security codes may use, so a used-up budget never locks people out. Must be smaller than the budget. |
| `sms.countries` | the region of each website's main language | The countries numbers may be in, as two-letter codes such as `['GB', 'IE']`. |
| `sms.limits` | see below | How many codes or messages per hour, per number (`per_number`, 3), per device (`per_client`, 10), per account (`per_account`, 5) and per website (`per_site`, 100), and number checks per day (`lookups_per_day`, 100). |
| `two_step` | `optional` | Two-step confirmation: `optional` (each website's admins choose), `required` (every website with text messages asks for a code before important changes) or `off` (no website can, and the setting is hidden). |

See [Set up text messages](../how-to/set-up-text-messages.md) and
[Confirm important changes](../how-to/confirm-important-changes.md).

## Privacy

| Key | Default | What it is |
| --- | --- | --- |
| `privacy.retention` | `[]` | How long each kind of personal data is kept: a number for another default, or `['default' => 24, 'min' => 12, 'max' => 84]` for what admins may choose too. Kinds: `audit_months`, `unverified_days`, `invitation_days`, `code_days`, `sms_days`, `assistant_months`. |
| `privacy.erasure_grace_days` | `7` | Days before a deleted account is erased (0 to 30). |

See [Choose how long data is kept](../how-to/choose-how-long-data-is-kept.md) and
[Privacy and GDPR for operators](../privacy/for-operators.md).

## Environment variables

| Variable | What it is |
| --- | --- |
| `APP_ENV` | `production`, `staging`, `test` or `dev`. |
| `APP_SECRET` | The secret that encrypts database addresses and keys. Keep it safe: without it they can't be read. |
| `APP_DEBUG` | Show error details. Never in production. |
| `MAILER_DSN` | How emails are sent, for example `smtp://mail.example.org:25`. Without it no email is sent. |
| `ASSISTANT_API_KEY` | The key of `assistant.provider`. |
| `SMS_API_KEY` | The key of `sms.provider`. |
| `CACHE_REDIS_DSN` | The Redis server of `cache.store` = `redis`, written like `SESSION_REDIS_DSN`. Without it the cache uses the sessions' Redis server. |
| `SESSION_REDIS_DSN` | The Redis server of `session.store` = `redis`: `redis://host:6379`, `rediss://user:password@host:6380/1` (with TLS) or `unix:///path/to/redis.sock`. Needs PHP's redis extension. |
| `PRIVACY_ERASURE_KEY` | The key of the list of deleted accounts: at least 32 random characters, kept with the keys of your backups. Without it, it comes from `APP_SECRET`. |

## An example

```php
<?php

return [
    'timezone' => 'Europe/London',
    'mail' => ['from' => 'web@example.org', 'from_name' => 'Riverside Library'],
    'modules' => ['defaults' => ['analytics' => false], 'locked' => []],
    'email_policy' => ['domains' => ['example.org']],
    'domain_registration' => 'on',
    'sms' => ['provider' => 'twilio', 'account' => 'AC0123…', 'sender' => 'Riverside', 'countries' => ['GB']],
    'two_step' => 'optional',
];
```
