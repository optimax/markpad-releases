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
- **Made your own.** Four themes; stylesheets for how every kind of paragraph looks, on the
  screen and in print; your own keys for every command, or Vim's; panes where you drag them;
  and the rest in **Tools > Options**. Stylesheets, keys and panes are MarkPad Pro's.  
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
Optimax it is **MarkPad Pro**; and once, for 30 days, it can be Pro on trial, after which it
is Free again. Your Markdown files are the same in either: Free opens and saves every
Markdown file Pro writes.

**MarkPad Free** is a whole Markdown editor: the formatted view and the raw Markdown, every
kind of paragraph, links, pictures and tables, find and replace, spelling as you type,
auto-correct, the Text menu's line endings, printing, Vim keys, the four themes, up to five
documents open at once, unsaved changes kept aside and offered back after a crash, and
updates.

**MarkPad Pro** adds:

- **Documents and files:** books, and folders opened as books; STEAM files; e-books (EPUB)
  opened as Markdown; more than five documents at once, more windows, and a tab dragged out
  to a window of its own; Save All, AutoSave, Move To, Rename and Import Markdown; a tab
  pinned, several closed at once, and their paths and names copied; Reopen All Recent Files.
- **Saving and printing:** saving as a web page, RTF, Word or an e-book, Export as PDF,
  Print Preview, and printing with a stylesheet, headers and footers of its own.
- **Writing:** the Underline, Subscript and Superscript commands; a heading's level changed
  with Tab or a command; tables selected, made from text and back, and their columns dragged
  wider; bookmarks, and links to a heading made for you; pictures renamed and deleted; your
  own corrections and special characters, and the dates' formats; and the Text menu's
  commands on paragraphs: case, sorting, joining, wrapping, prefixes and suffixes, spaces and
  tabs.
- **Finding:** regular expressions, and Find in Files with its results.
- **Seeing:** the panes beside the text (the outline, links, images, bookmarks and find
  results), where you drag them, and the outline's look; paragraph types and numbers beside
  the text, and which paragraph markers show; Focus Mode; code highlighted in its language's
  colors; how long an alert takes to fade.
- **Making it your own:** stylesheets (Styles > Document Styles), the keys of every command
  (Tools > Keyboard Shortcuts), the settings file, the front matter edited in File >
  Properties, a document's own spelling language, and the color of the line under a word
  spelled wrong.

In Free, a Pro command is still on its menu, marked **PRO**: choosing it offers the trial.
What you set up in Pro stays in Free, unused, and comes back when Pro does.

## Which file to download

The files of the newest release, **MarkPad 1.0 (2026.12.1.2213)**:

| File | What it is | Size |
| --- | --- | ---: |
| `MarkPadSetup.msi` | The installer for 64-bit Windows, most computers | 5.4 MB (5,619,712 bytes) |
| `MarkPadSetup-x86.msi` | The installer for 32-bit Windows | 4.5 MB (4,730,880 bytes) |
| `markpad.json` | Not to download: what MarkPad reads to find out about a newer version | 1 KB (1,044 bytes) |

Their SHA-256 hashes:

| File | SHA-256 |
| --- | --- |
| `MarkPadSetup.msi` | `ebad08a42a373989cedaf466753bb65e65378bdd3d01ba7e40fe3d7072dab269` |
| `MarkPadSetup-x86.msi` | `11573da339ca232b94e22c44b083fa8e7408479ffba1c375a3694a9654753f62` |
| `markpad.json` | `fef66ef63dd8fe98df62246e906c8000746c86d76e67acbdd2e79b4e3d6bfa42` |

To check a file you downloaded, compare its hash with the one above, for example in
PowerShell:

```powershell
Get-FileHash .\MarkPadSetup.msi -Algorithm SHA256
```

MarkPad runs on Windows 10 and 11. It is a native program: the installer needs nothing else.

The installers are not signed yet, so Windows asks *"Do you want to allow this app from an
unknown publisher to make changes to your device?"* when one runs. Each installer's SHA-256
is also in `markpad.json`, and MarkPad checks it before it installs an update.

The *Source code* archives GitHub adds to every release hold only this page, its pictures,
the license agreement, the guide and the manual: MarkPad's own source code is not published.

MarkPad is commercial software, © Optimax Technologies Inc. Read its license agreement,
**[LICENSE.md](LICENSE.md)**, before you download it: the installer shows the same agreement,
to be accepted before it installs MarkPad.
