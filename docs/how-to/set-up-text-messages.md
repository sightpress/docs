# Set up text messages

**For:** whoever runs the server. **You need:** access to the server's command line (see
[Try the command line tool](try-the-command-line-tool.md)), and a text message account at **Twilio**. Other
providers can come as modules.

A website can send text messages (SMS). It sends:

- codes that check a mobile number is yours;
- notifications people choose;
- codes to sign in or reset a password;
- codes for [important changes](confirm-important-changes.md).

Text messages are **off** on every website until whoever runs the server sets them up. This is because they cost
money and send phone numbers to another company.

## 1. Choose who sends

Get these from your provider's dashboard:

| Provider | Account | Key | Sender |
| --- | --- | --- | --- |
| Twilio | Account SID (starts with `AC`) | Auth token | A number such as `+447700900123`, or a name of 3 to 11 letters and digits, such as `Riverside` |

!!! warning "If you used Vonage"

    From **0.6** on, SightPress has no Vonage provider. A website still set to Vonage sends no text messages. Codes
    to sign in and to confirm important changes don't arrive by text. Set up another provider **before** you update.

Names as senders are not allowed in every country. Check your provider's rules for the countries you send to.

## 2. Give them to the website

The key is read from the keyboard, never typed on the command line. This way, it doesn't end up in the list of
commands your terminal remembers:

```sh
printf %s "$TWILIO_AUTH_TOKEN" | bin/sightpress site:sms:set riverside --provider=twilio \
    --account=AC0123… --sender=Riverside --key-stdin
```

You should see `The site "riverside" now sends text messages with Twilio.` and `Key: ••••` followed by its last 4
characters. The key is stored encrypted and never shown again.

To give every website the same provider instead, put it in `config/tenant.php` (see below) and the key in the
`SMS_API_KEY` environment variable.

## 3. Turn them on and test

```sh
bin/sightpress site:sms:enable riverside
bin/sightpress site:sms:test riverside --to=+447700900123
```

The test message should arrive within a minute: "Test message from Riverside Library: text messages work." If it
doesn't, the command says why in plain words. For example, the key was refused or the country isn't allowed.

In the admin panel, admins with the **Manage text messages** permission see **Text messages** under **Site
settings**. It shows:

- whether the website can send;
- how much of this month's budget is used;
- how many message parts were sent today;
- the latest messages, with numbers partly hidden;
- a **Send a test message** button.

## 4. Tell the provider where to report

In your provider's dashboard, set the address for delivery reports and incoming messages to
`https://<your website>/_sms/webhook`. Then a STOP reply stops notifications to that number, and the screen shows
which messages were delivered. Every report must be signed by your provider. Others are refused.

## Limits that protect you

Anyone can type a number into a sign-up form. Some people do that to make websites send expensive texts. So
SightPress:

- only sends to **mobile numbers**, never to premium-rate, shared-cost or toll-free numbers, and checks each new
  number with your provider first;
- only sends to numbers in **your country** (the country of the website's main language), unless you list others;
- sends at most a few codes to one number, one computer and one account each hour, and at most 100 texts a website an
  hour;
- stops at a **monthly budget** (1,000 message parts a website by default), with a warning at 80 %. A small part of
  it is kept for security codes, so people can still sign in when notifications have used the rest;
- from 0.7, stops for the day at a **daily cap** (200 message parts a website by default) until midnight UTC. The
  admins who may manage text messages get an email, "Text messages stopped for today". People who wanted a code
  are asked to try again tomorrow or use their email address.

If that email comes, look at the latest messages under **Text messages**. Many codes to numbers nobody knows mean
that someone is using a form of your website to send texts at your cost. The cap protects your bill.

If your websites really need more, raise `daily_cap` in `config/tenant.php` (see below; `0` means no daily cap). A
website with its own provider can have its own cap. Run the `site:sms:set` command of step 2 again, with every option
you gave it then, and add `--daily-cap=500`. Options you leave out are cleared, except the key.

Change them in `config/tenant.php`:

```php
'sms' => [
    'monthly_budget' => 1000,
    'daily_cap' => 200,
    'reserved_for_codes' => 50,
    'countries' => ['GB', 'IE'],
    'limits' => ['per_number' => 3, 'per_client' => 10, 'per_account' => 5, 'per_site' => 100, 'lookups_per_day' => 100],
],
```

## Turn them off

`bin/sightpress site:sms:disable riverside` stops everything: no texts, no phone sign-in, no codes for important
changes. Numbers already on accounts and the record of messages are kept. `site:sms:remove riverside` also forgets the
website's provider and key.

## Next

- [Add your mobile number](add-your-mobile-number.md)
- [Get notifications by text](text-message-notifications.md)
- Add a *Text messages* section to your Privacy Policy if your website was made before text messages were on.
