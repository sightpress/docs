<!-- Generated from the code by core's tools/docs-reference.php: don't edit by hand. -->

<table>
<caption>Environment variables SightPress reads</caption>
<thead>
<tr><th scope="col">Variable</th><th scope="col">Default</th><th scope="col">What it does</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>APP_ENV</code></th><td><code>production</code></td><td>The environment: <code>production</code>, <code>staging</code>, <code>dev</code> or <code>test</code>. Anything but <code>production</code> asks search engines not to index pages and shows more detail on errors in <code>dev</code>.</td></tr>
<tr><th scope="row"><code>APP_DEBUG</code></th><td><code>1</code> when <code>APP_ENV</code> is <code>dev</code>, else <code>0</code></td><td>Shows the details of errors. Never on a live website.</td></tr>
<tr><th scope="row"><code>APP_SECRET</code></th><td>None</td><td>At least 32 random characters. Encrypts each website&apos;s database address in <code>config/sites.php</code> and keys rate limits and hashes: without it SightPress can&apos;t reach the websites. Keep a copy with your backups.</td></tr>
<tr><th scope="row"><code>MAILER_DSN</code></th><td><code>null://null</code> (nothing is sent)</td><td>How email is sent, for example <code>smtp://user:password@smtp.example.org:587</code>.</td></tr>
<tr><th scope="row"><code>SESSION_REDIS_DSN</code></th><td>None</td><td>The Redis server for sign-ins when <code>session.store</code> is <code>redis</code>, for example <code>redis://redis:6379</code>.</td></tr>
<tr><th scope="row"><code>CACHE_REDIS_DSN</code></th><td><code>SESSION_REDIS_DSN</code></td><td>The Redis server for caches when <code>cache.store</code> is <code>redis</code>.</td></tr>
<tr><th scope="row"><code>PRIVACY_ERASURE_KEY</code></th><td>A key made from <code>APP_SECRET</code></td><td>At least 32 random characters: the key of the hashes in each website&apos;s erasure log, so deleted accounts can be deleted again after a backup is restored.</td></tr>
<tr><th scope="row"><code>ASSISTANT_API_KEY</code></th><td>None</td><td>The API key of the AI service set in <code>assistant.provider</code>.</td></tr>
<tr><th scope="row"><code>SMS_API_KEY</code></th><td>None</td><td>The key of the text message provider set in <code>sms.provider</code>.</td></tr>
<tr><th scope="row"><code>SIGHTPRESS_S3_ACCESS_KEY</code></th><td>None</td><td>The access key <code>site:storage:s3</code> stores for a website&apos;s bucket, so it isn&apos;t typed on the command line.</td></tr>
<tr><th scope="row"><code>SIGHTPRESS_S3_SECRET_KEY</code></th><td>None</td><td>The secret key that goes with <code>SIGHTPRESS_S3_ACCESS_KEY</code>.</td></tr>
<tr><th scope="row"><code>SIGHTPRESS_AWS_ACCESS_KEY_ID</code></th><td>None</td><td>The AWS key <code>site:storage:provision --provider=aws</code> uses to create a bucket and CDN.</td></tr>
<tr><th scope="row"><code>SIGHTPRESS_AWS_SECRET_ACCESS_KEY</code></th><td>None</td><td>The secret that goes with <code>SIGHTPRESS_AWS_ACCESS_KEY_ID</code>.</td></tr>
<tr><th scope="row"><code>SIGHTPRESS_CLOUDFLARE_ACCOUNT_ID</code></th><td>None</td><td>The Cloudflare account <code>site:storage:provision --provider=cloudflare</code> uses.</td></tr>
<tr><th scope="row"><code>SIGHTPRESS_CLOUDFLARE_API_TOKEN</code></th><td>None</td><td>The Cloudflare API token it uses.</td></tr>
<tr><th scope="row"><code>SIGHTPRESS_CLOUDFLARE_ZONE_ID</code></th><td>None</td><td>The Cloudflare zone of the CDN domain.</td></tr>
<tr><th scope="row"><code>SIGHTPRESS_PROVISION_FROM_ADMIN</code></th><td>Off</td><td>Set to <code>1</code> to let website admins create cloud storage from the admin panel with the keys above.</td></tr>
<tr><th scope="row"><code>SIGHTPRESS_BODY_REFUSED</code></th><td>None</td><td>Not a variable you set: the web server sets it (<code>fastcgi_param SIGHTPRESS_BODY_REFUSED 1</code>) on its &quot;request too large&quot; page, so SightPress can explain the limit.</td></tr>
</tbody>
</table>

<table>
<caption>Variables of the Docker setup (the skeleton&apos;s .env.example), and their example values</caption>
<thead>
<tr><th scope="col">Variable</th><th scope="col">Value in .env.example</th><th scope="col">What it does</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>COMPOSE_FILE</code></th><td><code>docker-compose.yml:docker-compose.siblings.yml</code></td><td>Working on SightPress itself, with core and module-interface cloned next to this project? Uncomment this line so the PHP container uses those checkouts (see docker-compose.siblings.yml).</td></tr>
<tr><th scope="row"><code>SESSION_STORE</code></th><td><code>database</code></td><td>Sign-ins (sessions) are kept in each site&apos;s database (<code>session.store</code> in config/tenant.php).</td></tr>
<tr><th scope="row"><code>S3_ENDPOINT</code></th><td><code>http://minio:9000</code></td><td>Object storage (MinIO; console on http://localhost:9001).</td></tr>
<tr><th scope="row"><code>S3_REGION</code></th><td><code>us-east-1</code></td><td>Object storage (MinIO; console on http://localhost:9001).</td></tr>
<tr><th scope="row"><code>S3_BUCKET</code></th><td><code>sightpress</code></td><td>Object storage (MinIO; console on http://localhost:9001).</td></tr>
<tr><th scope="row"><code>MINIO_ROOT_USER</code></th><td><code>sightpress</code></td><td>Object storage (MinIO; console on http://localhost:9001).</td></tr>
<tr><th scope="row"><code>MINIO_ROOT_PASSWORD</code></th><td><code>sightpress-secret</code></td><td>Object storage (MinIO; console on http://localhost:9001).</td></tr>
<tr><th scope="row"><code>UPLOAD_MAX_SIZE</code></th><td><code>64M</code></td><td>Largest file in one request (PHP upload_max_filesize; post_max_size and nginx client_max_body_size get 1M more for the rest of the form).</td></tr>
<tr><th scope="row"><code>INPUT_MAX_SIZE</code></th><td><code>8M</code></td><td>Largest form without files, such as a long page in the block editor.</td></tr>
<tr><th scope="row"><code>INPUT_MAX_VARS</code></th><td><code>5000</code></td><td>Fields in one form (PHP max_input_vars; below 5000 a long page can lose content when saved).</td></tr>
<tr><th scope="row"><code>MAX_FILE_UPLOADS</code></th><td><code>20</code></td><td>Files in one request.</td></tr>
<tr><th scope="row"><code>PHP_MEMORY_LIMIT</code></th><td><code>256M</code></td><td>Memory for one request; 256M resizes pictures of up to 25 million pixels, 512M up to 50.</td></tr>
<tr><th scope="row"><code>UPLOAD_TIMEOUT</code></th><td><code>300</code></td><td>Seconds a slow upload may take.</td></tr>
<tr><th scope="row"><code>DB_NAME</code></th><td><code>sightpress</code></td><td>Optional database containers (docker compose --profile mysql|mariadb|postgres).</td></tr>
<tr><th scope="row"><code>DB_USER</code></th><td><code>sightpress</code></td><td>Optional database containers (docker compose --profile mysql|mariadb|postgres).</td></tr>
<tr><th scope="row"><code>DB_PASSWORD</code></th><td><code>sightpress</code></td><td>Optional database containers (docker compose --profile mysql|mariadb|postgres).</td></tr>
<tr><th scope="row"><code>DB_ROOT_PASSWORD</code></th><td><code>sightpress-root</code></td><td>Optional database containers (docker compose --profile mysql|mariadb|postgres).</td></tr>
<tr><th scope="row"><code>HTTP_PORT</code></th><td><code>8080</code></td><td>Ports on your computer (127.0.0.1 only).</td></tr>
<tr><th scope="row"><code>MAILPIT_UI_PORT</code></th><td><code>8025</code></td><td>Ports on your computer (127.0.0.1 only).</td></tr>
<tr><th scope="row"><code>MAILPIT_SMTP_PORT</code></th><td><code>1025</code></td><td>Ports on your computer (127.0.0.1 only).</td></tr>
<tr><th scope="row"><code>MINIO_API_PORT</code></th><td><code>9000</code></td><td>Ports on your computer (127.0.0.1 only).</td></tr>
<tr><th scope="row"><code>MINIO_CONSOLE_PORT</code></th><td><code>9001</code></td><td>Ports on your computer (127.0.0.1 only).</td></tr>
<tr><th scope="row"><code>UID</code></th><td><code>1000</code></td><td>User and group the PHP container runs as, so files it writes belong to you (see <code>id -u</code> and <code>id -g</code>).</td></tr>
<tr><th scope="row"><code>GID</code></th><td><code>1000</code></td><td>User and group the PHP container runs as, so files it writes belong to you (see <code>id -u</code> and <code>id -g</code>).</td></tr>
</tbody>
</table>
