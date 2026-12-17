# Open the file storage console

**For:** whoever runs SightPress on their own computer to try it. **You need:** SightPress running as in [Getting started](../getting-started.md), and a web browser.

SightPress comes with a file storage program called MinIO, which has its own web console. This guide shows you how
to sign in to it.

1. Start SightPress (see [Getting started](../getting-started.md)).
2. In your web browser, go to <http://localhost:9001>.
3. You should see the MinIO sign-in page.
4. Sign in with the user name `sightpress` and the password `sightpress-secret`.
5. You should see the MinIO console. There are no files yet.

By default, each website keeps its uploaded files, such as pictures and documents, in its own folder inside the
`sites` folder of the `skeleton`. So MinIO stays empty. The `site:storage:s3` command can move a website's files to
MinIO or another S3-compatible service (cloud storage that works like Amazon S3).

If you changed `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD` or `MINIO_CONSOLE_PORT` in your `.env` file, use your
values instead. These settings only take effect the first time the storage starts.
