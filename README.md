# MarkPad

**MarkPad** is a native WYSIWYG Markdown editor for Windows, by Optimax. It edits Markdown the
way a word processor edits a document: you see headings, lists, links, tables and pictures as
they look, and you type, select and format as you would in a word processor, while the file
stays plain Markdown that any other program reads.

![MarkPad in its light theme, editing a Markdown document](screenshot-light.png)

![MarkPad in its dark theme, editing the same document](screenshot.png)

This repository holds MarkPad's **installers**, and nothing else. Download the newest from
**[Releases](https://github.com/optimax/markpad-releases/releases/latest)**.

## What it does

- **What you see is what you get.** The document is shown formatted as you type. The
  Markdown marks of the text the caret is in show too, so that you can change them, and
  **View > Raw Markdown Toggle** (F12) shows the whole file as it is.
- **Standard Markdown.** CommonMark, read as the Markdig library reads it, with tables, task
  lists, strikethrough, subscript and superscript, YAML front matter, and MarkPad's own
  `==underline==`.
- **A native Windows program.** MarkPad draws the text itself, with Direct2D: there is no web
  browser inside it, and it needs no .NET or other runtime.
- **Your work is kept safe.** Only the Markdown is saved to your files. Unsaved changes are
  kept aside every few minutes, never in your files, and offered back after a crash.
- **It keeps itself up to date.** **Help > Check for Updates** looks for a newer version at
  any time, and MarkPad looks once a day when it starts; **Download and Install** installs it
  when you say so.

## The guide and the manual

**[Getting Started](getting-started.md)** is a short tour of MarkPad, and **[the user
manual](user-manual.md)** tells everything it does, menu by menu: they are the guide and the
manual MarkPad itself opens with **Help > Getting Started** and **Help > User Manual** (F1),
to read before you download.

## Free and Pro

MarkPad is one program. Without a license it is **MarkPad Free**; with a license key from
Optimax it is **MarkPad Pro**; and once, for 30 days, it can be Pro on trial. Free opens and
saves every Markdown file Pro writes. STEAM files, books, e-books opened as Markdown, saving
as a web page, RTF, Word, PDF or an e-book, and code highlighted in its language's colors are
Pro's.

## Which file to download

| File | What it is |
| --- | --- |
| `MarkPadSetup.msi` | The installer for 64-bit Windows, most computers |
| `MarkPadSetup-x86.msi` | The installer for 32-bit Windows |
| `markpad.json` | Not to download: what MarkPad reads to find out about a newer version |

MarkPad runs on Windows 10 and 11. It is a native program: the installer needs nothing else.

The installers are not signed yet, so Windows asks *"Do you want to allow this app from an
unknown publisher to make changes to your device?"* when one runs. Each installer's SHA-256
is listed in `markpad.json`, and MarkPad checks it before it installs an update.

The *Source code* archives GitHub adds to every release hold only this page, its pictures,
the license agreement, the guide and the manual: MarkPad's own source code is not published.

MarkPad is commercial software, © Optimax Technologies Inc. Read its license agreement,
**[LICENSE.md](LICENSE.md)**, before you download it: the installer shows the same agreement,
to be accepted before it installs MarkPad.
