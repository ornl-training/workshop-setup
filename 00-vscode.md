---
title: Installing VSCode
teaching: 10
exercises: 5
---

:::::::::::::::::: questions

- What program will I use to write code in the workshop?
- How do I create a file and find it again later?

::::::::::::::::::

:::::::::::::::::: objectives

- Install and open VSCode.
- Create a folder, save a file in it, and find that file on your computer.

::::::::::::::::::

## The Integrated Development Environment (IDE)

When writing software, the most common point of interaction between you and your computer is an
Integrated Development Environment, commonly abbreviated to IDE. Like a filesystem explorer
(e.g. Windows Explorer, MacOS Finder), an IDE will allow you to view and manage files and folders.
However, an IDE also makes it easy to modify files and provides additional capabilities targeted
to writing software, such as support for syntax highlighting and version control of your software.

For our lessons, we will install and use [VSCode](https://code.visualstudio.com/), an IDE developed
by Microsoft. This is chosen because it is both free and popular. There are other IDEs, such as
PyCharm and Cursor, that are similar in these respects that we encourage you to evaluate after the
workshop for your own work.

## Installing VSCode

For Windows, you can install "Microsoft Visual Studio Code" via the Software Center application.

For MacOS, you can install "MS Visual Studio Code" from the ORNL Self Service+ application.

If on Linux or the above options don't work, then you can download and install VSCode directly from https://code.visualstudio.com/download.

Once done, launch the VSCode application. If successfully installed, you should see something similar
to the following screenshot.

![](fig/vscode.png){alt="Screenshot of VSCode's default homepage."}

## Getting Started with VSCode

Now that you have installed VSCode, you should spend some time becoming familiar with it.
If you are new to it, and especially if you are new to IDEs in general, we strongly recommend
watching [VS Code for Absolute Beginners | 2026](https://www.youtube.com/watch?v=lWEKiak0WVU).

:::::::::::::::::: callout

## AI Features in VSCode

By default, a new installation of VSCode will have built-in AI features enabled, and we recommend
you turn them off initially. The "VS Code for Absolute Beginners" video has instructions for doing this
at timestamp 42:47.

::::::::::::::::::

## Files and Folders

A **file** holds information, such as a document, an image, or the code for a program. A **folder**
holds files and other folders. Programmers often call a folder a **directory**, but the two words mean
the same thing for our purposes.

When you write code, you need to know which folder your files are in. In VSCode, you will usually
start by opening the folder you want to work in.

:::::::::::::::::: challenge

## Create and Find a File

1. In VSCode, select "File" and then "Open Folder..." from the menu bar.
2. Go to your Documents folder, create a new folder named `workshop-practice`, and open it. If
   VSCode asks whether you trust the authors of the files in this folder, choose "Yes". You are the
   author!
3. Create a new file named `notes.txt` in the folder, type a sentence in it, and save it.
4. Without using VSCode, find `notes.txt` on your computer.

:::::::::::::::::: solution

- **To create the folder:** in the window that appears after "Open Folder...", click "New folder" on
  Windows or "New Folder" on MacOS. Name it `workshop-practice`, select it, and click "Select Folder"
  or "Open".
- **To create the file:** the Explorer panel on the left of VSCode shows the name of your folder. Move
  your mouse over that name and click the "New File..." icon next to it. Type `notes.txt` and press
  <kbd>Enter</kbd>/<kbd>Return</kbd>.
- **To save the file:** press <kbd>Ctrl</kbd>+<kbd>S</kbd> on Windows and Linux, or
  <kbd>Cmd</kbd>+<kbd>S</kbd> on MacOS. A dot next to the file's name in its tab means that it has
  changes you haven't saved yet.
- **To find the file:** open File Explorer on Windows or Finder on MacOS, go to Documents, and open
  `workshop-practice`. Windows may show the file as `notes`, because it can hide the ending of a
  file's name.

::::::::::::::::::

::::::::::::::::::

:::::::::::::::::: keypoints

- VSCode is the program we will use to write code.
- "Folder" and "directory" mean the same thing.
- Open the folder you want to work in, and save your files there.

::::::::::::::::::
