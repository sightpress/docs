# Environment variables

**For:** whoever runs the server SightPress is installed on.

Keys, passwords and the few settings that differ between your computer and a server are environment variables, not
lines in `config/tenant.php`, so they never end up in a file you share or back up by mistake. With Docker, they are
in the `.env` file of the `skeleton` folder (copy `.env.example` to make it). On a server without Docker, set them
for PHP-FPM and for the command line, for example in the pool file and in the systemd service.

Keep a copy of `APP_SECRET` and `PRIVACY_ERASURE_KEY` with your backups: without `APP_SECRET`, SightPress can't read
the websites' database addresses.

!!! note "Set them in the environment, not only in PHP"

    SightPress reads every variable from the process environment. From `$_ENV` and `$_SERVER` it only takes those
    that start with `APP_`, and `MAILER_DSN` and `SESSION_REDIS_DSN`. So set the others (such as `CACHE_REDIS_DSN`,
    `PRIVACY_ERASURE_KEY`, `ASSISTANT_API_KEY` or `SMS_API_KEY`) as real environment variables.

## What SightPress reads

These tables are made from the code of this version of SightPress, so they list every variable it reads.

--8<-- "reference/environment.md"

The upload and input limits (`UPLOAD_MAX_SIZE` and the others) set PHP and the web server together in the Docker
setup. On a server without Docker, `bin/sightpress system:check --recommend` says what to set: see
[Fix upload size limits](../how-to/fix-upload-size-limits.md).

## See also

- [Tenant configuration](tenant-config.md): the settings in `config/tenant.php`.
- [Command line](command-line.md): the commands that read these keys, such as `site:storage:s3`.
