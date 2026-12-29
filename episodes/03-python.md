---
title: Installing uv for Python
teaching: 5
exercises: 0
---

:::::::::::::::::: questions

- What do I need to install before I can use Python in the workshop?
- How do I know that I'm ready?

::::::::::::::::::

:::::::::::::::::: objectives

- Install uv and check that it works.
- Confirm that all of your workshop setup is complete.

::::::::::::::::::

## Python and uv

[Python](https://python.org) is a popular programming language for research computing, and great for
general-purpose programming as well. People share add-ons for Python, called **packages**, that help
with tasks such as analyzing data and drawing plots. Installing Python and its packages individually
can be a bit difficult, so we will use a program called [uv](https://docs.astral.sh/uv/) to do it.

You only need to install uv now. We will use uv to install Python as a part of the workshop, so you do
not need to install Python yourself.

## Installing uv

In VSCode, open a terminal by selecting "Terminal" and then "New Terminal" from the menu bar. On
Windows, this should be a Git Bash terminal, as set up in
[Installing the Bash Shell](01-shell.md). Then copy the command for your operating system, paste it
into the terminal, and press <kbd>Enter</kbd>/<kbd>Return</kbd>.

::: group-tab

### Windows

```bash
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### MacOS

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Linux

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

:::

This downloads uv's installer and runs it. You don't need to understand each part of the command.
Wait for the prompt to come back before you continue.

uv is installed in your own user folder, so you should not need administrator rights.

## Verifying the Installation

1. Quit VSCode completely and launch it again so that it can find uv. On MacOS, press
   <kbd>Cmd</kbd>+<kbd>Q</kbd>, because closing the window doesn't quit the application.
2. Open a new terminal, as you did above.
3. Run this command:

```bash
uv --version
```

If uv is installed, you should see a message that starts with `uv`, followed by a version number.

:::::::::::::::::: callout

## If It Didn't Work

- **If you see `uv: command not found`** (or `command not found: uv`), your terminal can't find uv.
  Quit every VSCode window, launch VSCode again, and retry `uv --version` in a new terminal. If that
  doesn't help, restart your computer and try once more.
- **If the install command printed an error**, check that you copied the whole command and that you
  are connected to the internet, then run it again. The
  [uv installation instructions](https://docs.astral.sh/uv/getting-started/installation/) list other
  ways to install it.
- **If you're still stuck**, copy all of the text in the terminal and send it to the workshop
  organizers, along with which operating system you use. Please do this before the workshop so that
  we have time to help.

::::::::::::::::::

## Are You Ready?

You have finished the setup if you can say yes to each of these:

- VSCode opens.
- You can find the `notes.txt` file you made in your `workshop-practice` folder (see
  [Installing VSCode](00-vscode.md)).
- Each of these commands prints a version number when you run it in a VSCode terminal:

```bash
bash --version
git --version
uv --version
```

:::::::::::::::::: keypoints

- uv installs and manages Python and its packages.
- You will install Python with uv during the workshop, not before.
- If any check fails, ask for help before the workshop.

::::::::::::::::::
