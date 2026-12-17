<!-- Generated from the code by core's tools/docs-reference.php: don't edit by hand. -->

<table>
<caption>Permissions, and the built-in roles that have them on a new website</caption>
<thead>
<tr><th scope="col">Permission</th><th scope="col">Name in the admin panel</th><th scope="col">What it allows</th><th scope="col">Built-in roles that have it</th><th scope="col">Can be given to people who sign up</th><th scope="col">Module</th></tr>
</thead>
<tbody>
<tr><th scope="row"><code>security.manage</code></th><td>Manage security</td><td>Turn two-step confirmation on or off for the site.</td><td>Admin</td><td>No</td><td><code>auth</code></td></tr>
<tr><th scope="row"><code>user.invite</code></th><td>Invite people</td><td>Invite people to the site with a role they are allowed to give.</td><td>Admin, Editor</td><td>No</td><td><code>user</code></td></tr>
<tr><th scope="row"><code>user.manage</code></th><td>Manage users</td><td>Change the role of any user, and deactivate accounts.</td><td>Admin</td><td>No</td><td><code>user</code></td></tr>
<tr><th scope="row"><code>admin.access</code></th><td>Use the admin panel</td><td>Sign in to the admin panel.</td><td>Admin, Editor, Contributor</td><td>Yes</td><td><code>rbac</code></td></tr>
<tr><th scope="row"><code>audit.view</code></th><td>View the audit log</td><td>See who changed what, and when.</td><td>Admin</td><td>No</td><td><code>rbac</code></td></tr>
<tr><th scope="row"><code>media.publish</code></th><td>Publish media</td><td>Make uploaded files public.</td><td>Admin, Editor</td><td>No</td><td><code>rbac</code></td></tr>
<tr><th scope="row"><code>media.upload</code></th><td>Upload media</td><td>Add pictures, video, audio and files.</td><td>Admin, Editor, Contributor</td><td>Yes</td><td><code>rbac</code></td></tr>
<tr><th scope="row"><code>menu.manage</code></th><td>Manage menus</td><td>Change the main and footer menus.</td><td>Admin, Editor</td><td>No</td><td><code>rbac</code></td></tr>
<tr><th scope="row"><code>page.archive</code></th><td>Archive pages</td><td>Take pages off the site and keep them.</td><td>Admin, Editor</td><td>No</td><td><code>rbac</code></td></tr>
<tr><th scope="row"><code>page.create</code></th><td>Create pages</td><td>Start new pages.</td><td>Admin, Editor, Contributor</td><td>Yes</td><td><code>rbac</code></td></tr>
<tr><th scope="row"><code>page.delete</code></th><td>Delete pages</td><td>Delete pages for good.</td><td>Admin, Editor</td><td>No</td><td><code>rbac</code></td></tr>
<tr><th scope="row"><code>page.edit.any</code></th><td>Edit any page</td><td>Change pages anyone wrote.</td><td>Admin, Editor</td><td>No</td><td><code>rbac</code></td></tr>
<tr><th scope="row"><code>page.edit.own</code></th><td>Edit own pages</td><td>Change pages they wrote.</td><td>Admin, Editor, Contributor</td><td>Yes</td><td><code>rbac</code></td></tr>
<tr><th scope="row"><code>page.publish</code></th><td>Publish pages</td><td>Approve, publish and unpublish pages.</td><td>Admin, Editor</td><td>No</td><td><code>rbac</code></td></tr>
<tr><th scope="row"><code>page.submit</code></th><td>Submit pages for review</td><td>Send a page to the editors.</td><td>Admin, Editor, Contributor</td><td>Yes</td><td><code>rbac</code></td></tr>
<tr><th scope="row"><code>role.manage</code></th><td>Manage roles</td><td>Create roles and change what they allow.</td><td>Admin</td><td>No</td><td><code>rbac</code></td></tr>
<tr><th scope="row"><code>settings.manage</code></th><td>Manage site settings</td><td>Change the site&apos;s name, profile, branding and other settings.</td><td>Admin</td><td>No</td><td><code>rbac</code></td></tr>
<tr><th scope="row"><code>theme.apply</code></th><td>Apply themes</td><td>Choose the site&apos;s theme.</td><td>Admin</td><td>No</td><td><code>rbac</code></td></tr>
<tr><th scope="row"><code>cache.manage</code></th><td>Manage performance</td><td>See how pages are kept ready and clear the page cache.</td><td>Admin</td><td>No</td><td><code>cache</code></td></tr>
<tr><th scope="row"><code>module.manage</code></th><td>Manage features</td><td>Turn the site’s optional features on and off, and delete their data.</td><td>Admin</td><td>No</td><td><code>features</code></td></tr>
<tr><th scope="row"><code>privacy.manage</code></th><td>Manage privacy</td><td>See what personal data the site keeps and who it is shared with, choose how long it is kept, and answer people’s requests for their data.</td><td>Admin</td><td>No</td><td><code>privacy</code></td></tr>
<tr><th scope="row"><code>analytics.manage</code></th><td>Manage analytics</td><td>Choose how long analytics are kept, and delete them.</td><td>Admin</td><td>No</td><td><code>analytics</code></td></tr>
<tr><th scope="row"><code>analytics.view</code></th><td>View analytics</td><td>See how many people visit the site, what they read and where they come from.</td><td>Admin, Editor</td><td>No</td><td><code>analytics</code></td></tr>
<tr><th scope="row"><code>assistant.manage</code></th><td>Manage the AI assistant</td><td>Choose the AI service, its key, the monthly budget and who may use the assistant.</td><td>Admin</td><td>No</td><td><code>assistant</code></td></tr>
<tr><th scope="row"><code>assistant.use</code></th><td>Use the AI assistant</td><td>Ask the AI assistant for suggestions, which they check before using.</td><td>Admin, Editor, Contributor</td><td>Yes</td><td><code>assistant</code></td></tr>
<tr><th scope="row"><code>sms.manage</code></th><td>Manage text messages</td><td>See the text messages the site sent and its monthly budget, and send a test message.</td><td>Admin</td><td>No</td><td><code>sms</code></td></tr>
</tbody>
</table>
