<!-- Generated from the code by core's tools/docs-reference.php: don't edit by hand. -->

<table>
<caption>Files, logs and language</caption>
<thead>
<tr><th scope="col">Key</th><th scope="col">Values</th><th scope="col">Default</th><th scope="col">What it does</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>registry.path</code></th><td>A file path</td><td><code>&lt;project&gt;/config/sites.php</code></td><td>The site registry: the list of websites and their databases.</td></tr>
<tr><th scope="row"><code>sites_dir</code></th><td>A folder path</td><td><code>&lt;project&gt;/sites</code></td><td>Where each website keeps its files, one folder per website.</td></tr>
<tr><th scope="row"><code>cache_dir</code></th><td>A folder path</td><td><code>&lt;project&gt;/var/cache/production</code></td><td>Compiled templates and other caches made from the code.</td></tr>
<tr><th scope="row"><code>log.path</code></th><td>A file path or a PHP stream such as <code>php://stderr</code></td><td><code>&lt;project&gt;/var/log/production.log</code></td><td>Where SightPress writes its log.</td></tr>
<tr><th scope="row"><code>log.level</code></th><td><code>debug</code>, <code>info</code>, <code>notice</code>, <code>warning</code>, <code>error</code>, <code>critical</code>, <code>alert</code> or <code>emergency</code></td><td><code>notice</code></td><td>The least serious message written to the log.</td></tr>
<tr><th scope="row"><code>admin.default_locale</code></th><td>A language and region code, such as <code>en-GB</code></td><td><code>en-GB</code></td><td>The admin panel&apos;s language for people who haven&apos;t chosen one.</td></tr>
<tr><th scope="row"><code>admin.draft_languages</code></th><td><code>true</code> or <code>false</code></td><td><code>false</code></td><td>Also offer interface languages nobody has reviewed yet. For reviewers, never on a live website.</td></tr>
<tr><th scope="row"><code>timezone</code></th><td>A time zone such as <code>Europe/London</code></td><td><code>UTC</code></td><td>The time zone new websites start with.</td></tr>
</tbody>
</table>

<table>
<caption>Sign-ins and email</caption>
<thead>
<tr><th scope="col">Key</th><th scope="col">Values</th><th scope="col">Default</th><th scope="col">What it does</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>session.store</code></th><td><code>database</code>, <code>redis</code>, <code>files</code>, or a class that keeps sessions</td><td><code>database</code></td><td>Where sign-ins are kept. <code>redis</code> needs <code>SESSION_REDIS_DSN</code>; use <code>database</code> or <code>redis</code> on several servers.</td></tr>
<tr><th scope="row"><code>session.path</code></th><td>A folder path</td><td><code>&lt;project&gt;/var/sessions</code></td><td>Where sign-ins are kept when <code>session.store</code> is <code>files</code>.</td></tr>
<tr><th scope="row"><code>session.idle_timeout</code></th><td>Seconds, at least 60</td><td>7200</td><td>How long a sign-in lasts without any activity.</td></tr>
<tr><th scope="row"><code>mail.from</code></th><td>An email address</td><td><code>no-reply@localhost</code></td><td>The address emails are sent from.</td></tr>
<tr><th scope="row"><code>mail.from_name</code></th><td>Text</td><td><code>SightPress</code></td><td>The name emails are sent from.</td></tr>
<tr><th scope="row"><code>two_step</code></th><td><code>optional</code>, <code>required</code> or <code>off</code></td><td><code>optional</code></td><td>Whether websites may, must or must not ask for a code before important changes.</td></tr>
<tr><th scope="row"><code>trusted_proxies</code></th><td>A list of IP addresses or ranges such as <code>10.0.0.0/8</code></td><td>None</td><td>The proxies and load balancers whose forwarded address and protocol are believed. None when not set.</td></tr>
</tbody>
</table>

<table>
<caption>Features and themes</caption>
<thead>
<tr><th scope="col">Key</th><th scope="col">Values</th><th scope="col">Default</th><th scope="col">What it does</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>modules.defaults</code></th><td>Module ids, each set to <code>true</code> or <code>false</code></td><td>None</td><td>Whether each optional feature is on or off for new websites.</td></tr>
<tr><th scope="row"><code>modules.locked</code></th><td>Module ids, each set to <code>true</code> or <code>false</code></td><td>None</td><td>Optional features website admins can&apos;t turn on or off: <code>true</code> keeps one on, <code>false</code> keeps it off.</td></tr>
<tr><th scope="row"><code>themes.allowed</code></th><td>A list of theme ids, or <code>null</code> for every installed theme</td><td>Every installed theme</td><td>The themes websites may use.</td></tr>
<tr><th scope="row"><code>themes.default</code></th><td>A theme id from <code>themes.allowed</code></td><td><code>default</code></td><td>The theme new websites start with.</td></tr>
</tbody>
</table>

<table>
<caption>Files and uploads</caption>
<thead>
<tr><th scope="col">Key</th><th scope="col">Values</th><th scope="col">Default</th><th scope="col">What it does</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>uploads.proxy_body_limit</code></th><td>Bytes, or a size such as <code>65M</code></td><td>None</td><td>The largest request the web server in front of PHP accepts, so uploads are sent in parts below it.</td></tr>
<tr><th scope="row"><code>uploads.temp_path</code></th><td>A folder path, not under <code>public/</code></td><td><code>&lt;project&gt;/var/uploads</code></td><td>Where the parts of a large upload wait. On several servers, a folder they all share.</td></tr>
<tr><th scope="row"><code>uploads.max_chunked_bytes</code></th><td>Bytes, or a size such as <code>5G</code></td><td>5 GB</td><td>The largest file that can be uploaded in parts.</td></tr>
<tr><th scope="row"><code>media.limits.image</code></th><td>A size such as <code>20M</code></td><td>20 MB</td><td>The largest picture a website accepts, unless it sets its own.</td></tr>
<tr><th scope="row"><code>media.limits.video</code></th><td>A size such as <code>1G</code></td><td>1 GB</td><td>The largest video a website accepts, unless it sets its own.</td></tr>
<tr><th scope="row"><code>media.limits.audio</code></th><td>A size such as <code>200M</code></td><td>200 MB</td><td>The largest sound file a website accepts, unless it sets its own.</td></tr>
<tr><th scope="row"><code>media.limits.document</code></th><td>A size such as <code>50M</code></td><td>50 MB</td><td>The largest document a website accepts, unless it sets its own.</td></tr>
<tr><th scope="row"><code>media.limits.pixels</code></th><td>A whole number of pixels</td><td>25,000,000</td><td>The largest picture, in pixels, a website accepts, unless it sets its own.</td></tr>
<tr><th scope="row"><code>media.limits.max.image</code></th><td>A size, at least <code>media.limits.image</code></td><td>20 MB</td><td>The most a website may set for pictures (<code>site:media:limits</code>).</td></tr>
<tr><th scope="row"><code>media.limits.max.video</code></th><td>A size, at least <code>media.limits.video</code></td><td>1 GB</td><td>The most a website may set for videos.</td></tr>
<tr><th scope="row"><code>media.limits.max.audio</code></th><td>A size, at least <code>media.limits.audio</code></td><td>200 MB</td><td>The most a website may set for sound files.</td></tr>
<tr><th scope="row"><code>media.limits.max.document</code></th><td>A size, at least <code>media.limits.document</code></td><td>50 MB</td><td>The most a website may set for documents.</td></tr>
<tr><th scope="row"><code>media.limits.max.pixels</code></th><td>A whole number, at least <code>media.limits.pixels</code></td><td>25,000,000</td><td>The most a website may set for picture size in pixels.</td></tr>
</tbody>
</table>

<table>
<caption>Your organisation&apos;s domains</caption>
<thead>
<tr><th scope="col">Key</th><th scope="col">Values</th><th scope="col">Default</th><th scope="col">What it does</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>domain_policy</code></th><td><code>any</code>, or <code>[&apos;subdomain_of&apos; =&gt; &apos;example.org&apos;]</code></td><td><code>any</code></td><td>The domains websites may use.</td></tr>
<tr><th scope="row"><code>email_policy</code></th><td><code>any</code>, or <code>[&apos;domains&apos; =&gt; [&apos;example.org&apos;]]</code></td><td><code>any</code></td><td>The email addresses that may have an account.</td></tr>
<tr><th scope="row"><code>domain_registration</code></th><td><code>off</code>, <code>on</code>, or <code>[&apos;domains&apos; =&gt; [&apos;example.org&apos;]]</code> (some of the <code>email_policy</code> domains)</td><td><code>off</code></td><td>Whether people with an address at your organisation&apos;s domains may create an account on every website.</td></tr>
</tbody>
</table>

<table>
<caption>AI assistant</caption>
<thead>
<tr><th scope="col">Key</th><th scope="col">Values</th><th scope="col">Default</th><th scope="col">What it does</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>assistant.provider</code></th><td>An AI service id, or <code>null</code></td><td>None</td><td>The AI service websites use unless they choose their own.</td></tr>
<tr><th scope="row"><code>assistant.model</code></th><td>A model name, or <code>null</code></td><td>None</td><td>The model of that service.</td></tr>
<tr><th scope="row"><code>assistant.base_url</code></th><td>An HTTPS address, or <code>null</code></td><td>None</td><td>The service&apos;s address, for services you run yourself.</td></tr>
<tr><th scope="row"><code>assistant.site_keys</code></th><td><code>true</code> or <code>false</code></td><td><code>true</code></td><td>Whether website admins may add their own API key.</td></tr>
<tr><th scope="row"><code>assistant.allow_private_hosts</code></th><td><code>true</code> or <code>false</code></td><td><code>false</code></td><td>Whether the service may be on a private network address.</td></tr>
<tr><th scope="row"><code>assistant.monthly_budget</code></th><td>Tokens, 0 or more (0 = no limit)</td><td>0</td><td>The most tokens each website may use in a month.</td></tr>
</tbody>
</table>

<table>
<caption>Text messages</caption>
<thead>
<tr><th scope="col">Key</th><th scope="col">Values</th><th scope="col">Default</th><th scope="col">What it does</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>sms.provider</code></th><td>A provider id, or <code>null</code></td><td>None</td><td>The text message provider websites use unless they set their own.</td></tr>
<tr><th scope="row"><code>sms.account</code></th><td>Text, or <code>null</code></td><td>None</td><td>The provider account or key id.</td></tr>
<tr><th scope="row"><code>sms.sender</code></th><td>A phone number or sender name, or <code>null</code></td><td>None</td><td>Who text messages come from.</td></tr>
<tr><th scope="row"><code>sms.region</code></th><td>A region code, or <code>null</code></td><td>None</td><td>The provider region, for providers that have one.</td></tr>
<tr><th scope="row"><code>sms.site_providers</code></th><td><code>true</code> or <code>false</code></td><td><code>false</code></td><td>Whether websites may set up their own provider.</td></tr>
<tr><th scope="row"><code>sms.require_for_existing</code></th><td><code>true</code> or <code>false</code></td><td><code>false</code></td><td>Whether people who already have an account must add a mobile number when a website asks for one.</td></tr>
<tr><th scope="row"><code>sms.monthly_budget</code></th><td>Message parts, 0 or more (0 = no limit)</td><td>1000</td><td>The most message parts each website may send in a month.</td></tr>
<tr><th scope="row"><code>sms.reserved_for_codes</code></th><td>Message parts, below <code>sms.monthly_budget</code></td><td>50</td><td>The part of the budget kept for sign-in and confirmation codes.</td></tr>
<tr><th scope="row"><code>sms.daily_cap</code></th><td>Message parts, 0 or more</td><td>200</td><td>The most message parts each website may send in a day (until midnight UTC).</td></tr>
<tr><th scope="row"><code>sms.countries</code></th><td>A list of country codes such as <code>GB</code>, or <code>null</code> for every country</td><td>Every country</td><td>The countries text messages may be sent to.</td></tr>
<tr><th scope="row"><code>sms.limits.per_number</code></th><td>A whole number, at least 1</td><td>3</td><td>Codes or messages an hour, per number.</td></tr>
<tr><th scope="row"><code>sms.limits.per_client</code></th><td>A whole number, at least 1</td><td>10</td><td>Codes or messages an hour, per client.</td></tr>
<tr><th scope="row"><code>sms.limits.per_account</code></th><td>A whole number, at least 1</td><td>5</td><td>Codes or messages an hour, per account.</td></tr>
<tr><th scope="row"><code>sms.limits.per_site</code></th><td>A whole number, at least 1</td><td>100</td><td>Codes or messages an hour, per site.</td></tr>
<tr><th scope="row"><code>sms.limits.lookups_per_day</code></th><td>A whole number, at least 1</td><td>100</td><td>Phone number checks a website may make in a day.</td></tr>
</tbody>
</table>

<table>
<caption>Privacy</caption>
<thead>
<tr><th scope="col">Key</th><th scope="col">Values</th><th scope="col">Default</th><th scope="col">What it does</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>privacy.erasure_grace_days</code></th><td>Days, from 0 to 30</td><td>7</td><td>How long a deleted account waits before it is erased, so it can still be cancelled.</td></tr>
<tr><th scope="row"><code>privacy.retention.audit_months</code></th><td>A whole number from 6 to 84, or <code>[&apos;default&apos; =&gt; …, &apos;min&apos; =&gt; …, &apos;max&apos; =&gt; …]</code></td><td>24</td><td>How long audit are kept (in months); websites choose within the min and max.</td></tr>
<tr><th scope="row"><code>privacy.retention.unverified_days</code></th><td>A whole number from 1 to 30, or <code>[&apos;default&apos; =&gt; …, &apos;min&apos; =&gt; …, &apos;max&apos; =&gt; …]</code></td><td>7</td><td>How long unverified are kept (in days); websites choose within the min and max.</td></tr>
<tr><th scope="row"><code>privacy.retention.invitation_days</code></th><td>A whole number from 1 to 365, or <code>[&apos;default&apos; =&gt; …, &apos;min&apos; =&gt; …, &apos;max&apos; =&gt; …]</code></td><td>30</td><td>How long invitation are kept (in days); websites choose within the min and max.</td></tr>
<tr><th scope="row"><code>privacy.retention.code_days</code></th><td>A whole number from 1 to 7, or <code>[&apos;default&apos; =&gt; …, &apos;min&apos; =&gt; …, &apos;max&apos; =&gt; …]</code></td><td>1</td><td>How long code are kept (in days); websites choose within the min and max.</td></tr>
<tr><th scope="row"><code>privacy.retention.sms_days</code></th><td>A whole number from 7 to 730, or <code>[&apos;default&apos; =&gt; …, &apos;min&apos; =&gt; …, &apos;max&apos; =&gt; …]</code></td><td>90</td><td>How long sms are kept (in days); websites choose within the min and max.</td></tr>
<tr><th scope="row"><code>privacy.retention.assistant_months</code></th><td>A whole number from 2 to 25, or <code>[&apos;default&apos; =&gt; …, &apos;min&apos; =&gt; …, &apos;max&apos; =&gt; …]</code></td><td>13</td><td>How long assistant are kept (in months); websites choose within the min and max.</td></tr>
</tbody>
</table>

<table>
<caption>Page and read caches</caption>
<thead>
<tr><th scope="col">Key</th><th scope="col">Values</th><th scope="col">Default</th><th scope="col">What it does</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>cache.enabled</code></th><td><code>true</code> or <code>false</code></td><td><code>true</code></td><td>Whether pages are kept ready for visitors.</td></tr>
<tr><th scope="row"><code>cache.store</code></th><td><code>files</code>, <code>database</code> or <code>redis</code></td><td><code>database</code></td><td>Where caches are kept. Without a value it follows <code>session.store</code> (<code>files</code> or <code>redis</code>), else <code>database</code>.</td></tr>
<tr><th scope="row"><code>cache.ttl</code></th><td>Seconds, from 60 to 45000</td><td>3600</td><td>How long a page stays ready before it is made again.</td></tr>
<tr><th scope="row"><code>cache.shared_max_age</code></th><td>Seconds, from 0 to 3600</td><td>0</td><td>How long a network that delivers the pages (a CDN) may keep them. 0 keeps pages out of shared caches.</td></tr>
</tbody>
</table>
