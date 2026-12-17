# What operators must do

**For:** whoever runs the server. **You need:** access to the server's command line and its `.env` file, and control
of the domains and any proxies in front of the server.

SightPress protects its websites by itself in many ways (see [the security model](index.md)). Some things only
whoever runs the server can do. This page lists them. Guides for putting SightPress on a public server will link here.

| SightPress does | You do |
| --- | --- |
| Sends strict browser rules, and secure cookies over HTTPS | Set up HTTPS, with a certificate that renews itself |
| Answers only the domains in its list of websites | Point only your websites' domains at the server |
| Reads visitors' addresses from the proxies you name | Name your load balancers, CDNs and other proxies |
| Encrypts database addresses and service keys with `APP_SECRET` | Make the keys, keep them secret and keep a copy |
| Checks its settings each time it starts, and `system:check` reports problems | Run in production mode, and run the check after each change |
| Publishes fixed releases and security advisories | Update, and keep the server's own software up to date |
| Keeps names and addresses out of its log | Back up, encrypt the backups and test that they can be restored |

## Use HTTPS

The skeleton's Docker setup is made for your own computer. It answers plain HTTP, and only on your computer
(`127.0.0.1`). Before a website goes on the internet:

1. Put a web server, a load balancer or a CDN in front of SightPress to handle HTTPS. Give it a certificate that
   renews itself (for example from Let's Encrypt). Send every plain HTTP request on to the HTTPS address.
2. If HTTPS ends at that proxy, list it in `trusted_proxies` (see the next section). Otherwise SightPress thinks the
   request came over plain HTTP, and makes `http://` links.
3. Point only your websites' domains at the server. SightPress answers "not found" for any domain it doesn't know,
   but it is the only check: the skeleton's web server answers every name.

Over HTTPS, SightPress marks its cookies as secure, gives them names that only work on the exact domain, and tells
browsers to keep using HTTPS for a year.

## Name your proxies

From SightPress 0.7, a load balancer, a CDN or a web server that passes requests on to SightPress must be listed in
`config/tenant.php`:

```php
// The load balancers, reverse proxies or CDNs in front of SightPress, by address or range.
'trusted_proxies' => ['10.0.0.0/8', '2001:db8::/32'],
```

Proxies add headers that say who the visitor is and whether they used HTTPS (`Forwarded`, or `X-Forwarded-For`,
`X-Forwarded-Proto` and `X-Forwarded-Host`). SightPress believes these headers only from the listed addresses. From
anywhere else, it ignores them. The list is empty by default, and the skeleton's own setup needs nothing in it.

- **List only addresses you control.** Anyone who can send requests from a listed address can choose the address
  SightPress sees.
- **Without the list, every visitor seems to come from the proxy.** They all share one limit on sign-in tries and
  one count in the analytics. `bin/sightpress system:check` warns when requests came through a proxy on a private
  or local address that isn't listed. Its *Proxies* line says which proxies are trusted.
- **With more than one web server**, keep the rate limits (the counts of tries) in a place they all share. Set
  `cache.store` to `database` or `redis` (it follows `session.store` by default), and give every server the same
  `APP_SECRET`. The *Rate limits* line of `system:check` says where they are counted. See
  [Choose where sign-ins are kept](../how-to/choose-where-sign-ins-are-kept.md).

In SightPress 0.6 and earlier there is no list: limits are counted on each server, by the address that server sees.

The [tenant configuration reference](../reference/tenant-config.md#proxies) describes the setting.

## Look after the secret keys

The keys live in the `.env` file in the `skeleton` folder, or in the server's environment. They never go in
`config/tenant.php` or in Git.

**`APP_SECRET`** encrypts each website's database address and the keys of the services it uses, and signs the codes,
forms and file links SightPress makes.

- Make it once, with at least 32 random characters. SightPress refuses a shorter one, and won't create a website
  without it. To make one:

    ```sh
    php -r 'echo bin2hex(random_bytes(32)), PHP_EOL;'
    ```

- Give every web server the same one.
- Keep a copy in a safe place, such as a password manager, apart from the backups it unlocks. Without it, the
  websites can't reach their databases.
- Don't change it. If you do, you must set again everything encrypted with the old key, such as each website's
  database address (`site:db:change`). `bin/sightpress site:registry:check` says which database addresses can't be read with
  the key you have.

**`PRIVACY_ERASURE_KEY`** is the key of each website's list of deleted accounts. SightPress uses that list to delete
them again after a backup is restored. Set it to at least 32 random characters, keep it with your backups' keys and never change it.
Without it, a key made from `APP_SECRET` is used. See
[Privacy and GDPR for operators](../privacy/for-operators.md#set-up-the-scheduled-jobs-and-the-keys).

The keys of text message and AI services (`SMS_API_KEY`, `ASSISTANT_API_KEY`) go in `.env` too, or are stored
encrypted per website by the command line tool.

Make `.env` readable only by the user that runs SightPress, and limit who can sign in to the server: anyone with the
command line tool or `.env` controls every website of the installation.

## Run in production mode

`.env.example` is made for your own computer. On a public server:

- set `APP_ENV=production`, and leave `APP_DEBUG` empty or set it to `0`. In debug mode, error pages show technical
  details that are only meant for a developer's own computer. Debug mode is on by default only when `APP_ENV` is
  `dev`;
- set `MAILER_DSN` to your own email service: the test inbox catches every email and is only for trying SightPress;
- change every password from `.env.example`, such as `DB_PASSWORD`, `DB_ROOT_PASSWORD` and `MINIO_ROOT_PASSWORD`, or
  use your own database and storage services instead.

Then run the check, and again after every change to the server or the settings:

```sh
bin/sightpress system:check
```

It ends with "No problems found." or says what to fix. With Docker, run it as
`docker compose exec php bin/sightpress system:check`, so that it reads the same settings as the websites.

## Keep SightPress up to date

- **Know when a fix comes out.** On GitHub, open [sightpress/core](https://github.com/sightpress/core) and
  [sightpress/skeleton](https://github.com/sightpress/skeleton), choose **Watch**, then **Custom**, and tick
  **Releases** and **Security alerts**. Do the same for any other SightPress package you use.
- **Update** as [Update SightPress](../how-to/update-sightpress.md) shows. Security fixes only go into the latest
  version: see [Supported versions and fixes](supported-versions.md).
- **Check the packages** your installation uses for known problems:

    ```sh
    composer audit
    ```

    With Docker, run it as `docker compose run --rm --no-deps php composer audit`. It lists any package with a
    published security advisory (a public notice of a security problem), and which of its versions are affected. From 0.7 the skeleton also includes
    `roave/security-advisories`, so `composer update` refuses to install a version with a known advisory.

- **Update the server too**: the operating system, PHP, the web server, the database and the Docker images
  (`docker compose build --pull`).

## Back up

- Back up each website's database and files, the `config` folder and the keys, on a fixed schedule, and test that a
  backup can be restored.
- Encrypt the backups, and keep them apart from the keys that unlock them.
- After restoring a backup, delete again the accounts that were deleted since:
  [Backups in the privacy guide for operators](../privacy/for-operators.md#backups) shows how.

## Requests to other servers

SightPress only sends requests to the services the websites use, and a module's requests only to public addresses.
You don't need to set anything up, with two exceptions:

- **A self-hosted AI assistant on your own network** needs `assistant.allow_private_hosts` in
  `config/tenant.php`. See [Use the AI assistant](../how-to/use-the-ai-assistant.md).
- **If the server sends its traffic through a proxy** (`https_proxy` or `http_proxy` in its environment), that proxy
  decides where requests really go. So it must refuse what SightPress refuses: private, loopback and link-local
  addresses (including the cloud metadata address `169.254.169.254`), shared and multicast addresses, and IPv6
  addresses that carry one of them. Put your own services, such as storage, in `no_proxy`.

When SightPress refuses a request, the message says which host and why, for example "The request to example.net was
refused: no service the site uses declares this address." Set up and turn on the feature that needs the address, or,
for a module, ask its author to declare it.

## Logs

SightPress hides personal details in its own log:

- email addresses, phone numbers, internet addresses and names become `[email]`, `[phone]`, `[ip]` and `[name]`;
- values from database errors become `[value]`;
- passwords and keys become `[secret]`.

Error pages and the command line tool hide them the same way. To find the person behind an error, look up its time and
address in the website's audit log. Error pages show the details only with `APP_DEBUG=1`, on a computer you trust.

Your web server's log still has internet addresses. Keep logs for a short time and limit who can read them: see [Web server and application logs](../privacy/for-operators.md#web-server-and-application-logs).

## If something goes wrong

If you think someone got in, follow [If there is a breach](../privacy/for-operators.md#if-there-is-a-breach). If you
think SightPress itself has a security problem, [report it privately](report-a-vulnerability.md).
