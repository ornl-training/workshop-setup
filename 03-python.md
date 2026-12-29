---
title: Installing uv for Python
teaching: 5
exercises: 0
---

## Python and uv

[Python](https://python.org) is a popular language for research computing, and great for
general-purpose programming as well. Installing all of its research packages individually can be a
bit difficult, so we will use [uv](https://docs.astral.sh/uv/) to install and manage Python.

## Installing uv

Follow the [uv installation instructions](https://docs.astral.sh/uv/getting-started/installation/)
to install uv on your system. We will use uv to install Python as a part of the workshop, so you do
not need to install Python yourself.

## Verifying the Installation

If VSCode was open while you installed uv, close all of its windows and launch it again so that it can
find uv. Then open a terminal by selecting "Terminal" and then "New Terminal" from the menu bar. On
Windows, this should be a Git Bash terminal, as set up in
[Installing the Bash Shell](01-shell.md). Then run:

```bash
uv --version
```

If uv is installed, you should see a message that starts with `uv`, followed by a version number.
