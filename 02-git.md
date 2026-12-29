---
title: Installing Git
teaching: 5
exercises: 0
---

## Git

Git is a version control system that lets you track who made changes to what when and has options
for easily updating a shared or public version of your code on [github.com](https://github.com/).
You will need a
[supported web browser](https://help.github.com/articles/supported-browsers/).

You will need an account at [github.com](https://github.com/) for parts of the Git lesson. Basic
GitHub accounts are free. We encourage you to create a GitHub account if you don't have one already.
Please consider what personal information you'd like to reveal. For example, you may want to review
these [instructions for keeping your email address private](https://help.github.com/articles/keeping-your-email-address-private/)
provided at GitHub.

## Installing Git

Follow the instructions for your operating system.

::: group-tab

### Windows

Git should be installed on your computer as part of your Bash install (see the
[Bash installation instructions](01-shell.md)).

### MacOS

Please open the Terminal app, type `git --version` and press <kbd>Return</kbd>. If it's not
installed already, follow the instructions to `Install` the "command line developer tools".
**Do not click** "Get Xcode", because that will take too long and is not necessary for our Git
lesson. After installing these tools, there won't be anything in your `/Applications` folder, as
they and Git are command line programs.

### Linux

If Git is not already available on your machine you can try to install it via your distro's package
manager. For Debian/Ubuntu run `sudo apt-get install git` and for Fedora run
`sudo dnf install git`.

:::

## Verifying the Installation

In VSCode, open a terminal by selecting "Terminal" and then "New Terminal" from the menu bar. On
Windows, this should be a Git Bash terminal, as set up in
[Installing the Bash Shell](01-shell.md). Then run:

```bash
git --version
```

If Git is installed, you should see a message that starts with `git version`.
