---
title: Installing Git
teaching: 5
exercises: 0
---

:::::::::::::::::: questions

- What is Git, and how is it different from GitHub and GitLab?
- Which accounts do I need?

::::::::::::::::::

:::::::::::::::::: objectives

- Install Git and check that it works.
- Set up the accounts you need for the Git lesson.

::::::::::::::::::

## Git

Git is a program that keeps a history of your files, so you can see what changed, when it changed, who
changed it, and go back to earlier versions of your files. This is called **version control**. Git runs on 
your own computer and doesn't need an account.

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

## Where Git Projects Live Online

People often keep a copy of a Git project on a website, so that they can share it and work on it with
others. The most popular website for this is [GitHub](https://github.com), but since it is an external resource, we don't typically put ORNL-owned software there.

### ORNL GitLab

Instead, we normally use one of ORNL's self-managed GitLab instances, which offer similar functionality to GitHub. For our workshops, we will use the low-sensitivity instance [code.ornl.gov](https://code.ornl.gov/).

1. Open [code.ornl.gov](https://code.ornl.gov/) in your web browser.
2. Sign in.
3. Check that you see a GitLab page with your account's icon on it.

If you can't sign in, contact the workshop organizers.

:::::::::::::::::: keypoints

- Git is a program on your computer. GitHub and GitLab are websites that hold copies of Git projects.
- ORNL's low-sensitivity GitLab site is code.ornl.gov.
- You need an account on code.ornl.gov for the Git lesson.

::::::::::::::::::
