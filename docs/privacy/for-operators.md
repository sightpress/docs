# Privacy and GDPR for operators

**For:** whoever runs the server. **You need:** access to the server's command line, and the `.env` file where its
settings are kept.

If you run SightPress for others, the website owners are the **controllers**. You are their **processor**: you handle
personal data for them, as they tell you. If you run your own website, you are the controller, so the
[guide for website owners](for-site-owners.md) is for you too.

!!! note "Not legal advice"
    This page explains how SightPress works and what the rules are about, in plain words. It isn't legal advice. Ask
    someone who knows data protection law about your own case.

## An agreement with each owner

The law asks for a written contract between a controller and a processor (Article 28 of the GDPR). Here is a starting
point in plain words. Have it checked before you use it.

> **Data processing agreement**
>
> 1. **Who.** (Owner) is the controller. (Operator) is the processor.
> 2. **What.** The processor hosts and looks after the controller's website. It handles the kinds of data in the website's
>    record of processing, about the people with an account and those who write to the website, for as long as it hosts the
>    website.
> 3. **Instructions.** The processor uses the data only to do this, as the controller tells it in writing, unless the law
>    requires otherwise. It says so if it believes an instruction breaks the law.
> 4. **Confidentiality.** Everyone with access has promised to keep the data confidential.
> 5. **Security.** The processor keeps the software and server up to date, encrypts connections and backups, limits who has
>    access, and tests that backups can be restored.
> 6. **Other processors.** The processor uses the companies in the attached list. It tells the controller before it adds one,
>    so that the controller can object, and has the same promises from each.
> 7. **Transfers.** Data stays in (the UK / the EU) unless the controller agrees and the law's safeguards are in place.
> 8. **People's rights.** The processor helps the controller to answer requests in time.
> 9. **Breaches.** The processor tells the controller within (24 hours) of knowing about a breach, with what it knows.
> 10. **Help.** It helps with impact assessments and with the supervisory authority.
> 11. **The end.** It gives the data back or deletes it, as the controller chooses, and deletes the backups within (90 days).
> 12. **Proof.** It shows the controller what it needs to check all this, and allows audits.

## Choose UK or EU regions

- Host the server, its database and its backups in the UK or the EU.
- For cloud storage, `bin/sightpress site:storage:provision` suggests London for UK websites on AWS, and an EU region or
  jurisdiction for the rest of Europe. Any other choice is named as a transfer in the policy.
- SightPress doesn't know where a CDN (a content delivery network, which sends files from servers near each visitor)
  keeps data, so the policy says that it isn't stated.

## Set up the scheduled jobs and the keys

- Run `bin/sightpress schedule:run` every minute. Without it, nothing is deleted, no download is prepared and no
  account is erased.
- Set **`PRIVACY_ERASURE_KEY`** to at least 32 random characters. It is the key of the list of deleted accounts. Keep
  it with the keys of your backups, and don't change it.
- `privacy.erasure_grace_days` and `privacy.retention` are in the
  [tenant configuration](../reference/tenant-config.md#privacy).
- `bin/sightpress system:check` says when the key has changed.

## Web server and application logs

SightPress keeps names, addresses and numbers out of its own log. Your web server's log has internet addresses, which are
personal data.

- Keep web server logs for a short time, such as 14 to 30 days, and say so in the policy.
- Rotate the application log (`log.path`) too.
- Limit who can read them.

With logrotate, for example:

```text
/var/log/nginx/*.log {
    daily
    rotate 14
    compress
    missingok
    notifempty
}
```

## Backups

Backups still hold people's data after it is deleted from the website. That is allowed if two things are true: you keep
backups for a fixed, short time, and nobody who was deleted comes back when you restore one.

- Encrypt them, keep them in the UK or the EU, and delete them after a fixed time, such as 30 days.
- Back up the database and the website's files.
- Copy `privacy/erasures.jsonl` from each website's storage to another place every day. It holds no names.

After restoring a backup, **before** you open the website again:

```sh
bin/sightpress site:migrate
bin/sightpress site:privacy:reapply-erasures riverside
```

This deletes again the accounts that were deleted after the backup was made. If you restored the website's files too,
give it your copy of the list:

```sh
bin/sightpress site:privacy:reapply-erasures riverside --from=/safe/place/erasures.jsonl
```

If it isn't sure about an account, it lists it and doesn't delete it. This happens when the address differs from the
deleted one's, or when the key has changed. Check each one, then run the command again with `--include-uncertain`.

## People's requests

The owner answers them, and you may have to help:

| To do | Command |
| --- | --- |
| Give someone their data | `site:user:export <site> <email> --output=<file>` |
| Delete someone | `site:user:erase <site> <email>` (`--now`, `--cancel`) |
| Delete old data now | `site:privacy:purge <site>` |
| Print the record of processing | `site:privacy:report <site> --format=csv` |

## If there is a breach

A breach is when personal data is lost, changed, seen or sent where it shouldn't be. The controller must tell the
supervisory authority **within 72 hours** of knowing, unless there is unlikely to be a risk to people. If the risk is
high, the controller must tell the people too.

1. **Stop it.** Change passwords and keys, and turn off the account, the feature or the website
   (`bin/sightpress site:disable riverside`).
2. **Keep proof.** Copy the logs and the database before you clean up. In the admin, **Audit log → Download the whole log as a
   CSV file** shows who changed what.
3. **Tell the owner** at once, even if you don't know everything yet. Write down when you found out.
4. **Find out** what data, whose, how many people, for how long, and who may have it. The record of processing says what the
   website keeps.
5. **The owner decides** whether to tell the authority and the people, and how. The notice says:
   what happened, what data and how many people, what it can lead to, what has been done, and whom to contact. What
   isn't known yet can follow later.
6. **Sign everyone out** if sign-ins may be known. Ask people to change their password, which ends their other sessions.
7. **Write it down** even if nobody had to be told: what happened, its effects and what you did.
8. **Repair the cause**, and check that it can't happen again.

In the UK the authority is the [ICO](https://ico.org.uk/for-organisations/report-a-breach/). In the EU it is usually the one of
the country the owner is in.

## What SightPress can't do for you

- Contact form messages are in the owner's mailbox.
- A feature whose package was removed from the server leaves its tables behind, and nobody can erase people from them. Delete
  a feature's data before you remove it.
- A half-finished sign-in can hold someone's address. With sign-ins kept in files or in Redis, it ends by itself
  after the idle timeout. With sign-ins kept in the database, it is deleted with the account.
