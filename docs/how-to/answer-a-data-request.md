# Answer a data request

**For:** admins. **You need:** the **Manage users** or the **Manage privacy** permission. Some steps use the
command line, which needs access to the server.

People can ask to see, correct, copy or delete what your website keeps about them. Under UK and EU law you usually have
**one month** to answer. This guide shows the tools.

!!! note "Not legal advice"
    This page explains how SightPress works and what the rules are about, in plain words. It isn't legal advice. Ask
    someone who knows data protection law about your own case.

## First, make sure who is asking

If someone asks from their account, you know who it is. If they ask by email or phone, ask them to sign in and use
**My account**, or check in another way before you send anything. Don't ask for more information than you need.

## They want to see or copy their data

People with an account can [download it themselves](download-your-data.md). To do it for them:

1. Choose **People**, then the person.
2. Choose **Data the site keeps about …**. You should see the person's **Data** screen.
3. Choose **Prepare a download of the data of …**. You get an email when it is ready.
4. Download the ZIP file from the same screen, and send it to them in a safe way. Don't send it as an ordinary email
   attachment.

Whoever runs the server can also type:

```sh
bin/sightpress site:user:export riverside ada@example.org --output=ada-data.zip
```

## They want something corrected

People change their names, email address and number themselves on **My account**. An editor changes text on pages.

## They want to be deleted

People can [delete their account](delete-your-account.md) themselves. To do it for them:

1. On the person's **Data** screen, choose **See what is deleted and delete the account of …**.
2. Choose whether it happens after the waiting time or now. **Now can't be undone.**
3. Tick **Delete the account of …** and choose **Delete this account**.

While an account waits, **Don't delete the account of …** on the same screen stops it. Whoever runs the server can
also type:

```sh
bin/sightpress site:user:erase riverside ada@example.org          # after the waiting time
bin/sightpress site:user:erase riverside ada@example.org --now    # at once
bin/sightpress site:user:erase riverside ada@example.org --cancel # stop one that waits
```

## They don't have an account

SightPress keeps nothing about people who only read your website. Contact form messages are in **your mailbox**, not in
SightPress, so look there. Also look at page texts, files in the media library, mailing lists and paper.

## Answer

Tell the person what you did. Some requests can be refused, but then you must say why, and that they can complain.
Keep a note of the request and the date. The **Audit log** shows each download and deletion.
