# Roll back an update

This guide is for whoever looks after a SightPress installation. It shows you how to go back to the version you had
before an update, when something is wrong after it and can't be fixed straight away.

You need the copy you made before the update (see [Back up your websites](back-up-your-websites.md)). Going back
**loses what people changed on the websites since that copy**: pages, accounts, files and settings.

## Why there is no undo command

An update changes the websites' databases (it runs migrations) to fit the new version. SightPress doesn't undo those
changes: an undo is rarely tested and can lose what people wrote after the update without telling you. Putting back
the copy made just before always gives you exactly what you had.

## Go back

Type these commands in the `skeleton` folder.

1. Put the websites in maintenance mode, or stop SightPress:

    ```sh
    bin/sightpress maintenance:on
    ```

2. Go back to the skeleton and the versions of SightPress you had. If you keep the skeleton in Git, check out the
   commit from before the update, then install exactly the versions its `composer.lock` names:

    ```sh
    git checkout <the commit before the update> -- composer.json composer.lock
    composer install
    ```

    Without Git, put back the `composer.json` and `composer.lock` from your copy and run `composer install`.

3. Put back the copy of the websites, as in [Put a copy back](back-up-your-websites.md#put-a-copy-back): the files,
   each website's database, `site:privacy:reapply-erasures` for each website, and `site:cache:clear`.
4. End maintenance mode (`bin/sightpress maintenance:off`), or start SightPress again, and check the websites.

Before you try the update again, find out what went wrong: the message `upgrade` printed, and
`var/log/production.log`. If it looks like a problem in SightPress, [tell us](https://github.com/sightpress/core/issues).
