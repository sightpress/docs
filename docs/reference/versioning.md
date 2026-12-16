# Versions and what they promise

This page is for **people who run SightPress** and decide when to update it, and for **module and theme authors**
who need to know what can change under them. It explains what a version number such as 0.7.2 tells you, which parts
of SightPress you can rely on, and how you hear about a change that needs something from you.

The decision behind it is ADR-0109 in the `core` repository.

## Reading a version number

A version has three parts: **0.7.2** is the 0.7 *minor* and its second *patch*.

| Release | Example | Before 1.0 | From 1.0 |
| --- | --- | --- | --- |
| Patch | 0.7.1 → 0.7.2 | Fixes only. Nothing you rely on stops working. Update with `composer update`, and run `site:migrate --all` when the notes say so. | The same. |
| Minor | 0.7 → 0.8 | New features. It may change something listed below, but only with an upgrade note that says what to do, and, where it can, the old way keeps working for a while and warns you. | New features only. Nothing listed below stops working. Old ways can be marked as going away, with a warning. |
| Major | 1.0 → 2.0 | — | May remove what was marked as going away for at least one minor before. |

There is one exception to "a patch never breaks anything": a **security fix** that can't be made any other way. The
release notes and the security advisory then say exactly what stopped working and what to do instead.

`core`, `skeleton` and `docs` share the same minor. `module-interface` and `theme-interface` have their own numbers
and follow the same rules. They reach 1.0 first, so that modules and themes can rely on them before SightPress 1.0.

## What you can rely on

These are SightPress's **public surfaces**: the parts that people, scripts, modules and themes use. The last column
says where each one is defined in the code, so you can check it. Paths starting with `src/` are in the
[core repository](https://github.com/sightpress/core).

| Public surface | What it covers | Defined in |
| --- | --- | --- |
| Module interface | Everything a module can use, except the `Internal` folder. See the [module interface reference](module-interface.md). | the [`sightpress/module-interface`](https://github.com/sightpress/module-interface) package |
| Theme interface | Everything a theme can use, except the `Internal` folder: the theme manifest, the templates a theme must have, the variables and functions in templates, and the token names. See the [theme contract](theme-contract.md). | the [`sightpress/theme-interface`](https://github.com/sightpress/theme-interface) package, with `resources/theme.schema.json`, `src/Template/RequiredTemplates.php`, `src/Template/TemplateApi.php` and `src/Token/` |
| Commands | The names of `bin/sightpress` commands, their arguments and options, their exit codes (0 means it worked) and the `--format=csv` and `--format=json` outputs. Not the wording of what they print. See the [command line reference](command-line.md). | each command in `src/*/Command/`, for example `src/Site/Command/MigrateSitesCommand.php`; also `bin/sightpress-theme` and `bin/sightpress-translations` |
| Tenant settings | The keys of `config/tenant.php`, the values they take and their defaults. See the [tenant configuration reference](tenant-config.md). | `src/Tenant/TenantConfig.php`, which checks every key when SightPress starts |
| Your own place to keep sign-ins | A class of your own named in `session.store`. | `src/Http/Session/SessionStore.php` |
| Environment variables | The variables in `.env`, such as `APP_SECRET`, `MAILER_DSN` and the upload limits. See [Environment variables](tenant-config.md#environment-variables). | `src/Tenant/TenantConfig.php`, `src/Tenant/TenantCache.php` and `src/Kernel.php`; the limits in the skeleton's `docker/php/limits.sh`; all listed in the skeleton's `.env.example` |
| The list of websites | `config/sites.php`. Its format may change in a minor, but `site:registry:upgrade` always moves the old one on for you. | `src/Tenant/SiteRegistryFormat.php` and `src/Tenant/SiteRegistryUpgrader.php` |
| Where things are | `bin/sightpress`, `config/`, `sites/` and `var/` in the project folder. | `src/Kernel.php` and `src/Tenant/TenantConfig.php` |
| Addresses | The addresses of public pages and their language prefixes, `/search`, `/login`, `/logout`, signing up and resetting a password, `/account/…`, `/admin` and the admin screens, `/sitemap.xml`, `/robots.txt`, `/llms.txt` and `/llms-full.txt`. | the routes of each part of core, for example `src/Page/PageModule.php`, `src/Auth/AuthModule.php`, `src/Seo/SeoModule.php` and `src/Search/SearchModule.php` |
| Page notations | How a page is written in Markdown, HTML and text only. See the [page editors reference](page-editors.md). | `src/Page/Admin/Document/Markdown/MarkdownCodec.php`, `src/Page/Admin/Document/Html/HtmlCodec.php` and `src/Page/Admin/Document/Text/TextCodec.php` |
| Blocks | The block types and their fields. See the [blocks reference](blocks.md). | `src/Block/Type/`; blocks saved by an older version are brought up to date by `src/Block/BlockUpgrader.php` |
| Permissions | The names of permissions, which custom roles and `site:role:grant` use. See [Roles and permissions](roles-and-permissions.md). | `src/Rbac/CorePermissions.php` and the parts of core that add their own |
| *Download your data* | The ZIP file people download: `data.json` and `data.html`. See [Download your data](../how-to/download-your-data.md). | `src/Privacy/Export/ExportBuilder.php`, written by `src/Infrastructure/Privacy/ZipWriter.php` |
| Translation files | The XLIFF files of modules and themes, named `<domain>.<locale>.xlf`. See the [translations reference](translations.md). | `src/Module/Registrar/TranslationCollector.php`, checked by `src/Template/Command/CheckTranslationsCommand.php` |
| What SightPress needs | The PHP version, PHP extensions and database engines it runs on. | core's `composer.json` |

### What may change in any release

Everything else, for example: SightPress's own classes, the database tables (`site:migrate` updates them), the search
index (rebuilt for you), caches and logs, the wording of messages and screens, and the look of the admin panel.

## When something you rely on changes

**Before 1.0**, a minor that changes a public surface keeps the old way working until the next minor where it can,
and tells you:

- an old **command or option** still works and prints a line saying what to use instead;
- an old **setting** in `config/tenant.php` or `.env` still works, and `bin/sightpress system:check` warns about it;
- an old **address** sends people on to the new one with a permanent redirect, so bookmarks and search engines follow;
- an old **way of writing a page** is still read;
- a **module or theme** that uses something going away gets a deprecation warning in its logs and tests.

Saved pages, blocks, the list of websites and the database are brought up to date by the update itself.

**From 1.0**, the warning lasts at least one minor, and the old way goes in the next major at the earliest. A check in
SightPress's own tests stops a change that would break the module or theme interface by mistake.

## Where upgrade notes are

Every change that asks something of you is written down in two places:

- **The release notes** of each release on GitHub, and the changelog of each package.
- **[Update SightPress](../how-to/update-sightpress.md)**, under *New in* each version, with parts *For module
  authors* and *For theme authors* where they apply.

A note says what changed, who it affects, what to do, which command to run, and until which version the old way
keeps working.

## Which versions get fixes

See [Supported versions and fixes](../security/supported-versions.md). Before 1.0, only the latest release of each
package gets fixes, so keep your installation up to date.
