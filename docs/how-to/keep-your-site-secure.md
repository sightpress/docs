# Keep your website secure

**For:** everyone with an account. The parts marked **(admins)** are for the website's admins. **You need:** an
account on a SightPress website. For the admin parts: the **Manage security** permission to turn on two-step
confirmation, **Manage users** to change roles, and **View the audit log** to read the audit log.

SightPress does a lot to protect your website by itself. It limits how often someone can guess a password, never
sends links in its emails, and keeps drafts and members-only pages away from the public. A few habits do the rest.

## Use a strong password

1. Use a password of **at least 12 characters**. A few unrelated words make a strong password that is easy to
   remember, such as `kettle orbit violin harbour`. The rules of your website are written under the password field.
2. Use a different password for every website. A **password manager** remembers them for you; most work with screen
   readers.
3. Never tell anyone your password, not even an admin. Nobody from SightPress or your website will ask for it.

If you think someone knows your password, [change it](change-your-email-or-password.md) straight away. Changing it
signs you out everywhere else.

## Never share a code

SightPress never sends you a link to sign in or to reset your password: it sends a 6-digit code that you type on the
website yourself. A message with a link that claims to come from your website is fake. Never give a code to anyone,
even if they say they are from your website. See [Codes we send you](codes-we-send-you.md).

## If you are asked to wait

SightPress counts how often someone tries a password or a code, and how often they ask for a code. After a few wrong
tries in a short time it says, for example, "You have tried to sign in too many times. Wait 15 minutes and try
again." This stops someone guessing your password.

- Wait the time it says, then try again carefully. Your account is not locked or changed.
- A code stops working after 5 wrong tries, even if the right digits come after that: ask for a new one.
- If someone else tries to guess your password, you may be asked to wait too. Your password is still safe. If it
  happens often, tell an admin, and [change your password](change-your-email-or-password.md) if you think someone
  knows it.

From version 0.7, the tries are counted per account and per internet address, on every server of the website
together. If many people at one office are asked to wait at the same time, tell whoever runs your installation. They
may need to name the proxy your website sits behind: a proxy is a server that passes visitors on to SightPress (see
[What operators must do](../security/operators.md#name-your-proxies)).

## Turn on two-step confirmation (admins)

With two-step confirmation, important changes, such as changing a password or someone's role, need a code sent to
your phone. A stolen password alone is then not enough to take over the website.

1. [Add your mobile number](add-your-mobile-number.md).
2. Turn it on under **Site settings → Security**. [Confirm important changes](confirm-important-changes.md) shows
   each step.

It needs text messages, which whoever runs your installation [sets up](set-up-text-messages.md). Your organisation may
have turned two-step confirmation on for every website already.

## Give each person the lowest role they need (admins)

Each role lets people do more:

- **Member**: reads members-only pages.
- **Contributor**: writes pages, which need approval.
- **Editor**: checks and publishes pages, and invites contributors.
- **Admin**: can do everything, including changing roles and settings.

Give each person the lowest role that lets them do their work. If none fits,
[create a custom role](create-a-custom-role.md). The
[roles and permissions reference](../reference/roles-and-permissions.md) lists what each role can do.

Check who has which role every few months, and whenever someone leaves:

1. Choose **People** in the admin menu. You should see a table of everyone with an account and their role.
2. Choose a person's name.
3. To give them less, under **Change role** choose another role, then **Change role**.
4. If they no longer need an account, choose **Deactivate account**. They can't sign in from that moment, and their
   pages stay.

Keep **two admins**, so one can help if the other is locked out or away: nobody can change their own role or
deactivate themselves.

## Look at the audit log (admins)

The **Audit log** in the admin menu shows who changed what, and when: new accounts, roles, settings and pages. Look
at it from time to time, and whenever something seems wrong.

## Keep SightPress up to date

New versions fix problems, including security problems, and only the latest version gets those fixes. Ask whoever
runs your installation to [update SightPress](update-sightpress.md) when a new version comes out. If that is you, see
[What operators must do](../security/operators.md).

## Add only modules and themes you trust

A module adds a feature and a theme changes how pages look. Both come from their authors, not from SightPress, so
install only those from people or organisations you trust. See [Add a module](add-a-module.md) and
[Install and change a theme](install-and-change-a-theme.md).

## If something seems wrong

For example a page you didn't change, a person you don't know in **People**, or a code you didn't ask for:

1. [Change your password](change-your-email-or-password.md).
2. If you are an admin, deactivate any account you don't recognise.
3. Tell whoever runs your installation. They can follow
   [If there is a breach](../privacy/for-operators.md#if-there-is-a-breach).
4. If you think SightPress itself has a fault, [report a security problem](report-a-security-problem.md).
