# Choose how long data is kept

**For:** admins. **You need:** the **Manage privacy** permission.

SightPress deletes old personal data by itself. You choose how long some kinds are kept.

!!! note "Not legal advice"
    This page explains how SightPress works and what the rules are about, in plain words. It isn't legal advice. Ask
    someone who knows data protection law about your own case.

## Change it

1. In the admin menu, open **Site settings**, then **Privacy**. You should see the privacy settings.
2. Under **How long personal data is kept**, choose a time for each kind. "(suggested)" marks the starting point.
3. Choose **Save**. You should see "How long personal data is kept has been saved."

Older records are deleted within a day. This can't be undone. Your Privacy Policy states these times, so the
dashboard then asks you to [review it](review-your-privacy-policy.md).

## What you can choose

| Kind | Suggested | From | To |
| --- | --- | --- | --- |
| Audit log | 24 months | 6 months | 84 months |
| Accounts never confirmed | 7 days | 1 day | 30 days |
| Invitations | 30 days | 1 day | 365 days |
| 6-digit codes | 1 day | 1 day | 7 days |
| Text messages sent | 90 days | 7 days | 730 days |
| Use of the AI assistant | 13 months | 2 months | 25 months |

Whoever runs your websites can allow less (see [`privacy.retention`](../reference/tenant-config.md#privacy)).

Keep things only as long as you have a reason to, and be ready to say what the reason is.

## If something goes wrong

**Old records don't go**
:   The scheduled jobs delete them: tasks that SightPress runs by itself on the server. Ask whoever runs the server
    whether `bin/sightpress schedule:run` runs every minute. They can also delete them now with
    `bin/sightpress site:privacy:purge riverside`.
