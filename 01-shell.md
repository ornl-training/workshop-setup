---
title: Installing the Bash Shell
teaching: 10
exercises: 0
---

## The Bash Shell

Bash is a commonly-used shell that gives you the power to do tasks more quickly.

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

The default shell in Mac OS X Ventura and newer versions is Zsh, but Bash is available in all
versions, so no need to install anything. You access Bash from the Terminal (found in
`/Applications/Utilities`). You may want to keep Terminal in your dock for this workshop.

To see if your default shell is Bash type `echo $SHELL` in Terminal and press the
<kbd>Return</kbd> key. If the message printed does not end with '/bash' then your default is
something else, you can change your current shell to Bash by typing `bash` and then pressing
<kbd>Return</kbd>. To check your current shell type `echo $0` and press <kbd>Return</kbd>.

To change your default shell to Bash type `chsh -s /bin/bash` and press the <kbd>Return</kbd> key,
then reboot for the change to take effect. To change your default back to Zsh, type
`chsh -s /bin/zsh`, press the <kbd>Return</kbd> key and reboot. To check available shells, type
`cat /etc/shells`.

### Linux

The default shell is usually Bash and there is usually no need to install anything.

To see if your default shell is Bash type `echo $SHELL` in a terminal and press the
<kbd>Return</kbd> key. If the message printed does not end with '/bash' then your default is
something else, you can change your current shell to Bash by typing `bash` and then pressing
<kbd>Return</kbd>. To check your current shell type `echo $0` and press <kbd>Return</kbd>.

To change your default shell to Bash type `chsh -s /bin/bash` and press the <kbd>Return</kbd> key,
then reboot for the change to take effect. To check available shells, type `cat /etc/shells`.

:::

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
