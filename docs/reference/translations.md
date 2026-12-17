# Translations reference

**For:** developers, module and theme authors, and translators who use Git. **You need:** a copy of the code with
Git, and the command line. To review or translate without Git, see
[Translate SightPress](../how-to/translate-sightpress.md) instead.

This page explains how SightPress keeps and finds the texts of its interface.

## Files

Texts are XLIFF 2.0 files, per **domain**: `messages` is core's, and each module and theme has its own. The British
English text is both the source and the key, so a text without a translation still reads well.

| File | Holds | Example |
| --- | --- | --- |
| `<domain>.<lang>.xlf`, the **language file** | Every text, in the wording of the language's main country | `messages.pt.xlf` (European Portuguese) |
| `<domain>.<lang>-<REGION>.xlf`, a **region file** | Only the texts that differ in that region. It may be empty; that it exists makes the region one people can choose | `messages.pt-BR.xlf`, `messages.es-419.xlf` |

`<domain>.en.xlf` is the source. Its regions include an empty `en-GB`.

Each unit is `<unit><segment state="…"><source>…</source><target>…</target></segment></unit>`. The `state` says how
far it is: `initial` (not translated yet), `translated` (a draft) or `final` (reviewed by a fluent speaker).

## How a text is found

For a person who reads `es-MX`, SightPress looks in this order and takes the first file that has the text:

1. the region (`es-MX`);
2. its parent region, if it has one: every Spanish-speaking country of the Americas has `es-419`, Latin America;
3. the language (`es`);
4. the same steps for the tenant's admin language (`admin.default_locale`);
5. British English, the text itself.

Dates, numbers and plural rules come from the region, not from the files: `de-CH` writes `1’234.5`.

## Which languages people can choose

`resources/translations/offered.php` in core lists the regions people can choose. A region is added there once
`translations:check --report` shows it, and its language, at 100 % `final`. Languages and regions that aren't listed
ship as drafts: they aren't offered, and their texts and starter pages aren't used.

To see the drafts, for example while reviewing them on a test installation, set `admin.draft_languages` to `true` in
`config/tenant.php` (see the [tenant configuration reference](tenant-config.md)). Never on a live website.

## translations:check

```sh
bin/sightpress translations:check [<path>] [--report] [--final]
```

Without a path it checks the translations in use: core's and every module's. With a path it checks that folder, or the
`translations/` or `resources/translations/` folder of the package there. Module and theme authors, who have no
`bin/sightpress`, run `vendor/bin/sightpress-translations translations:check` in their package.

It fails when:

- a language file lacks a translation of a text in the source;
- a file translates a text the source doesn't have, or has a text twice;
- a region file has a text that is empty, or the same as what the region would get without it;
- a translation lost or changed a `{value}`, a validator `{{ value }}`, a tag, a `select` choice, an exact plural such
  as `=0`, or the `other` plural (a language may add its own plural forms);
- a translation can't be read as a message, for example after `l'{name}`;
- the `trgLang` isn't the locale in the file's name, or `offered.php` names a region with no file.

`--report` also prints, for every file, how many texts it has and how many are `final`. `--final` fails when a
language or region that is offered isn't reviewed completely; it runs before a release.

In core, `composer translations` (part of `composer check`) runs it with `tools/translations.php check`, which finds
the texts in the code. `php tools/translations.php update` adds new texts to every language file, without a
translation, and takes out texts nothing uses; it leaves everything else as it is.

## In a module or a theme

Register the folder with `translations()->add()` (see the [module interface reference](module-interface.md)). Name the
files after your own domain, for example `acme_events.en.xlf`, `acme_events.fr.xlf` and an empty `acme_events.fr-FR.xlf`.
A package made for 0.5, with full files per region (`acme_events.en-GB.xlf`, `acme_events.pt-PT.xlf`) and no language
file, keeps working: a region without a file of its own then uses the closest region's.
