---
title: Installing the Bash Shell
teaching: 10
exercises: 0
---

:::::::::::::::::: questions

- What are a terminal and a shell?
- How do I get Bash on my computer?

::::::::::::::::::

:::::::::::::::::: objectives

- Install Bash, if your computer doesn't already have it.
- Open a terminal in VSCode and run a command.

::::::::::::::::::

## The Bash Shell

Most of the time, you tell your computer what to do by clicking on things. You can also do it by
typing commands. A **terminal** is the window you type commands into, and a **shell** is the program
that reads each command and runs it. Bash is a commonly-used shell.

On this page you only need to install Bash and check that it works. You don't need to know any
commands yet.

## Installing Bash

Follow the instructions for your operating system.

::: group-tab

### Windows

1. Download the Git for Windows [installer](https://gitforwindows.org/).
2. Run the installer and follow the steps below:
    1. Click on "Next" four times (two times if you've previously installed Git). You don't need to
       change anything in the Information, location, components, and start menu screens.
    2. **From the dropdown menu, "Choosing the default editor used by Git", select "Use Visual Studio
       Code as Git's default editor" and click on "Next".** (This requires VSCode to be installed
       already, see [Installing VSCode](00-vscode.md).)
    3. On the page that says "Adjusting the name of the initial branch in new repositories", ensure
       that "Let Git decide" is selected and click on "Next". This will ensure the highest level of
       compatibility for our lessons.
    4. Ensure that "Git from the command line and also from 3rd-party software" is selected and
       click on "Next". (If you don't do this Git Bash will not work properly, requiring you to
       remove the Git Bash installation, re-run the installer and to select the "Git from the
       command line and also from 3rd-party software" option.)
    5. Select "Use bundled OpenSSH" and click on "Next".
    6. Ensure that "Use the native Windows Secure Channel Library" is selected and click on "Next".
    7. Ensure that "Checkout Windows-style, commit Unix-style line endings" is selected and click
       on "Next".
    8. **Ensure that "Use Windows' default console window" is selected and click on "Next".**
    9. Ensure that "Default (fast-forward or merge)" is selected and click on "Next".
    10. Ensure that "Git Credential Manager" is selected and click on "Next".
    11. Ensure that "Enable file system caching" is selected and click on "Next".
    12. Click on "Install".
    13. Click on "Finish" or "Next".
3. If your "HOME" environment variable is not set (or you don't know what this is):
    1. Open command prompt (Open Start Menu then type `cmd` and press <kbd>Enter</kbd>).
    2. Type the following line into the command prompt window exactly as shown:
       `setx HOME "%USERPROFILE%"`
    3. Press <kbd>Enter</kbd>, you should see `SUCCESS: Specified value was saved.`
    4. Quit command prompt by typing `exit` then pressing <kbd>Enter</kbd>.

This will provide you with both Git and Bash in the Git Bash program.

### MacOS

Bash is already on your Mac, so you don't need to install anything. Since MacOS 10.15 (Catalina), a
new terminal starts a similar shell called Zsh instead. That's fine for this setup, and you can
start Bash at any time by typing `bash` in a terminal and pressing <kbd>Return</kbd>.

### Linux

The default shell is usually Bash and there is usually no need to install anything.

:::

:::::::::::::::::: callout

## Optional: Making Bash Your Default Shell on MacOS or Linux

You don't need to do this to finish the setup.

To see your default shell, type `echo $SHELL` in a terminal and press
<kbd>Enter</kbd>/<kbd>Return</kbd>. If the message printed does not end with `/bash`, you can change
your default by running `chsh -s /bin/bash` and then rebooting. To change back to Zsh, run
`chsh -s /bin/zsh` and reboot. To list the available shells, run `cat /etc/shells`.

::::::::::::::::::

## Typing Commands

You will use the same steps every time you run a command:

1. Wait for the **prompt**. This is a short piece of text, often ending in `$` or `%`, that means the
   shell is ready for a command.
2. Type the command exactly as shown, or copy and paste it. To paste into the VSCode terminal, press
   <kbd>Ctrl</kbd>+<kbd>V</kbd> on Windows, <kbd>Cmd</kbd>+<kbd>V</kbd> on MacOS, or
   <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd> on Linux.
3. Press <kbd>Enter</kbd>/<kbd>Return</kbd> to run it.
4. Wait for the prompt to come back, which means the command has finished. Some commands print
   nothing when they succeed.

## Verifying the Installation

VSCode has a built-in terminal, which we will use to check that Bash is available.

1. If VSCode was open while you installed Bash, close all of its windows and launch it again so that
   it can find the new software.
2. From the menu bar at the top of VSCode, select "Terminal" and then "New Terminal". A terminal
   panel will open at the bottom of the window.
3. **On Windows only**, the new terminal will usually be PowerShell instead of Bash. To switch, click
   the down arrow next to the "+" in the top right of the terminal panel, click "Select Default
   Profile", and choose "Git Bash". Then open another terminal with "Terminal" and "New Terminal".
4. Type the following command into the terminal and press <kbd>Enter</kbd>/<kbd>Return</kbd>:

```bash
bash --version
```

If Bash is available, you should see a message that starts with `GNU bash, version`.

:::::::::::::::::: keypoints

- A terminal is where you type commands, and a shell is the program that runs them.
- Open a terminal in VSCode with "Terminal" and then "New Terminal".
- On Windows, use a Git Bash terminal for the workshop.

::::::::::::::::::
