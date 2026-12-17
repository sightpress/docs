<!-- Generated from the code by core's tools/docs-reference.php: don't edit by hand. -->

<table>
<caption>Commands of websites (site)</caption>
<thead>
<tr><th scope="col">Command</th><th scope="col">What it does</th><th scope="col">Arguments and options</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>cache:clear</code></th><td>Empties the cache folder, for example after installing or removing a theme or a module.</td><td>None</td></tr>
<tr><th scope="row"><code>schedule:run</code></th><td>Does what is due on every site, such as publishing scheduled pages. Run it once a minute.</td><td>None</td></tr>
<tr><th scope="row"><code>site:archive</code></th><td>Archives a site: visitors are told it is gone, and its data is kept.</td><td><code>&lt;slug&gt;</code> (required): slug of the site.</td></tr>
<tr><th scope="row"><code>site:create</code></th><td>Creates a site: its database, its first admin and its roles. Asks for anything required that is missing.</td><td><ul><li><code>&lt;slug&gt;</code> (required): short name of the site, used in commands and file names: lower-case letters, digits and hyphens, for example demo.</li><li><code>--name=</code>: name of the site, shown to visitors.</li><li><code>--domain=</code> (required): web address of the site, without https://, for example example.org. Separate several with commas.</li><li><code>--url=</code>: address the site is opened at, for the links this command prints.</li><li><code>--owner-type=</code> (required; one of <code>person</code>, <code>organization</code>): who runs the site, a person or an organization.</li><li><code>--locale=</code> (required; default <code>en-GB</code>): language of the site, for example en-GB for British English; several separated by commas, the main one first (en-GB,pt-PT,es).</li><li><code>--timezone=</code> (default <code>UTC</code>): time zone of the site, for example Europe/London.</li><li><code>--db=</code> (not shown as you type): whole database address (DSN), for example postgresql://user:password@db:5432/demo; leave it out to give the pieces one by one.</li><li><code>--db-engine=</code> (required; one of <code>sqlite</code>, <code>mysql</code>, <code>mariadb</code>, <code>postgresql</code>; default <code>sqlite</code>): which database engine does the site use? SQLite keeps everything in one file and needs no database server.</li><li><code>--db-path=</code> (required): where is the SQLite file? A path that does not start with / is inside the sites folder.</li><li><code>--db-host=</code> (required; default <code>localhost</code>): name or address of the database server.</li><li><code>--db-port=</code> (required): port of the database server.</li><li><code>--db-name=</code> (required): name of the database.</li><li><code>--db-user=</code> (required; default <code>sightpress</code>): user name for the database.</li><li><code>--db-password=</code> (not shown as you type): password of that database user (leave it empty if it has none).</li><li><code>--create-db</code>: create the database if it does not exist yet? The database user must be allowed to.</li><li><code>--admin-email=</code> (required): email address of the first admin.</li><li><code>--admin-first-name=</code> (required): first name of the first admin.</li><li><code>--admin-last-name=</code> (required): last name of the first admin.</li><li><code>--without=</code>: optional modules (features) the site starts with off, separated by commas, for example analytics. Its admins can turn them on later.</li><li><code>--domain-registration=</code>: whether the site follows the organisation&apos;s domain registration (tenant, the default) or turns it off (off). It only applies to members-only sites.</li><li><code>--with-demo-content</code>: add demo content for trying SightPress out? That is a page with every kind of block, its media files and an account for each role.</li></ul></td></tr>
<tr><th scope="row"><code>site:db:change</code></th><td>Points a disabled site at another database. Nothing is copied: move the data first.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the disabled site.</li><li><code>--db=</code> (not shown as you type): whole database address (DSN), for example postgresql://user:password@db:5432/demo; leave it out to give the pieces one by one.</li><li><code>--db-engine=</code> (required; one of <code>sqlite</code>, <code>mysql</code>, <code>mariadb</code>, <code>postgresql</code>; default <code>sqlite</code>): which database engine does the site use? SQLite keeps everything in one file and needs no database server.</li><li><code>--db-path=</code> (required): where is the SQLite file? A path that does not start with / is inside the sites folder.</li><li><code>--db-host=</code> (required; default <code>localhost</code>): name or address of the database server.</li><li><code>--db-port=</code> (required): port of the database server.</li><li><code>--db-name=</code> (required): name of the database.</li><li><code>--db-user=</code> (required; default <code>sightpress</code>): user name for the database.</li><li><code>--db-password=</code> (not shown as you type): password of that database user (leave it empty if it has none).</li><li><code>--migrate</code>: run the migrations the new database doesn&apos;t have yet.</li></ul></td></tr>
<tr><th scope="row"><code>site:delete</code></th><td>Deletes a site, softly: it stops answering and its data is kept until site:purge.</td><td><code>&lt;slug&gt;</code> (required): slug of the site.</td></tr>
<tr><th scope="row"><code>site:disable</code></th><td>Turns a site off for a while: visitors get a &quot;temporarily unavailable&quot; page.</td><td><code>&lt;slug&gt;</code> (required): slug of the site.</td></tr>
<tr><th scope="row"><code>site:enable</code></th><td>Turns a site on, so it answers again.</td><td><code>&lt;slug&gt;</code> (required): slug of the site.</td></tr>
<tr><th scope="row"><code>site:list</code></th><td>Lists the sites with their status, domains, language and database.</td><td>None</td></tr>
<tr><th scope="row"><code>site:locale:add</code></th><td>Adds a language to a site, so its pages can be translated into it.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>&lt;locale&gt;</code> (required): language, for example pt-PT for European Portuguese or es for Spanish.</li><li><code>--starter-pages</code>: also write the starter pages in the new language, as drafts to translate and publish.</li></ul></td></tr>
<tr><th scope="row"><code>site:locale:default</code></th><td>Makes one of a site&apos;s languages its main language. The addresses of the pages in both languages change.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>&lt;locale&gt;</code> (required): language, for example pt-PT for European Portuguese or es for Spanish.</li></ul></td></tr>
<tr><th scope="row"><code>site:locale:remove</code></th><td>Removes a language from a site. Its translations are kept, but visitors can no longer reach them.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>&lt;locale&gt;</code> (required): language, for example pt-PT for European Portuguese or es for Spanish.</li><li><code>--yes</code>: yes, remove the language. Its pages stop being reachable until it is added again.</li></ul></td></tr>
<tr><th scope="row"><code>site:migrate</code></th><td>Runs the database migrations a site doesn&apos;t have yet: give a slug, or --all for every site.</td><td><ul><li><code>&lt;slug&gt;</code>: slug of the site (leave out with --all).</li><li><code>--all</code>: migrate every site that isn&apos;t deleted.</li></ul></td></tr>
<tr><th scope="row"><code>site:purge</code></th><td>Removes a deleted site and its files for good. Its database is kept unless you add --drop-database.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the deleted site.</li><li><code>--drop-database</code>: also delete the site&apos;s database. This can&apos;t be undone.</li></ul></td></tr>
<tr><th scope="row"><code>site:registry:check</code></th><td>Checks the site registry (config/sites.php) and says what to fix.</td><td>None</td></tr>
<tr><th scope="row"><code>site:registry:upgrade</code></th><td>Upgrades the site registry (config/sites.php) to the format this version of SightPress reads.</td><td>None</td></tr>
<tr><th scope="row"><code>site:storage:migrate</code></th><td>Copies a site&apos;s files to its bucket, checks them, then switches the site over. Local copies are kept unless you add --delete-source.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>--delete-source</code>: after every file is checked, delete the local copies. This can&apos;t be undone.</li></ul></td></tr>
<tr><th scope="row"><code>site:storage:provision</code></th><td>Creates a site&apos;s cloud bucket, upload rules and CDN at AWS or Cloudflare. Use --dry-run to see the plan first.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>--provider=</code>: aws or cloudflare.</li><li><code>--region=</code>: aWS region, or R2 jurisdiction (eu, us, default). The default follows the site&apos;s time zone.</li><li><code>--bucket=</code>: name of the bucket.</li><li><code>--domain=</code>: cloudflare only: host name for a separate public bucket.</li><li><code>--dry-run</code>: print the plan. Nothing is created and no provider is contacted.</li></ul></td></tr>
<tr><th scope="row"><code>site:storage:s3</code></th><td>Connects a site to an S3-compatible bucket. Its files stay where they are until you run site:storage:migrate.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>--bucket=</code>: name of the bucket.</li><li><code>--region=</code>: region of the bucket, for example eu-west-2.</li><li><code>--endpoint=</code>: address of the provider, if it is not AWS.</li><li><code>--prefix=</code>: folder inside the bucket. The default is sites/ and the site id.</li><li><code>--path-style</code>: put the bucket name in the path of the address (MinIO needs this).</li></ul></td></tr>
<tr><th scope="row"><code>translations:check</code></th><td>Checks interface translations: language files are complete, region files hold only differences.</td><td><ul><li><code>&lt;path&gt;</code>: folder of the translations, or of the package they are in; leave it out to check the ones in use.</li><li><code>--report</code>: also say how much of each file a fluent speaker has reviewed.</li><li><code>--final</code>: fail when a language or region that is offered is not reviewed completely.</li></ul></td></tr>
</tbody>
</table>

<table>
<caption>Commands of sign-in (auth)</caption>
<thead>
<tr><th scope="col">Command</th><th scope="col">What it does</th><th scope="col">Arguments and options</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>site:user:create-admin</code></th><td>Creates an admin on a site and prints the setup code they choose their password with.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>--email=</code> (required): email address of the admin.</li><li><code>--first-name=</code> (required): first name of the admin.</li><li><code>--last-name=</code> (required): last name of the admin.</li><li><code>--url=</code>: address of the site the printed page starts with (default: https:// and the first domain).</li><li><code>--phone=</code>: mobile number of the admin, for text messages and two-step confirmation, for example +447700900123. You confirm it is theirs: no code is sent.</li></ul></td></tr>
<tr><th scope="row"><code>site:user:phone:reset</code></th><td>Removes the mobile number of an account (after a lost phone), so its owner can add a new one.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>&lt;email&gt;</code> (required): email address of the account.</li></ul></td></tr>
</tbody>
</table>

<table>
<caption>Commands of people (people)</caption>
<thead>
<tr><th scope="col">Command</th><th scope="col">What it does</th><th scope="col">Arguments and options</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>site:role:create</code></th><td>Creates a role on a site, optionally with permissions.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>&lt;role&gt;</code> (required): name of the new role: lower-case letters, digits and &quot;_&quot;, for example shop_staff.</li><li><code>--label=</code>: name people see, for example &quot;Shop staff&quot; (default: made from the role name).</li><li><code>--permissions=</code>: permissions, separated by commas, for example page.create,media.upload (default: none).</li></ul></td></tr>
<tr><th scope="row"><code>site:role:delete</code></th><td>Deletes a role that nobody on the site has.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>&lt;role&gt;</code> (required): name of the role, as site:role:list shows it, for example editor.</li></ul></td></tr>
<tr><th scope="row"><code>site:role:grant</code></th><td>Gives a role on a site one more permission.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>&lt;role&gt;</code> (required): name of the role, as site:role:list shows it, for example editor.</li><li><code>&lt;permission&gt;</code> (required): permission, for example page.publish.</li></ul></td></tr>
<tr><th scope="row"><code>site:role:list</code></th><td>Lists the roles of a site, with their permissions and how many people have each one.</td><td><code>&lt;slug&gt;</code> (required): slug of the site.</td></tr>
<tr><th scope="row"><code>site:role:revoke</code></th><td>Takes a permission away from a role on a site.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>&lt;role&gt;</code> (required): name of the role, as site:role:list shows it, for example editor.</li><li><code>&lt;permission&gt;</code> (required): permission, for example page.publish.</li></ul></td></tr>
</tbody>
</table>

<table>
<caption>Commands of files and media (media)</caption>
<thead>
<tr><th scope="col">Command</th><th scope="col">What it does</th><th scope="col">Arguments and options</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>site:media:import</code></th><td>Adds files of any size from this server to a site&apos;s media library.</td><td><ul><li><code>&lt;site&gt;</code> (required): slug of the site.</li><li><code>--recursive</code>: also import the files inside folders.</li><li><code>--publish</code>: publish the new files straight away.</li><li><code>--alt=</code>: alt text for the new pictures.</li><li><code>--locale=</code>: language of the alt text. The default is the site&apos;s main language.</li><li><code>--memory-limit=</code>: memory for this run, for very large pictures, for example 2G.</li><li><code>&lt;paths&gt;…</code> (required): files or folders on this server.</li></ul></td></tr>
<tr><th scope="row"><code>site:media:limits</code></th><td>Shows or changes the largest files a site accepts, up to the limit set for the whole install.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>--image=</code>: largest picture, for example 20M.</li><li><code>--video=</code>: largest video, for example 1G.</li><li><code>--audio=</code>: largest audio file, for example 200M.</li><li><code>--document=</code>: largest document, for example 50M.</li><li><code>--pixels=</code>: most pixels in a picture (width × height), for example 25000000.</li><li><code>--reset</code>: goes back to the limits of the whole install; other values given are then applied.</li></ul></td></tr>
<tr><th scope="row"><code>site:media:uploads</code></th><td>Lists the large uploads in progress on a site, or removes the abandoned ones.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>--purge-expired</code>: removes uploads idle for 24 hours and records of uploads finished 7 days ago.</li></ul></td></tr>
<tr><th scope="row"><code>site:storage:cdn</code></th><td>Shows, sets or removes the CDN address that delivers a site&apos;s files.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>--url=</code>: the CDN address, for example https://cdn.example.org.</li><li><code>--remove</code>: stop using a CDN: the site delivers its files itself.</li></ul></td></tr>
<tr><th scope="row"><code>system:check</code></th><td>Checks the server&apos;s upload and input limits and says which settings to change.</td><td><ul><li><code>--site=</code>: check against the limits of this site (its slug), and count the uploads refused for it.</li><li><code>--probe-url=</code>: send test requests to this address to find the web server&apos;s real limit, for example http://nginx.</li><li><code>--recommend</code>: print the server values the sites&apos; limits need.</li></ul></td></tr>
</tbody>
</table>

<table>
<caption>Commands of themes (theme)</caption>
<thead>
<tr><th scope="col">Command</th><th scope="col">What it does</th><th scope="col">Arguments and options</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>site:theme:apply</code></th><td>Applies an installed theme to a site, after checking its contrast and templates.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>&lt;theme&gt;</code> (required): id of the theme, as theme:list shows it.</li></ul></td></tr>
<tr><th scope="row"><code>theme:list</code></th><td>Lists the installed themes, whether sites may use them, and the sites that use each.</td><td>None</td></tr>
<tr><th scope="row"><code>theme:preview</code></th><td>Writes a theme&apos;s preview page as a static folder, and optionally its screenshots.</td><td><ul><li><code>&lt;theme&gt;</code> (required): the theme: &quot;default&quot;, or the folder of a theme (the one with theme.json).</li><li><code>--out=</code>: folder to write the preview to (default: build/theme-preview/&lt;theme id&gt;).</li><li><code>--locale=</code> (default <code>en-GB</code>): language of the preview page (default: en-GB).</li><li><code>--screenshot</code>: also take the screenshots (needs Node.js and Playwright&apos;s Chromium).</li></ul></td></tr>
<tr><th scope="row"><code>theme:publish-assets</code></th><td>Writes the preview page and screenshots of every installed theme to the public folder, for the theme picker.</td><td><code>--no-screenshot</code>: write only the preview pages, without screenshots.</td></tr>
<tr><th scope="row"><code>theme:validate</code></th><td>Checks a theme as it is checked before it is applied, and says what to fix.</td><td><ul><li><code>&lt;theme&gt;</code>: id of an installed theme, or the folder of a theme; leave it out to check every installed theme.</li><li><code>--axe</code>: also scan the theme&apos;s preview page with axe (needs Node.js and Playwright&apos;s Chromium).</li></ul></td></tr>
</tbody>
</table>

<table>
<caption>Commands of branding (branding)</caption>
<thead>
<tr><th scope="col">Command</th><th scope="col">What it does</th><th scope="col">Arguments and options</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>site:branding:regenerate</code></th><td>Makes the generated logo, icon and share image again from the site&apos;s name; uploaded pictures stay.</td><td><code>&lt;slug&gt;</code> (required): slug of the site.</td></tr>
<tr><th scope="row"><code>site:branding:reset</code></th><td>Goes back to the generated logo, icon or share image (all three unless some are named).</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>--logo</code>: reset the logo.</li><li><code>--icon</code>: reset the icon.</li><li><code>--share-image</code>: reset the share image.</li></ul></td></tr>
<tr><th scope="row"><code>site:branding:set</code></th><td>Uses picture files for a site&apos;s logo, icon or share image.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>--logo=</code>: logo: an SVG, PNG, JPEG or WebP file, from 1:1 to 8:1 wide.</li><li><code>--logo-alt=</code>: what the logo says or shows, for screen readers (default: the site name).</li><li><code>--icon=</code>: icon: a square PNG, JPEG or WebP file of at least 512 × 512 pixels.</li><li><code>--share-image=</code>: share image: a PNG, JPEG or WebP file of 1200 × 630 pixels (or larger, same proportions).</li><li><code>--share-image-alt=</code>: what the share image shows, for screen readers (default: the site name).</li></ul></td></tr>
</tbody>
</table>

<table>
<caption>Commands of search engines and AI readers (seo)</caption>
<thead>
<tr><th scope="col">Command</th><th scope="col">What it does</th><th scope="col">Arguments and options</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>site:seo:check</code></th><td>Checks what search engines will find on a site: titles, descriptions and pages left out.</td><td><code>&lt;slug&gt;</code> (required): slug of the site.</td></tr>
</tbody>
</table>

<table>
<caption>Commands of performance (cache)</caption>
<thead>
<tr><th scope="col">Command</th><th scope="col">What it does</th><th scope="col">Arguments and options</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>site:cache:clear</code></th><td>Clears a site&apos;s page cache on every server, so every page is made again on its next visit.</td><td><code>&lt;slug&gt;</code> (required): slug of the site.</td></tr>
</tbody>
</table>

<table>
<caption>Commands of optional features (features)</caption>
<thead>
<tr><th scope="col">Command</th><th scope="col">What it does</th><th scope="col">Arguments and options</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>site:module:disable</code></th><td>Turns an optional module (feature) off for a site; its data is kept unless --purge-data is given.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>&lt;module&gt;</code> (required): id of the module, as site:module:list shows it, for example acme.events.</li><li><code>--purge-data</code>: also delete the module&apos;s data from the site&apos;s database, for good.</li></ul></td></tr>
<tr><th scope="row"><code>site:module:enable</code></th><td>Turns an optional module (feature) on for a site, after running its database migrations.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>&lt;module&gt;</code> (required): id of the module, as site:module:list shows it, for example acme.events.</li></ul></td></tr>
<tr><th scope="row"><code>site:module:list</code></th><td>Lists the optional modules (features) of a site and whether each one is on.</td><td><code>&lt;slug&gt;</code> (required): slug of the site.</td></tr>
</tbody>
</table>

<table>
<caption>Commands of privacy (privacy)</caption>
<thead>
<tr><th scope="col">Command</th><th scope="col">What it does</th><th scope="col">Arguments and options</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>site:privacy:purge</code></th><td>Deletes the personal data a site keeps longer than its retention (schedule:run does it once a day).</td><td><code>&lt;slug&gt;</code> (required): slug of the site.</td></tr>
<tr><th scope="row"><code>site:privacy:reapply-erasures</code></th><td>After restoring a backup, deletes again the accounts that were deleted since it was made.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>--from=</code>: a copy of the site&apos;s privacy/erasures.jsonl, when its storage was restored from a backup too.</li><li><code>--include-uncertain</code>: also delete accounts whose email address differs from the deleted one&apos;s, or can&apos;t be compared.</li></ul></td></tr>
<tr><th scope="row"><code>site:privacy:report</code></th><td>Prints a site&apos;s record of processing: what it keeps about people, why, how long, and who else gets it.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>--format=</code>: text (default), csv or json.</li></ul></td></tr>
<tr><th scope="row"><code>site:user:erase</code></th><td>Deletes an account of a site after the waiting time, or at once. What the person wrote stays, under &quot;Former user&quot;.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>&lt;email&gt;</code> (required): email address of the account.</li><li><code>--now</code>: delete it at once. This can&apos;t be undone.</li><li><code>--cancel</code>: cancel a deletion that is waiting.</li></ul></td></tr>
<tr><th scope="row"><code>site:user:export</code></th><td>Writes a ZIP with everything a site keeps about one account (the same as Download your data).</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>&lt;email&gt;</code> (required): email address of the account.</li><li><code>--output=</code>: where to write the ZIP file (default: &lt;site&gt;-account-&lt;id&gt;-data.zip in the current folder).</li></ul></td></tr>
</tbody>
</table>

<table>
<caption>Commands of site search (search, optional)</caption>
<thead>
<tr><th scope="col">Command</th><th scope="col">What it does</th><th scope="col">Arguments and options</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>site:search</code></th><td>Searches a site the way a visitor would, and lists the first results.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>&lt;text&gt;</code> (required): what to search for.</li><li><code>--locale=</code>: search in this language of the site, for example pt-PT; the main language by default.</li><li><code>--members</code>: search as someone signed in, who also finds members-only pages.</li></ul></td></tr>
<tr><th scope="row"><code>site:search:reindex</code></th><td>Builds the search index of a site again from its published pages (and what other modules add to search).</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>--locale=</code>: only this language of the site, for example pt-PT.</li></ul></td></tr>
<tr><th scope="row"><code>site:search:status</code></th><td>Shows how many documents the search index of a site holds in each language, and whether it needs to be built again.</td><td><code>&lt;slug&gt;</code> (required): slug of the site.</td></tr>
</tbody>
</table>

<table>
<caption>Commands of analytics (analytics, optional)</caption>
<thead>
<tr><th scope="col">Command</th><th scope="col">What it does</th><th scope="col">Arguments and options</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>site:analytics:purge</code></th><td>Deletes a site&apos;s analytics from before a day (by default, what is older than the site keeps them).</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>--before=</code>: delete everything before this day, as YYYY-MM-DD in the site&apos;s time zone (default: older than the retention).</li></ul></td></tr>
<tr><th scope="row"><code>site:analytics:report</code></th><td>Shows a site&apos;s analytics for a range of days: visitors, pages, sources, languages, devices, searches, pages not found and bots.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>--from=</code>: first day, as YYYY-MM-DD in the site&apos;s time zone (default: 30 days ago).</li><li><code>--to=</code>: last day, as YYYY-MM-DD (default: today).</li><li><code>--report=</code>: which report: summary, daily, pages, sources, languages, devices, searches, searches-without-results, not-found, bots, or all (default: summary).</li><li><code>--format=</code>: table, csv or json (default: table).</li></ul></td></tr>
</tbody>
</table>

<table>
<caption>Commands of the AI assistant (assistant, optional)</caption>
<thead>
<tr><th scope="col">Command</th><th scope="col">What it does</th><th scope="col">Arguments and options</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>assistant:ask</code></th><td>Asks a site&apos;s AI assistant a question and prints the answer.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>&lt;question&gt;</code> (required): your question.</li></ul></td></tr>
<tr><th scope="row"><code>site:assistant:disable</code></th><td>Turns the AI assistant off for a site; with --remove-key it also forgets the site&apos;s API key.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>--remove-key</code>: also forget the site&apos;s API key.</li></ul></td></tr>
<tr><th scope="row"><code>site:assistant:set</code></th><td>Chooses the AI service and model of a site&apos;s assistant, and reads its API key from standard input with --key-stdin.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>--provider=</code> (required): aI service: anthropic, openai, mistral or openai_compatible (or a module&apos;s).</li><li><code>--model=</code> (required): model of the AI service.</li><li><code>--base-url=</code>: address of an OpenAI-compatible service, for example https://ai.example.org/v1.</li><li><code>--key-stdin</code>: read the API key from standard input (the first line), for example: printf %s &quot;$KEY&quot; | bin/sightpress site:assistant:set ….</li></ul></td></tr>
<tr><th scope="row"><code>site:assistant:test</code></th><td>Tries the connection of a site&apos;s AI assistant with a tiny request.</td><td><code>&lt;slug&gt;</code> (required): slug of the site.</td></tr>
<tr><th scope="row"><code>site:assistant:usage</code></th><td>Shows the tokens a site&apos;s AI assistant used in a month, per task, and the monthly budget.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>--month=</code>: month as YYYY-MM, in UTC (default: this month).</li></ul></td></tr>
</tbody>
</table>

<table>
<caption>Commands of text messages (sms, optional)</caption>
<thead>
<tr><th scope="col">Command</th><th scope="col">What it does</th><th scope="col">Arguments and options</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>site:sms:disable</code></th><td>Turns text messages off for a site. Phone numbers stay on the accounts, but nothing is sent.</td><td><code>&lt;slug&gt;</code> (required): slug of the site.</td></tr>
<tr><th scope="row"><code>site:sms:enable</code></th><td>Turns text messages on for a site: phone numbers, text notifications and phone sign-in. Needs a provider.</td><td><code>&lt;slug&gt;</code> (required): slug of the site.</td></tr>
<tr><th scope="row"><code>site:sms:remove</code></th><td>Removes the text message provider and key of a site.</td><td><code>&lt;slug&gt;</code> (required): slug of the site.</td></tr>
<tr><th scope="row"><code>site:sms:set</code></th><td>Sets up the text message provider of a site, and reads its key from standard input with --key-stdin.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>--provider=</code> (required): text message provider: twilio (or a module&apos;s).</li><li><code>--account=</code>: account or key id: for Twilio, the account SID.</li><li><code>--sender=</code>: who messages come from: a number such as +447700900123, or a name of 3 to 11 letters and digits.</li><li><code>--region=</code>: the provider&apos;s region, for providers that have regions.</li><li><code>--budget=</code>: message parts the site may send each month (0 = no limit); empty for your organisation&apos;s.</li><li><code>--daily-cap=</code>: message parts the site may send each day, after which sending stops until midnight UTC and its admins are told (0 = no cap); empty for your organisation&apos;s.</li><li><code>--key-stdin</code>: read the key from standard input (the first line), for example: printf %s &quot;$KEY&quot; | bin/sightpress site:sms:set ….</li></ul></td></tr>
<tr><th scope="row"><code>site:sms:test</code></th><td>Sends a test text message from a site, to check its provider works.</td><td><ul><li><code>&lt;slug&gt;</code> (required): slug of the site.</li><li><code>--to=</code> (required): mobile number to send it to, for example +447700900123.</li></ul></td></tr>
</tbody>
</table>
