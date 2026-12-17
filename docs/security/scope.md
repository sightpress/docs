# Scope for security testing

**For:** security researchers, hired testers and anyone who reports a problem through our
[security policy](report-a-vulnerability.md). **You need:** an installation of SightPress of your own to test on.

This page says what you may test in SightPress, and how. It is also the scope we would give an outside penetration
test (a test where someone is paid to try to break in).

## In scope

The code in these repositories of the [SightPress organisation](https://github.com/sightpress), in their
[supported versions](supported-versions.md) and on their `main` branch:

| Repository | What it is |
| --- | --- |
| [`core`](https://github.com/sightpress/core) | SightPress itself, including the core modules that come with it (pages, media, search, analytics, the AI assistant, text messages, privacy tools and the others) |
| [`module-interface`](https://github.com/sightpress/module-interface) | The contract between SightPress and modules |
| [`theme-interface`](https://github.com/sightpress/theme-interface) | The contract between SightPress and themes |
| [`theme-default`](https://github.com/sightpress/theme-default) | The default theme |
| [`module-template`](https://github.com/sightpress/module-template) | The starting point for new modules |
| [`theme-template`](https://github.com/sightpress/theme-template) | The starting point for new themes |
| [`skeleton`](https://github.com/sightpress/skeleton) | The starting project, including its Docker images, its nginx configuration and its example settings, because people copy them as they are |

What we most want to hear about:

- one website's data, admin panel, sign-ins or files reached from another website on the same installation;
- signing in as someone else, keeping a sign-in after being signed out, or getting round the limits on guessing
  passwords and codes;
- doing something your role doesn't allow, or seeing a draft, a members-only page or an unpublished file without
  permission;
- text or a file that runs as code in a visitor's or an admin's browser;
- reading or writing files outside a website's own storage;
- personal data reaching the wrong person, an error page or the log, or kept after an account is deleted;
- requests SightPress sends to servers it shouldn't reach;
- a module or a theme doing more than the contract allows: a route that skips SightPress's checks, or a theme that
  turns escaped text into markup;
- forged signed links, codes or forms;
- secrets or technical details shown in production, and weak defaults in the skeleton's Docker images or nginx
  configuration.

The [security model](index.md) explains what SightPress protects and where its boundaries are.

## Out of scope

- **The operator's own setup:** their server, its operating system, HTTPS and certificates, DNS, email service, cloud
  accounts and the services they choose. [What operators must do](operators.md) lists what is theirs to do.
- **Modules and themes from other people.** We check what SightPress lets a module or a theme do, not what a
  particular one does with it. Report a problem in someone else's module or theme to its author. If SightPress let it
  do something the contract shouldn't allow, that is in scope.
- **The skeleton's local services** used only to try SightPress on your own computer (the test email inbox and the
  local file storage service), as long as they are only reachable from that computer.
- **Problems that need debug mode** (`APP_DEBUG`) or another setting that
  [the operator page](operators.md#run-in-production-mode) says never to use in production.
- **Problems that need someone to have the operator's access** already: the command line tool, the configuration
  files, `.env` or the server.
- **Reports from automatic scanners alone**, without a way to reproduce a real problem, and missing headers or
  settings that cause no harm.
- **Websites that run SightPress** but aren't yours. Never test them.

If you aren't sure whether something is in scope, report it anyway and say so.

## How to test

- **Test only on an installation of your own.** The [skeleton](../getting-started.md) gives you one on your own
  computer in a few minutes. Make a fresh one, with `APP_ENV=production` and the settings
  [the operator page](operators.md) describes, so your findings apply to a real website.
- **Never use other people's accounts or data.** Make your own test accounts. If you reach personal data by
  accident, stop, don't keep it, and tell us.
- **No denial of service, spam or social engineering**, and no attacks on the people who make SightPress or on the
  services we use, such as GitHub and our email.
- **Report what you find privately**, as [Report a vulnerability](report-a-vulnerability.md) explains, and give us a
  reasonable time to fix it before you tell anyone else.

## What to send

For each finding: the repository and version, the steps to reproduce it on a fresh installation, what an attacker
could do with it, and, if you can, how you would fix it. One finding per report helps us fix and credit each one.
