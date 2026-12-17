<!-- Generated from the code by core's tools/docs-reference.php: don't edit by hand. -->

<table>
<caption>Actions the audit log records</caption>
<thead>
<tr><th scope="col">Action</th><th scope="col">What the entry says (… is filled in)</th><th scope="col">Kind of item</th><th scope="col">Recorded in</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>analytics.deleted</code></th><td>Deleted all analytics data.</td><td><code>settings</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>assistant.used</code></th><td>Depends on the change</td><td><code>assistant</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>cache.cleared</code></th><td>Cleared the page cache.</td><td><code>site</code></td><td><code>src/Cache/PageCacheClearing.php</code></td></tr>
<tr><th scope="row"><code>feature.data_deleted</code></th><td>Deleted the data of ….</td><td><code>feature</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>feature.disabled</code></th><td>Turned off ….</td><td><code>feature</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>feature.enabled</code></th><td>Turned on ….</td><td><code>feature</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>media.changed</code></th><td>Changed the … of ….</td><td><code>media</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>media.deleted</code></th><td>Deleted “…”.</td><td><code>media</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>media.uploaded</code></th><td>Uploaded ….</td><td><code>media</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>menu.added</code></th><td>…: … ….</td><td><code>menu</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>menu.changed</code></th><td>…: … ….</td><td><code>menu</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>menu.indented</code></th><td>…: … ….</td><td><code>menu</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>menu.moved_down</code></th><td>…: … ….</td><td><code>menu</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>menu.moved_up</code></th><td>…: … ….</td><td><code>menu</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>menu.outdented</code></th><td>…: … ….</td><td><code>menu</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>menu.removed</code></th><td>…: … ….</td><td><code>menu</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>page.approve</code></th><td>Approved ….</td><td><code>page</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>page.archive</code></th><td>Archived ….</td><td><code>page</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>page.cloned</code></th><td>Copied … as ….</td><td><code>page</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>page.created</code></th><td>Started the page ….</td><td><code>page</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>page.moved</code></th><td>Moved ….</td><td><code>page</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>page.publish</code></th><td>Published ….</td><td><code>page</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>page.purged</code></th><td>Deleted “…” for good….</td><td><code>page</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>page.reject</code></th><td>Sent … back to draft.</td><td><code>page</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>page.restore</code></th><td>Restored … as a draft.</td><td><code>page</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>page.revision_restored</code></th><td>Restored the … text of … from revision … (now revision …).</td><td><code>page</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>page.saved</code></th><td>Saved … (revision …).</td><td><code>page</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>page.schedule_failed</code></th><td>Depends on the change</td><td><code>page</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>page.scheduled</code></th><td>Depends on the change</td><td><code>page</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>page.submit</code></th><td>Sent … for review.</td><td><code>page</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>page.translation_drafted</code></th><td>Depends on the change</td><td><code>page</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>page.translation_published</code></th><td>Depends on the change</td><td><code>page</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>page.trash</code></th><td>Put … in the trash.</td><td><code>page</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>page.unpublish</code></th><td>Unpublished ….</td><td><code>page</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>page.untrash</code></th><td>Took … out of the trash.</td><td><code>page</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>privacy.erased</code></th><td>Erased an account. What it wrote stays under “Former user”.</td><td><code>user</code></td><td><code>src/Privacy/Erasure/PersonEraser.php</code></td></tr>
<tr><th scope="row"><code>privacy.erasure_cancelled</code></th><td>Cancelled the deletion of an account.</td><td><code>user</code></td><td><code>src/Privacy/Erasure/Erasures.php</code></td></tr>
<tr><th scope="row"><code>privacy.erasure_refused</code></th><td>Didn’t delete an account: no other admin can sign in.</td><td><code>user</code></td><td><code>src/Privacy/Erasure/Erasures.php</code></td></tr>
<tr><th scope="row"><code>privacy.erasure_requested</code></th><td>Depends on the change</td><td><code>user</code></td><td><code>src/Privacy/Erasure/Erasures.php</code></td></tr>
<tr><th scope="row"><code>privacy.export_downloaded</code></th><td>Downloaded a copy of an account’s data.</td><td><code>user</code></td><td><code>src/Privacy/Export/DataExports.php</code></td></tr>
<tr><th scope="row"><code>privacy.export_requested</code></th><td>Depends on the change</td><td><code>user</code></td><td><code>src/Privacy/Export/DataExports.php</code></td></tr>
<tr><th scope="row"><code>privacy.exported</code></th><td>Wrote a download of the data of an account from the command line.</td><td><code>user</code></td><td><code>src/Privacy/Export/DataExports.php</code></td></tr>
<tr><th scope="row"><code>privacy.purged</code></th><td>Depends on the change</td><td><code>privacy</code></td><td><code>src/Privacy/PrivacyPurge.php</code></td></tr>
<tr><th scope="row"><code>redirect.added</code></th><td>Depends on the change</td><td><code>redirect</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>redirect.removed</code></th><td>Depends on the change</td><td><code>redirect</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>role.created</code></th><td>Created the role “…”….</td><td><code>role</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>role.deleted</code></th><td>Deleted the role “…”.</td><td><code>role</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>role.permissions_changed</code></th><td>Depends on the change</td><td><code>role</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>role.renamed</code></th><td>Renamed the role “…” to “…”.</td><td><code>role</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>security.confirm_failed</code></th><td>Depends on the change</td><td><code>user</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>security.confirmed</code></th><td>Depends on the change</td><td><code>user</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>settings.changed</code></th><td>Changed the site settings: ….</td><td><code>settings</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>sms.opted_in</code></th><td>Depends on the change</td><td><code>sms</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>sms.opted_out</code></th><td>Depends on the change</td><td><code>sms</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>sms.tested</code></th><td>Depends on the change</td><td><code>sms</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>theme.applied</code></th><td>Applied the theme ….</td><td><code>theme</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>theme.colours_changed</code></th><td>Changed the colours of the theme ….</td><td><code>theme</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>theme.colours_reset</code></th><td>Went back to the colours of the theme ….</td><td><code>theme</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>user.changed</code></th><td>Changed the … of ….</td><td><code>user</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>user.registered</code></th><td>Depends on the change</td><td><code>user</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
<tr><th scope="row"><code>user.role_changed</code></th><td>Changed the role of … from … to ….</td><td><code>user</code></td><td><code>src/Audit/AuditRecorder.php</code></td></tr>
</tbody>
</table>
