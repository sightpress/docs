# Getting started

**For:** anyone who wants to try SightPress on their own computer. You don't need to know how to program.
**You need:** a computer, an internet connection and about 30 minutes. See [What you need](#what-you-need) for the
details.

This guide shows you how to run SightPress on your own computer, create your first website and sign in to its admin
panel, so that you can try it out. Most of the 30 minutes is waiting for downloads.

!!! note "What you can try today"

    - Create a website with ready-made pages.
    - Write, schedule and publish pages, with blocks such as tables, questions and answers, code examples and a hero.
    - Write a whole page as Markdown, HTML or plain text.
    - Put details such as your phone number in the text, and translate pages into other languages.
    - Upload pictures and other files, add captions and transcripts, and keep files in the cloud.
    - Invite people or let them sign up, and make pages members-only.
    - Search the website, read its visitor statistics, and turn features on or off.
    - Change the theme, colours and page layouts.
    - Set up an optional AI assistant with your own key.
    - Let people download their data and delete their account. The Privacy Policy is written from what the website
      keeps.
    - Use the admin panel in English, Portuguese, Spanish, French, German or Italian, each with its regions.

    Pages are fast without any setup, and accounts are protected against password guessing. Running SightPress on a
    public server is not covered yet.

## What you need

- A computer running Windows 10 or 11, macOS, or Linux.
- About 5 GB of free disk space.
- An internet connection.
- Permission to install programs on the computer.

You type some commands in a terminal. A terminal is a window where you type instructions instead of clicking:

- On Windows, open **Windows Terminal** or **PowerShell** from the Start menu.
- On macOS, open **Terminal** from Applications, then Utilities.
- On Linux, open your terminal app.

Type or paste each command, then press <kbd>Enter</kbd>.

## Step 1: install Docker

Docker runs SightPress and everything it needs inside separate, self-contained boxes called containers. You don't
have to install PHP, a web server or a database yourself.

1. Install Docker:
    - On Windows or macOS, install [Docker Desktop](https://docs.docker.com/desktop/). On Windows, accept the
      option to use WSL 2 if the installer asks.
    - On Linux, install [Docker Engine and the Docker Compose plugin](https://docs.docker.com/engine/install/).
2. On Windows or macOS, open Docker Desktop and wait until it says that Docker is running.
3. In the terminal, type:

    ```sh
    docker compose version
    ```

    You should see a line such as `Docker Compose version v5.3.0`. The number may be different. If you see
    "command not found" or a similar message, Docker is not installed correctly, or Docker Desktop is not running.

## Step 2: install Git

Git downloads the SightPress files from GitHub, where they are published.

1. Install Git from the [Git downloads page](https://git-scm.com/downloads). On macOS, you can instead type
   `git --version` in the terminal and accept the offer to install the developer tools.
2. In the terminal, type:

    ```sh
    git --version
    ```

    You should see a line such as `git version 2.51.0`.

## Step 3: download SightPress

You only download the `skeleton`, the project you start. The other parts of SightPress are fetched for you
automatically the first time you start it, in step 4.

1. Make a folder for SightPress and go into it:

    ```sh
    mkdir sightpress
    cd sightpress
    ```

2. Download the skeleton:

    ```sh
    git clone https://github.com/sightpress/skeleton.git
    ```

    You should see a few lines that end with `done.`

3. Go into the `skeleton` folder:

    ```sh
    cd skeleton
    ```

!!! tip "Only on Linux"

    The SightPress container writes files as user number 1000. If your Linux user has a different number, files
    can end up owned by the wrong user. Type `id -u`. If it shows anything other than `1000`, copy the settings
    file with `cp .env.example .env`, open `.env` in a text editor, and set `UID` and `GID` to the numbers that
    `id -u` and `id -g` show. Windows and macOS users can skip this.

## Step 4: start SightPress

1. In the `skeleton` folder, type:

    ```sh
    docker compose up
    ```

2. Wait. The first time, Docker downloads and builds everything it needs. This can take 5 to 15 minutes. You see
   many lines of text scroll past. Later starts take a few seconds.
3. SightPress is ready when the text stops scrolling and you see lines starting with `php-1` that end with
   `ready to handle connections`.

Leave this terminal window open. SightPress stops when you close it.

## Step 5: open SightPress in your browser

1. Open your web browser and go to <http://localhost:8080>.
2. You should see a plain page with the heading **No site configured** and this text: "SightPress is running, but
   no site is set up for this address yet. If you look after this server, create a site and link this address to
   it." The browser tab is called "No site configured - SightPress".

This is the right result. It means SightPress is running, but has no website yet. You create one in the next steps.

If the browser shows **502 Bad Gateway**, SightPress is still finishing its first start. Wait a minute, then
reload the page.

## Step 6: make a settings file with a secret key

SightPress keeps its settings in a file called `.env` in the `skeleton` folder. One setting, the secret key, protects
the address of each website's database. You make it once.

1. Open a second terminal window and go to the `skeleton` folder, as in step 3. Leave the first window running.
2. Copy the example settings file:

    ```sh
    cp .env.example .env
    ```

3. Make a secret key:

    ```sh
    docker compose run --rm --no-deps php php -r 'echo bin2hex(random_bytes(32)), PHP_EOL;'
    ```

    You should see one line of 64 letters and digits, such as `3f9a…`. Yours will be different.

4. Open the `.env` file in a text editor, such as Notepad on Windows or TextEdit on macOS. Find the line
   `APP_SECRET=` and paste your key straight after the `=` sign, with no spaces. Save the file.
5. Keep a copy of the key somewhere safe, such as a password manager. Without it, SightPress can't open your
   websites' databases.
6. Go back to the first terminal window and press <kbd>Ctrl</kbd>+<kbd>C</kbd> to stop SightPress. Then start it
   again with `docker compose up`, so that it reads the new settings.

The copied file also turns on the test e-mail inbox, which catches every e-mail SightPress sends. See
[Open the test e-mail inbox](how-to/open-the-test-email-inbox.md).

## Step 7: create your first website

1. In the second terminal window, type this command on one line. Change the e-mail address and the names to your
   own if you like. (You can also type just `docker compose run --rm --no-deps php bin/sightpress site:create` and
   answer one question at a time: see [Create a website](how-to/create-a-site.md).)

    ```sh
    docker compose run --rm --no-deps php bin/sightpress site:create demo --domain=localhost --db=sqlite:////app/sites/demo.sqlite --url=http://localhost:8080 --owner-type=organization --locale=en-GB --name="Riverside Library" --admin-email=ada@example.org --admin-first-name=Ada --admin-last-name=Lovelace
    ```

2. After a few seconds, you should see lines like these:

    ```text
    Getting the SQLite file /app/sites/demo.sqlite ready…
    Ran 42 database migrations.
    Created the account of the first admin, Ada Lovelace (ada@example.org).
    Set up the roles admin, editor, contributor and member.
    Gave the first admin the admin role.
    Give the setup code 388 641 to ada@example.org. They go to http://localhost:8080/login/setup, type their email address and the code, and choose their password. The code works once, for 7 days.
    Made the site's icons, wordmark and share image from its name; replace them with site:branding:set.
    Published the starter pages in British English: Welcome to Riverside Library, About us, Contact us, Privacy notice, Terms of use, Accessibility statement.
    Added 5 starter pages to the main and footer menus.
    The site "demo" is ready at http://localhost:8080.
    ```

3. Write down the **setup code**, the six digits after "Give the setup code". Yours will be different. You need it
   in the next step.

[Create a website](how-to/create-a-site.md) explains every part of the command.

## Step 8: choose your password and sign in

1. In your browser, go to <http://localhost:8080/login/setup>. You should see the heading **Set up your account**.
2. In **Email address**, type the address you used, for example `ada@example.org`.
3. In **6-digit code**, type the setup code. You can type it with or without the space.
4. Choose **Continue**. You should see the heading **Choose your password**.
5. In **New password**, type a password of at least 12 characters. A few unrelated words make a strong password
   that is easy to remember.
6. Choose **Set password**. You should see the sign-in page with the message "Your password has been set. Sign in
   with it now."
7. Type your e-mail address and your new password, then choose **Sign in**.
8. You should see the admin panel's **Dashboard**. The browser tab says "Dashboard - Admin - Riverside Library".
   The admin menu has links such as Dashboard, Pages, Analytics, Redirects, Media, Menus, People, Invite someone,
   Site settings, Features and Audit log.

SightPress never sends links to sign in or to set a password. It always gives you a code to type on the website
instead. See [Codes we send you](how-to/codes-we-send-you.md).

## Step 9: look at your website

1. Go to <http://localhost:8080>.
2. You should see the home page, with the heading **Welcome to Riverside Library**, a main menu with About us and
   Contact us, and a footer menu with the privacy notice, the terms of use and the accessibility statement.

Every new website starts with these six pages, already published. Change them in the admin panel under **Pages**.
See [Write and publish a page](how-to/write-and-publish-a-page.md).

The pages follow your computer's light or dark setting, and every page works with a keyboard alone and with a
screen reader. While SightPress runs on your computer, every page asks search engines not to list it.

## Step 10: stop SightPress

1. Go back to the terminal window where SightPress is running.
2. Press <kbd>Ctrl</kbd>+<kbd>C</kbd>. You should see lines that end with `Stopped`.

To start SightPress again later, go to the `skeleton` folder and type `docker compose up` again. Your website and
your account are kept.

## If something goes wrong

**"port is already allocated" or "address already in use"**
:   Another program on your computer is using one of the ports SightPress needs. See
    [Change the ports SightPress uses](how-to/change-the-ports.md).

**"Cannot connect to the Docker daemon"**
:   Docker is not running. On Windows or macOS, open Docker Desktop and wait until it says that Docker is running.
    On Linux, type `sudo systemctl start docker`.

**The page doesn't load at all**
:   Check that the terminal still shows SightPress running, and that the address is exactly
    `http://localhost:8080`, with `http`, not `https`.

**"APP_SECRET is not set" when you create the site**
:   The secret key is missing from `.env`. Go back to [step 6](#step-6-make-a-settings-file-with-a-secret-key).

**The website shows an error page after you created it**
:   SightPress was not restarted after you added the secret key. Stop it with <kbd>Ctrl</kbd>+<kbd>C</kbd> and
    start it again with `docker compose up`.

**"That email address and code don’t match, or the code no longer works" on the setup page**
:   Check the e-mail address and the six digits. A setup code works once, for 7 days. To get a new one, see
    [Create a website](how-to/create-a-site.md#give-someone-a-new-setup-code).

## What to do next

To try what came with version 0.7:

- **Write a page as one document:** open a page in the admin panel and, under **Edit as**, choose **Markdown**,
  **HTML** or **Text only (no formatting)**. You see the whole page as text, and saving turns it back into blocks. See
  [Edit a page as Markdown](how-to/edit-a-page-as-markdown.md), [as HTML](how-to/edit-a-page-as-html.md) or
  [as text only](how-to/edit-a-page-as-text.md). As the admin, you can
  [turn each editor on or off](how-to/turn-page-editors-on-or-off.md).
- **Fast pages that update at once:** SightPress keeps each public page ready after its first visit, so the next
  visitors get it straight away. When you publish or change something, visitors see the new version at once: you
  never need to clear anything. Pictures are sent at the right size for each screen. See
  [Keep your website fast](how-to/keep-your-site-fast.md), and **Site settings → Performance** in the admin panel.
- **Your account stays safe:** after a few wrong passwords or codes, SightPress asks you to wait a few minutes, so
  nobody can guess their way in. With text messages set up, you can also ask for a code before important changes. See
  [Keep your website secure](how-to/keep-your-site-secure.md).
- **Large websites:** the **Pages** list shows one level at a time, so it stays quick with thousands of pages. To put
  a new page deep in the website, find the page it goes under by its title. See
  [Write and publish a page](how-to/write-and-publish-a-page.md).

Version 0.6 brought your data ([download it](how-to/download-your-data.md) or
[delete your account](how-to/delete-your-account.md) from **My account**), blocks such as
[tables](how-to/add-a-table.md), [questions and answers](how-to/add-questions-and-answers.md) and
[code examples](how-to/add-a-code-example.md), [site details in text](how-to/insert-site-details.md), and
[a language and region](how-to/choose-your-language-and-region.md) for the admin panel.

### Find your next guide

The [how-to guides](how-to/index.md) show you one task at a time. They are grouped by what you are doing:

- [Write and publish](how-to/write-and-publish/index.md): write pages, publish them and look after them.
- [People and sign-in](how-to/people-and-sign-in/index.md): accounts, roles, signing in and the codes we send.
- [Languages](how-to/languages/index.md): websites in several languages, and the language of your own screens.
- [Look and layout](how-to/look-and-layout/index.md): themes and page layouts.
- [Files and media](how-to/files-and-media/index.md): pictures, video, sound and documents, and where they are kept.
- [Features](how-to/features/index.md): optional features, modules, search, analytics, the AI assistant and speed.
- [Privacy](how-to/privacy/index.md): your data, other people's data, and how long it is kept.
- [Run the server](how-to/run-the-server/index.md): create websites, update SightPress and keep it running.
- [Help improve SightPress](how-to/help-improve-sightpress/index.md): report problems, translate and test. You
  don't need to be a developer.

Not sure where to start? [Plan your website](how-to/plan-a-site.md) helps you choose the options you need. To move
an older installation to this version, see [Update SightPress](how-to/update-sightpress.md).

To start your website in more than one language, give `site:create` a list in `--locale`, for example
`--locale=en-GB,pt-PT`. Every starter page is then written in each language. To add a language later, see
[Add a language and translate a page](how-to/add-a-language.md).

Your files are kept in the `sites` folder on your computer. To keep them elsewhere, see
[Keep your files in the cloud](how-to/keep-files-in-the-cloud.md).

### Who can do what

You are the website's first **Admin**: you can do everything. When you invite people, give each one the lowest role
that lets them do their work: **Editor** to check and publish pages, **Contributor** to write pages that need approval,
or **Member** to read members-only pages. If none fits, make your own under **Roles** in the admin menu: see
[Create a custom role](how-to/create-a-custom-role.md).

### Keep it secure

Choose a strong password, check who has which role, and keep SightPress up to date: see
[Keep your website secure](how-to/keep-your-site-secure.md). Before you put a website on the internet, whoever runs it
should read [What operators must do](security/operators.md). If you find a security problem, please
[report it privately](how-to/report-a-security-problem.md).

### Add features

Under **Features**, turn the built-in features on or off for this website. To add a feature that SightPress doesn't
have, install a module: see [Add a module](how-to/add-a-module.md). To keep every website and account to your
organisation's email addresses, see [Keep websites to your organisation](how-to/keep-websites-to-your-organisation.md).

### Sign in with your phone

Text messages are off on your computer, so you sign in with your email address. Once whoever runs SightPress
[sets up text messages](how-to/set-up-text-messages.md), you can
[add your mobile number](how-to/add-your-mobile-number.md),
[sign in with your phone](how-to/sign-in-with-your-phone.md), get
[notifications by text](how-to/text-message-notifications.md) and
[confirm important changes](how-to/confirm-important-changes.md) with a code. If you lose your phone, see
[Lost your phone](how-to/lost-your-phone.md).

### Look things up or build something

- The reference pages explain [roles and permissions](reference/roles-and-permissions.md),
  [blocks](reference/blocks.md), [page editors](reference/page-editors.md),
  [search and AI visibility](reference/search-and-ai.md) and the [command line tool](reference/command-line.md).
- To learn by building something from start to finish, follow a tutorial:
  [Create a theme](tutorials/create-a-theme.md) or [Create a module](tutorials/create-a-module.md). You need some
  experience with PHP for these.
