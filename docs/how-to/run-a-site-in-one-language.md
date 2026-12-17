# Run a website in one language

**For:** admins. **You need:** the **Manage site settings** permission to remove a language. To use the command line
tool instead, you need access to the server's command line.

This guide explains what a website with one language looks like, and how to go back to one language after adding
others.

!!! note "Which version this guide describes"

    This is how version 0.6 and later work.

## Nothing about languages is shown

While a website has one language, visitors and editors see nothing about languages:

- the pages have no language list, and tell search engines about no other language;
- the editor has no **Translations** panel and no **Translate into …** or **Start the … translation** actions;
- lists of pages, older versions, redirects, menus and search results have no language columns or filters;
- the analytics have no languages report.

Add a second language and all of it comes back. See [Add a language and translate a page](add-a-language.md).

## Go back to one language

1. Choose **Site settings** in the admin menu, then **Change the languages**.
2. Choose **Remove** and the name of the language you no longer want, for example **Remove Spanish**. A page asks you
   to confirm. It says how many translated pages are affected.
3. Confirm. The language is removed from the website, and you no longer see it in the table.

What happens to what you wrote in it:

- **The translations are kept**, hidden. Add the language again and they come back, with their state (draft or
  published).
- **Links to the removed language keep working.** The address of a translated page leads to the same page in the
  main language. An address with no translation finds nothing.
- People who chose the removed language for their emails get the main language.

Whoever runs the server can do the same with the command line tool:

```sh
docker compose run --rm --no-deps php bin/sightpress site:locale:remove demo es --yes
```

Without `--yes`, it only explains what would happen.

The admin panel's own language works the same way. When the installation offers only one admin language, the
**Language** list isn't shown.
