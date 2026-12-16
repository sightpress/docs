# Back up your websites

This guide is for whoever looks after a SightPress installation. It shows you what to copy so that you can bring
every website back after a mistake, a broken server or an [update that went wrong](roll-back-an-update.md), and how
to put the copy back. Make a copy before every update, and regularly in between.

## What to copy

| What | Where | Why |
| --- | --- | --- |
| Each website's database | an SQLite file in `sites`, or a MySQL, MariaDB or PostgreSQL database | pages, accounts, menus, settings, the audit log |
| The `sites` folder | in the `skeleton` folder | uploaded files, logos and icons (and the SQLite files) |
| The files in cloud storage | your storage bucket, if a website [keeps its files in the cloud](keep-files-in-the-cloud.md) | uploaded files |
| The `config` folder | in the `skeleton` folder | the list of websites (`sites.php`) and the installation's settings (`tenant.php`) |
| The `.env` file | in the `skeleton` folder | the keys, among other settings |

!!! warning "Keep the two keys somewhere safe"

    `.env` holds `APP_SECRET`, without which SightPress can't open the websites' databases, and
    `PRIVACY_ERASURE_KEY`, without which it can't delete again the accounts deleted since a copy was made. Keep both in
    a password manager as well, apart from the copies: someone who has a copy and the keys can read everything in it.

## Make a copy

Type these commands in the `skeleton` folder, with your own website names, users and database names. With Docker, put
`docker compose exec <service>` before a database command, for example `docker compose exec mysql mysqldump …`.

1. So nobody changes anything while you copy, put the websites in maintenance mode:

    ```sh
    bin/sightpress maintenance:on
    ```

2. Copy each website's database, with the command for its database:

    **SQLite**

    ```sh
    cp sites/demo.sqlite backups/demo.sqlite
    ```

    Copy the file only while the website is in maintenance mode or SightPress is stopped, so the copy isn't
    taken halfway through a change.

    **MySQL**

    ```sh
    mysqldump --single-transaction --default-character-set=utf8mb4 -u sightpress -p demo > backups/demo.sql
    ```

    **MariaDB**

    ```sh
    mariadb-dump --single-transaction --default-character-set=utf8mb4 -u sightpress -p demo > backups/demo.sql
    ```

    **PostgreSQL**

    ```sh
    pg_dump -Fc -U sightpress -d demo -f backups/demo.dump
    ```

3. Copy the `sites` and `config` folders and the `.env` file:

    ```sh
    tar -czf backups/sightpress-files.tar.gz sites config .env
    ```

4. If a website keeps its files in the cloud, copy its bucket with your storage provider's tools (for example
   `aws s3 sync` or `rclone sync`) to another bucket or folder.
5. End maintenance mode:

    ```sh
    bin/sightpress maintenance:off
    ```

6. Move the copies to another place than the server, and check now and then that you can open them.

## Put a copy back

1. Put the websites in maintenance mode (`bin/sightpress maintenance:on`), or stop SightPress.
2. Put the files back:

    ```sh
    tar -xzf backups/sightpress-files.tar.gz
    ```

3. Put each website's database back:

    **SQLite**

    ```sh
    cp backups/demo.sqlite sites/demo.sqlite
    ```

    **MySQL**

    ```sh
    mysql -u sightpress -p -e "DROP DATABASE IF EXISTS demo; CREATE DATABASE demo CHARACTER SET utf8mb4"
    mysql -u sightpress -p demo < backups/demo.sql
    ```

    **MariaDB**

    ```sh
    mariadb -u sightpress -p -e "DROP DATABASE IF EXISTS demo; CREATE DATABASE demo CHARACTER SET utf8mb4"
    mariadb -u sightpress -p demo < backups/demo.sql
    ```

    **PostgreSQL**

    ```sh
    dropdb -U sightpress --if-exists demo
    createdb -U sightpress demo
    pg_restore -U sightpress -d demo --no-owner backups/demo.dump
    ```

4. Delete again the accounts people deleted since the copy was made, for each website:

    ```sh
    bin/sightpress site:privacy:reapply-erasures demo
    ```

    You should see how many accounts were deleted again. Always do this after putting a copy back: people who asked
    for their account to be deleted must stay deleted. See [Delete your account](delete-your-account.md).

5. Clear each website's page cache, so nobody gets a page kept from before:

    ```sh
    bin/sightpress site:cache:clear demo
    ```

6. End maintenance mode (`bin/sightpress maintenance:off`) or start SightPress again, and check the websites.
