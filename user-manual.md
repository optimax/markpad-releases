# MarkPad User Manual

MarkPad edits Markdown the way a word processor edits a document. You see headings, lists,
links, tables and pictures as they look, and you type, select and format as you would in a
word processor; the file stays plain Markdown that any other program reads. Everything you
do, typing or a menu command, changes the Markdown, and only the Markdown is saved.

MarkPad follows CommonMark, the standard definition of Markdown, with a few common
extensions: tables, task lists, strikethrough, subscript and superscript, YAML front matter,
and `==underline==`, which is MarkPad's own.

For a short tour, open **Help > Getting Started**.

## Contents

[toc]

## Markdown in brief

Markdown is a way of writing formatted text in plain text. A few marks, the kind people
already typed in e-mail, say what is a heading, what is emphasized, what is a list or a link:
`# A heading`, `*this*` for emphasis, a `-` at the start of a line for a list. A Markdown file
(`.md`) is readable as it is, in any text editor, and a program that knows Markdown shows it
formatted: the headings as headings, the emphasis in italics, the marks themselves gone.
That is why so much is written in it: notes, documentation, the README of every project on
GitHub, messages in chat programs.

What you write, and what it makes:

| You write | It makes |
| --- | --- |
| A line of text, and a blank line after it | A paragraph (lines with no blank line between them are one paragraph) |
| `# Title`, `## Part`, ... `###### Detail` | Headings, the first level to the sixth |
| `*italic*` or `_italic_` | *italic* |
| `**bold**` or `__bold__` | **bold** |
| `~~struck~~` | ~~struck~~ (an extension) |
| `==underlined==` | ==underlined== (MarkPad's own extension) |
| `` `code` `` | `code` in a line of text |
| A line of three backquotes, lines of code, and another such line | A block of code, shown as written |
| `- item` or `* item`, one to a line | A list with bullets (indent a line to make it an item of an item) |
| `1. item`, `2. item`... | A numbered list |
| `- [ ] to do` and `- [x] done` | A task list, with boxes to check (an extension) |
| `> quoted text` | A quote |
| `[words](https://example.com)` | A link: the words, which go to the address |
| `![what it shows](picture.png)` | A picture |
| `---` on a line of its own | A horizontal rule |
| Two spaces, or a `\`, at the end of a line | A line break inside the paragraph |
| Lines of cells between `\|` marks, a line of `---` under the first | A table (an extension) |
| `\` before a mark: `\*` | The mark itself, not what it means |

In MarkPad you seldom need to type these marks: the menus, the toolbar and the keys write
them for you (Ctrl+B for bold, a paragraph type chosen in the box, Insert > Hyperlink...), and
you see the document formatted as you work. The marks are still there in the file, and
MarkPad shows those of the text the caret is in, so that you can change them (see [How
Markdown is shown](#how-markdown-is-shown)). You can also type them, as in any text editor, and
they take effect as you type; **View > Raw Markdown Toggle** (Ctrl+Shift+E or F12) shows the
whole file as it is.

## The window

From top to bottom:

- **The menus**: File, Edit, Search, View, Insert, Paragraph, Table, Format, Text, Styles,
  Tools, Compare, Window and Help. An item shows its keys beside it, and one that cannot be used now
  is greyed. Keep the pointer on an item for a second, or highlight it with the keys, and a
  tooltip says what it does; a recent file's, or a document's on the Window menu, says where
  its file is.
- **The toolbar**: New, Open and Save; Undo and Redo; Go Back and Go Forward; Find and
  Replace; the **paragraph type** box; Bold, Italic, Underline, Strikethrough, Inline code,
  Hyperlink, Bullet List and Numbered List; **MD**, which switches to the raw Markdown and
  back; `<p>`, **#** and **¶**, which show the paragraph types, numbers and markers;
  **Collapse All** and **Expand All**, as in the View menu; and Zoom Out, **100%** (the actual
  size) and Zoom In. The pointer on a button names it, with its keys: `Save (Ctrl+S)`.
  **View > Toolbar** hides it, and shows it again.
- **The tabs**, one for each open document (see [Tabs](#tabs)).
- **The document** in front, with the panes that are shown beside it: the outline (**View >
  Outline**), the links, the pictures, the bookmarks, a book and the find results (see
  **Panes beside the text**, under [The outline](#the-outline)).
- **The status bar**: whether the document is **Saved**, **Modified**, a **New document**
  or **Reloaded** (read again after another program changed it); where the caret is (in the
  formatted view its paragraph, numbered as in the gutter, and its position in it:
  `Paragraph 3 of 40, position 12`; in the raw Markdown view its line of the Markdown and its
  position on it: `Line 7, position 1`) and, while text is selected, how many characters are
  selected; **INS**, or **OVR** while what you type goes over what is there (the Insert key
  switches); how the file is encoded and what ends its lines; the file's full name; and,
  while the pointer is on a link, where the link goes. **View > Status bar** hides it, and
  shows it again.

The window's title is the name of the document in front, with a `*` before it while it has
unsaved changes (`* notes.md — MarkPad`) and `[Read-Only]` after it when it cannot be
changed. A chapter of a book has the book after its name: `chapter-1.md (novel.md.zip)`.

A right click in the text gives Cut, Copy, Paste, Undo and Redo, Image From File... and
Hyperlink... (as on the Insert menu), Generate Internal Link, Copy Link Address, and a
**Table** submenu of most of the Table menu's commands; in a table, the right click first
puts the caret in the cell that was clicked. A right click on a picture selects the picture
and gives its own menu: Cut, Copy, Rename Picture... and Delete Picture.

## Documents and files

### Opening

- **File > New** (Ctrl+N) starts an empty document in a tab of its own.
- **File > New Window** (Ctrl+Shift+N) opens another MarkPad window, with an empty document.
- **File > Open...** (Ctrl+O) opens a Markdown file (named `.md`, `.markdown`, `.txt` or
  `.text`: a text file is read as Markdown; or by an older name, `.mdown`, `.mkd`, `.mkdn` or
  `.mdwn`, which Save As does not offer) in a tab of its own, or several chosen together,
  each in a tab of its own; a file that is open already has its tab brought
  to the front. With **Tools > Open files in a new window** checked, it opens each in another
  MarkPad instead. A text file (`.txt`, `.text`) becomes the Markdown file of its name:
  `notes.txt` opens as `notes.md`, with unsaved changes, and Save writes `notes.md`, leaving
  `notes.txt` as it is (a chapter of a book stays the book's file).
- **File > Open in New Window...** always opens the file in another MarkPad.
- A **STEAM file** (`.steam`, MaxWrite's documents) opens as Markdown (MarkPad Pro):
  `report.steam` becomes `report.md`, in the same folder, with unsaved changes. Its
  headings, lists, quotes, code, bold, italic, strikethrough, underline, inline code, links,
  linked pictures, rules and tables come through. A message names what Markdown cannot show,
  such as fonts, colors, spacing, the document's own styles and pictures kept inside the
  file. **Save** writes `report.md`, and the STEAM file stays as it is. If `report.md` is
  there already, Save asks before replacing it, and AutoSave leaves it. Until it is saved,
  **Reload from Disk** reads the STEAM file again, and opening the STEAM file again brings
  its tab to the front. **Export As** can still write it as STEAM, but asks first whether to
  lose what STEAM cannot keep.
- An **e-book** (`.epub`) opens as one Markdown document (MarkPad Pro): `Novel.epub` becomes
  `Novel.md`, in the same folder, with unsaved changes, its chapters one after another. Its
  headings, paragraphs, bold, italic, underline, strikethrough, superscript, subscript, code,
  links, lists, quotes, rules, tables and pictures come through, a link between chapters
  leading to the heading it led to; its title, authors and language are the front matter's, and
  its cover is the first picture. Its pictures are written to `Novel.images`, beside it. Its
  styles and fonts are left out. **Save** writes `Novel.md`, and the e-book stays as it is; as
  for a STEAM file, Save asks before replacing a `Novel.md` there already, and **Reload from
  Disk** reads the e-book again until it is saved.
- **File > Open Recent** lists the files opened last, newest first, and a file whose tab you
  close goes to the top of it. **Reopen All Recent Files** opens each of them that is still
  there, in a tab of its own, the newest in front; of the books and folders, only the newest,
  as one book is open at a time. **Clear Recent Files** forgets them. How many are kept is a
  setting (**Tools > Options > Files**).
- **Dropping** a file on the window opens it. Dropping pictures on a document puts them in
  it (see [Pictures](#pictures)); dropping several documents opens each in a tab of its own.
- A file named on the **command line** opens when MarkPad starts; with `--read-only` it
  opens read-only. Several files open each in a tab of its own, the first in front.
- A file opened from **Explorer** (a double click, or Open with) while MarkPad is running
  opens in a tab of a MarkPad window that is open, and so does one named on the command line
  without `--read-only`. With **Tools > Options > Files**' "A file opened from Explorer opens
  in a new window" checked, it opens in a window of its own.
- With **Tools > Reopen last document at startup** checked, MarkPad opens the documents you
  had open when it last closed, each with the caret where it was, and the one that was in
  front in front. It does so too when a double click on a file in Explorer starts it (no
  MarkPad was running): the file opens after them, in front. A second window, or one
  started for a file read-only, opens only its file.

Open, Save As and Export As start in the folder of the document in front; for a document with
no file yet, in the folder a document was last opened from. With that option off (Tools >
Options, Files), the Open dialog starts in the folder a document was last opened from,
whichever way it was opened, and the others where Windows last saved a file.

### Tabs

Each open document has a tab above the text, which says its name, with a dot after it while
it has unsaved changes; the pointer on a tab shows its file's full name. A click on a
tab brings its document to the front. A new, empty document you have not typed in gives its
tab to the next file you open.

- **File > Close Tab** (Ctrl+W or Ctrl+F4), the **x** on a tab, or a middle click on it
  closes the document, asking first about unsaved changes. Closing the last one leaves a
  new, empty document in its place, or, with **Tools > Options > Files**' "Closing the last
  tab closes the window" checked, closes the window.
- **View > Next Tab** (Ctrl+Tab) and **Previous Tab** (Ctrl+Shift+Tab) go round the tabs.
- **The Window menu** lists the documents open, numbered in the tabs' order (Alt+W, then a
  number, for the first nine), the one in front checked; choosing one brings it to the front.
  Its **Windows...** lists them with their files' sizes, times and folders and their
  paragraphs, sorted by any column (click its header; an arrow in it shows which way);
  choose one or several, then **Activate**, **Save**, **Close Window(s)**, **Sort Tabs**
  (all the tabs, in the list's order: by the column it is sorted by, or by name), **Move Up**
  or **Move Down** (along the tabs). The tabs behind the list change at once, and the list
  stays open until you close it. The tabs' order is kept for the next start.
- When the tabs do not fit, the mouse wheel over them scrolls them, and so do the arrows at
  either end of the strip (hold one to keep going); the tab in front is kept in sight. A very
  long name is cut short.
- **A right click on a tab** gives its menu: **Close**; **Close Multiple Tabs** (all of them,
  all but this one, those to its left, those to its right, those with no unsaved changes), each
  asking about unsaved changes, a Cancel stopping it, and never closing a **pinned** tab; **Pin
  Tab** or **Unpin Tab**; and **Save**, **Save As...**, **Rename...** and **Reload from Disk**
  for that tab's document, which comes to the front; **Copy Path**, which puts the full name of
  that tab's file on the clipboard; **Copy Name**, which puts its name alone there, without its
  folder; and **Open Containing Folder**, which opens the file's folder in File Explorer with
  the file selected in it (for a chapter of a book, the book's file). Rename gives the file
  another name in its folder (with its extension when you type none). A pinned tab shows a
  pin before its name and is tinted blue.
- **Drag a tab** along the strip to put it in another place among the tabs. While you drag
  it, a line between the tabs shows where it will go, in the color and thickness of the line
  the Outline shows for a dragged heading (Options > View, Drop line thickness), and it moves
  there when you let it go. Drag it beyond the last tab and it goes last, beyond the first
  and it goes first, even when the tabs do not all fit and the strip has to scroll to show
  the line. The order is remembered with them. **Drag it out of the window** and let it go
  there, and its document opens in a new window (read-only if it is) and its tab closes
  here; a document with unsaved changes, or never saved, is saved first if you agree. The
  window's only tab stays where it is. Let it go over **another MarkPad's window** instead,
  and it moves there: its document opens in a tab of that window, and its tab closes here; if
  it was this window's only tab, this window closes.
- Closing the window asks about each document with unsaved changes in turn, bringing it to
  the front; **Cancel** keeps the window open.

Each document keeps its own undo history, its caret, its view (formatted or raw Markdown)
and the links followed in it. The menus, the toolbar, the status bar, the outline and the
find bar are the document's in front. The zoom, the document width, the stylesheets and the
front matter's view are the window's, the same for every tab. When a document's file has
been changed by another program while its tab was behind, it is looked at as its tab comes
to the front.

### Saving

- **File > Save** (Ctrl+S) writes the document to its file; a new document is given a name
  first.
- **File > Save As...** (Ctrl+Shift+S) writes it to a file you name, as Markdown or text, and
  the document is that file from then on.
  Saved in another folder, its links and pictures that are paths from its folder are written
  again, so that they lead where they led.
- **File > Export As...** writes a copy of the document as Markdown, STEAM, a web page, RTF,
  Word or an e-book, and leaves the document as it is, with its own name and any unsaved
  changes: see [Exporting as a web page, RTF or Word](#exporting-as-a-web-page-rtf-or-word).
- **File > Move To...** moves the document's file to another folder, or gives it another
  name, in the Save dialog; the document goes with it, with any unsaved changes. Its
  pictures' folder goes too, renamed after it, and its links that are paths from its folder
  are changed to lead where they led (saved at once if it had nothing unsaved). It is off
  for a chapter of a book, a read-only document, one never saved, and in the raw view.
- **File > Save All** writes every document with unsaved changes to its file, one tab after
  another. One that has no file yet comes to the front and is given a name; Cancel stops
  there. It has no key of its own: Tools > Keyboard Shortcuts can give it one.
- **File > Reload from Disk** throws away the changes since the last save and reads the file
  again.

A file is saved the way it was found: in its encoding (UTF-8, with or without a byte-order
mark, UTF-16, or Windows-1252 for an older file that is not UTF-8) and with its own line
endings (CRLF, LF or CR). A file opened and saved without a change is, byte for byte, the
file it was. A save is written beside the file first and then put in its place, so a save
that fails leaves the old file as it was. Just after a file is saved, other programs often
look at it for a moment (a virus scanner, Windows' search, a program that syncs your
folders): a save made while one of them has the file waits for it, for about a second, and
only then says that it could not save.

**Undo back to where you saved**, and the document has no unsaved changes again.

### Other File commands

- **File > Import Markdown...** puts the text of another Markdown file in at the caret. This
  document keeps its own name and file; it is an insertion, not an opening.
- **File > Read-Only** makes the document one to read and not change, or one that can be
  changed again: see [Read-only documents](#read-only-documents).
- **File > Print...** (Ctrl+P) prints the document on the printer you choose in Windows' Print
  dialog, with an inch of margin around the text. The dialog prints all the pages, the current
  one (the page the caret is on) or the pages from one to another. It is printed as it is shown,
  or, where the stylesheet has a section for printing (`PRINT`, see
  [Stylesheets](#stylesheets)), with that section laid over the one it is shown with: what it
  says of a style is printed its way, and the rest as shown. So a document shown white on black
  can print black on white. Each page has a header and a footer, a line each in the margin: by
  default no header, and "Page 1 of 3" and so on below the text. **Tools > Options >
  Printing** changes their words, and the stylesheet's `PRINT` section their font, color and
  where they go. In the raw Markdown view it prints the Markdown, as the view shows it.
- **File > Print Preview...** (Ctrl+F2) shows the pages as they print on your default printer's
  paper, header, footer and all, in a window as big as MarkPad's and in its place. Its bar,
  drawn as the toolbar is, has **Print**, which prints the document as File > Print does; the
  magnifying glasses, which zoom out and in, with the zoom level between them (and the fit,
  such as "(page width)", while the pages are fitted to the window); **Actual size**, **Page
  width**, **Whole page** and **Two pages**, which fit the pages to the window; and **Paper**,
  one of your default printer's papers, upright (Portrait) or on its side (Landscape): the
  pages are laid out on it again, and Print starts the Print dialog with it. Two pages shows
  facing pages, as a book has them: odd pages on the right and even pages on the left, page 1
  alone on the right. MarkPad keeps the paper you choose there: the next preview and File >
  Print start with it. Scroll, or press Page Down and Page Up, to turn the pages. Escape closes
  it. Its **Pages** box chooses which pages it shows and prints: empty for all; pages and
  ranges such as `1-3, 8-` (to the end); `current` for the page the caret is on; `odd` or
  `even`, alone or with ranges (`2-10, even`); what is none of these gives the box a red edge,
  and changes nothing. Print passes the choice on to the Print dialog (which shows a single
  range; odd, even and several ranges print when the dialog is left at All).
- **File > Export as PDF...** asks where to save the PDF, and prints the document into it as
  File > Print does, on the paper Print starts with, by Windows' Microsoft Print to PDF
  printer and without the Print dialog. The PDF has the text as text, to search and copy, but
  its links do not work and it has no bookmarks. If Windows has no Microsoft Print to PDF
  printer, MarkPad says so; it can be added in Settings > Optional features, or in Turn
  Windows features on or off.
- **File > Properties...** shows the document's counts (paragraphs, headings, words...),
  its file's details (its size in bytes, and as 27KB or 2.3MB), and its front matter, which
  you can change there. Made bigger by its edges or its corner, it gives the front matter
  more room.
- **File > Exit** closes MarkPad, asking first about each document with unsaved changes.

### When another program changes the file

When its file has been changed by another program, MarkPad asks, when you come back to it,
whether to read it again. With **Tools > Read changed files again without asking** checked (the
default), it simply reads it again when the document has no unsaved changes of its own, and
does so at once, even while you are working in another program: what you see is the file as it
is now, and the status bar says **Reloaded** where it says Saved, until you change it. A pale
yellow notice over the top of the document says so too: while you are in MarkPad, it fades
away over a few seconds (Tools > Options > View says how long: half a second to a minute);
if you go to another program before it has gone, it is whole again, and fades from the start
when you come back. Or click its X. When the document has unsaved changes, it still asks
when you come back. If you answer No, MarkPad does not ask again about later changes to the
file; when you save, it asks first whether to save over the changes made outside, even after
you rename or move the file, and AutoSave leaves them alone. The same goes for a changed
file MarkPad could not read. When the file has been deleted or moved, MarkPad says so, and
the document stays open as it is: save it to keep it.

For a document in a tab behind another, MarkPad says and asks nothing until you turn to its
tab. It still reads the file again at once when that loses nothing, but the notice, a
question, or the word that the file was deleted comes when its tab comes to the front.

## Books

A book is a zip archive of a folder of Markdown files, its chapters, named `.md.zip` (or
`.markdown.zip`). A chapter is a file named `.md`, `.markdown`, `.txt` or `.text`. Each
chapter's pictures are in a folder named after it: `my-chapter.md` has `my-chapter.images/`.
You can make one yourself by zipping such a folder. Books, and folders opened as books, are
MarkPad Pro's.

- **File > Open...** opens a book too. It is shown in the **Book** pane, at the left of the
  window. The pane's header names it, as `Book: novel`; point at the name to see where the
  book is, and right-click the header for the book's menu. Below it are the book's chapters,
  each with a document icon: the Markdown files at its top. A `TOC.md` comes first if it has
  one, then the others in the book's own order, the order they are stored in; a new chapter
  goes at the end. Double-click a chapter (or select it and press Enter) to open it in a
  tab.
- **File > New Book...** makes a book where you say, with no chapter yet, and shows it in the
  pane.
- The pane's **+** button, or **New Chapter...** on a book's right-click menu, asks for a
  chapter's title, and makes the chapter with that title as its heading, named after it
  (`The Second Part` is `the-second-part.md`), and opens it. A link in a chapter to a chapter
  the book does not have yet asks whether to make it too.
- To put the chapters in another order, drag a chapter up or down the pane: a line shows
  where it will go. Or right-click it for **Move Up**, **Move Down**, **Move to Top** and
  **Move to Bottom**, or select it and press Alt+Shift+Up, Alt+Shift+Down, Alt+Shift+Home or
  Alt+Shift+End. The book is saved in its new order at once. `TOC.md` always stays first,
  and the links in it are yours to change.
- To rename a chapter, right-click it and choose **Rename...**, or select it and press F2.
  A name typed without an extension keeps the chapter's own, and a chapter's name must end in
  `.md`, `.markdown`, `.txt` or `.text`. The chapter keeps its place in the book, which is
  saved at once. A chapter open in a tab is renamed there too, with any unsaved changes. Its
  pictures' folder is renamed with it (`old-name.images` becomes `new-name.images`), and
  every link to the chapter or its pictures, in it and in the other chapters (`TOC.md` too),
  is changed to lead there still, a `#section` kept. In a chapter open in a tab the links
  change there, as a change you can undo; one with nothing unsaved is saved at once.
- **Save** saves a chapter into its book. **Save As** saves it to a file outside the book.
  The title bar names the book after the chapter, `chapter-1.md (novel.md.zip)`, and the
  status bar and the chapter's tab (point at it) give the book's full name before it:
  `D:\Books\novel.md.zip › chapter-1.md`. A chapter's tab shows a small document before its
  name, as the Book pane does: it closes when the book does. A file of a folder has none.
- A picture you put into a chapter (Image From File..., a drop, a paste) goes into the
  chapter's own folder in the book, `my-chapter.images/`. (Pictures already in a book stay
  where they are; their links keep working.)
- **Close Book**, the eject sign (a triangle over a bar) at the top of the Book pane, or on
  the book's menu, closes the book: its chapters that are open are closed first. The pane's
  own **×** only hides the pane. A book with a chapter changed has unsaved changes, as a document has, and
  you are asked once whether to save them: Yes saves every changed chapter into the book, No
  lets the changes go, and Cancel keeps the book open. A pinned chapter is asked about too,
  even unchanged: OK closes it, and Cancel keeps it, and the book, open.
- One book is open at a time. Opening another book or a folder, or making a new book, closes
  the one that is open first, as Close Book does. If you cancel when asked about the book's
  changes, that book stays open and the other is not opened.
- The recent files list the book itself, and a book open when MarkPad closes is in the pane
  again at the next start, when it reopens the last documents.
- The pane's text is in the font of the document's text, at its size and zoom, as the
  outline's is. It is one of the panes beside the text (see **Panes beside the text**, under
  [The outline](#the-outline)): beside the outline at first, and there while a book is open.

While a book is open, MarkPad works on a copy of its files in a temporary folder, which it
deletes when you close the book. The same book open in two MarkPad windows has a copy in
each, and the last save wins.

**File > Open Folder...** opens a folder as a book: a book unzipped. Its Markdown files are
its chapters, listed in the Book pane by their names (`chapter-2` before `chapter-10`), as a
folder keeps no order of its own, and so its chapters are not moved. Everything else above
works the same, except that there is no archive and no copy: a chapter is saved where it is,
and a new chapter or picture is put in the folder. Closing it only takes it out of the
pane: its files that are open stay open, as files of their own, and the folder is left as it
is. The pane's header says `Folder: notes`, and the title bar names the folder after the
chapter: `chapter-1.md (notes)`. The pane follows the folder: a file added to it, deleted or
renamed, in MarkPad or elsewhere, is shown there at once.

A book and a folder can be saved as each other, from the File menu or a book's right-click
menu in the pane:

- **File > Save Book to Folder...** copies the book's files into a folder you pick (one with
  files in it already is asked about first). The folder takes the book's place in the pane.
- **File > Save Folder as Book...** saves a folder opened as a book as a `.md.zip` where you
  say, the folder's name offered. The book takes the folder's place in the pane. It holds
  what the pane lists, the chapters, and the pictures they show that are in the folder
  (in a chapter's pictures' folder or anywhere else in it); nothing else of the folder goes
  into the book, which is not a zip archive of anything at all. The book is put in order as
  it is made: each picture goes into the pictures' folder of the chapter that shows it
  (`my-chapter.images/`), one that several chapters show into `shared.images/`, and the
  chapters' links to them are changed to match. Only the chapters are left at the top. The
  folder itself stays as it was.

Each applies to the book of the document in front, or else to the one selected in the pane.
As saving a document saves all of it, the chapters with unsaved changes are saved first,
into the book or folder you save from; then the chapters that are open become the new one's.

**File > Save Tabs as Book...** saves the documents of all the tabs, as they are now, as the
chapters of a new `.md.zip` where you say, in the tabs' order, each with the pictures it
shows (copied into its chapter's pictures' folder). The book opens in the Book pane, and each
tab is its chapter from then on, with nothing left to save. A document's own file stays as
it was: the book has a copy. A book open before is closed.

## Writing

Type as you would in a word processor.

- **Enter** ends a paragraph and starts the next. In a heading, the next paragraph is an
  ordinary one; in a list, it is the next item; in a quote, more of the quote (Enter on an
  empty paragraph of a quote leaves it); in a code block, the next line of code (Enter at
  the end of the closing fence leaves it).
- **Shift+Enter** breaks the line without ending the paragraph (a hard line break: MarkPad
  writes a backslash at the end of the line).
- **Backspace** at the start of a paragraph joins it to the one before (a heading, too:
  its text goes to the end of the paragraph before); **Delete** at the end joins the next
  one to it. Spaces in front of a paragraph's text go first, one at a time. At the start
  of a list item, Backspace takes its bullet, number or check box off and makes it an
  ordinary paragraph.
- **Tab** and **Shift+Tab**: at the start of a heading, one level deeper or shallower
  (MarkPad Pro); in a list item, indent it under the item before or bring it back out; in a
  table, the next or the previous cell.
- **Ctrl+Z** undoes and **Ctrl+Y** redoes, as far back as the document was opened.
- **Auto-correct** puts common typing errors right as you type: "teh" becomes "the" as soon
  as a space, punctuation, Enter or Tab follows it, in your capitals ("Teh" becomes "The").
  Code is left as it is, and so is the raw Markdown. Ctrl+Z right after it takes the
  correction back, with the space or the punctuation that made it. **Tools > Options >
  Auto-correct** turns it off. In MarkPad Pro it lists the corrections there, which you can
  change; MarkPad Free corrects with the list MarkPad comes with.
- **Spelling** is checked as you write: a word spelled wrong has a wavy red line under it
  (the word you are typing only once you leave it; in MarkPad Pro, Tools > Options >
  Auto-correct sets the line's color). A right click on it offers what it could be, in
  semibold, **Ignore All** (for as long as MarkPad runs) and **Add to Dictionary** (Windows'
  own, which other programs share). Code, addresses, words with digits and words in capitals
  are not checked, nor is the raw Markdown. The language is the front matter's
  (`language: fr-FR`, in MarkPad Pro), or else Windows' own, in the languages Windows has
  (Settings > Time & language). Text in a language Windows has no dictionary for is not
  checked, and a notice over the page says so, once, and where to add the language; it stays
  until you close it with its X. Only the part of the document you see is checked, and the
  rest as you scroll to it, so a long document is as quick to open and to work in as a short
  one. **Tools > Check Spelling as You Type** turns it off and on again.
- **Cut, Copy and Paste** (Ctrl+X, Ctrl+C, Ctrl+V, or Windows' traditional Shift+Delete,
  Ctrl+Insert, Shift+Insert) work on text. Pasted text has its line endings made the
  document's own. **Select All** is Ctrl+A. Ctrl+Delete and Ctrl+Backspace delete a word,
  after the caret and before it.
- **Insert** switches overwrite mode on and off. While it is on, what you type takes the
  place of the characters after the caret instead of pushing them along, the caret is a
  block over the character it will replace, and the status bar says **OVR** (**INS** while
  it is off). At the end of a paragraph, or before a line break, what you type is added as
  usual, and selected text is replaced as usual. Where the caret shows a Markdown mark (the
  `**` of bold text), what you type replaces the mark. It holds for every tab until you
  press Insert again.
- **Edit > Copy to Clipboard** (MarkPad Pro) puts names of files on the clipboard: **Copy
  Current Full File Path** the full name of the document's file, its folder and all; **Copy
  Current Filename** its name alone; **Copy Current Dir. Path** its folder (for a chapter of
  a book, the book's); **Copy All Filenames** and **Copy All File Paths** the names, or the
  full names, of the files of all the open documents, one to a line, in the tabs' order.
  Each is off while there is no file to copy.
- **Edit > Go To...** (Ctrl+G) moves the caret to a paragraph, numbered as in the gutter, or
  to a paragraph and a column of its text (`12` or `12:5`; the Markdown's marks are not
  counted). It offers where the caret is.

The arrows, Home, End, Page Up and Page Down move the caret; with Ctrl they move by words
and to the ends of the document, and with Shift they select.

## How Markdown is shown

MarkPad shows what the Markdown means, not its marks. `**bold**` is shown **bold**, a `#`
heading as a heading, a `>` quote as a quote. When the caret goes into something that marks
have made, its marks show, so that you can see and change them; when it leaves, they are out
of sight again. The marks are never taken out of the file: what you see is always the
Markdown, shown.

As CommonMark has it:

- A paragraph is ended by a blank line. Lines one after another, without a blank line
  between them, are one paragraph, joined with a space where they break (a soft line
  break).
- A line ending with a backslash, or with two or more spaces, breaks the line inside the
  paragraph (a hard line break: what Shift+Enter makes).
- The blank lines Markdown needs between blocks are not shown as empty paragraphs. An empty
  paragraph that you make with Enter is kept.

## Formatting text

The **Format** menu, the toolbar and the keys make the selected text:

| Format | Keys | Markdown |
| --- | --- | --- |
| Bold | Ctrl+B | `**text**` |
| Italic | Ctrl+I | `*text*` |
| Underline | Ctrl+U | `==text==` (MarkPad's own) |
| Strikethrough | | `~~text~~` |
| Inline code | Ctrl+\` | `` `text` `` |
| Subscript | | `~text~` |
| Superscript | | `^text^` |

Underline, subscript and superscript are MarkPad Pro's. Used on text that has the format, a
command takes the format away. With nothing selected:

- in text that has the format, it takes the format away from it;
- in a word, or touching one, it formats the whole word, and the caret stays where it was;
- anywhere else in text, it puts in an empty pair of marks with the caret between them, ready
  for what you type;
- in an empty paragraph, heading or list item, where a pair of marks alone would be a line,
  the format waits for what you type next, and the menu shows it checked: what you type goes
  in with it, and so does the rest of what you type there. Several formats can wait at once,
  and the command again takes one back. Moving the caret first drops them.

Inside inline code nothing else is formatted: what is between the backticks is text as it is.
A line is not broken after a hyphen in it either: `en-US` stays whole.

**Format > Clear Formatting** (Ctrl+Space) takes every format off the selected text, where
it has one: bold, italic, underline, strikethrough, subscript and superscript. Inline code
and links stay as they are: they are what the text is, not how it looks.

## Paragraph types

The **paragraph type** box on the toolbar says what the caret is in, and changes it: a
paragraph, Heading 1 to 6, a bullet, numbered or task list item, a quote, a code block or a
table of contents. On a horizontal line it says so, but a line is not chosen there:
**Insert > Horizontal Rule** puts one in. The **Paragraph** menu has the same, with keys:

| Command | Keys |
| --- | --- |
| Heading 1 to Heading 6 | Ctrl+1 to Ctrl+6 |
| Paragraph (an ordinary one) | Ctrl+0 |
| Increase Heading Level | Ctrl+= |
| Decrease Heading Level | Ctrl+- |
| Ordered List | Ctrl+Shift+[ |
| Bullet List | Ctrl+Shift+] |
| Task List | Ctrl+Shift+T |
| Quote | Ctrl+Shift+Q |
| Code Fences | Ctrl+Shift+C |
| Front Matter | |

The heading levels work on every paragraph the selection touches, each made a heading of
that level; **Increase** and **Decrease Heading Level** move each of them one level. A list
item made a heading stays in its list. The list, quote and code commands work on every
paragraph the selection touches too, and each is a toggle: used on what is already that
kind, it makes ordinary paragraphs of it again. **Code Fences** puts the paragraphs in a
block of code between ```` ``` ```` fences, or takes them out of one. **Insert > Horizontal
Rule** (Ctrl+Shift+L) puts a line after the block the caret is in. All of it is one step of
the history.

A heading's level is also changed with **Tab** and **Shift+Tab** at its start. That, and
Increase and Decrease Heading Level, are MarkPad Pro's.

## Lists

- **Enter** in a list item starts the next item; **Enter** in an empty item ends the list,
  and the paragraph is an ordinary one.
- **Tab** at the start of an item, a new empty one too, indents it under the item before;
  **Shift+Tab** brings it back out.
- A numbered list numbers its items in turn, carrying on from the item above.
- A **task list** item has a box: a click checks it or clears it (`- [ ]` and `- [x]` in the
  Markdown). **Insert > Checkbox** makes the paragraph a task item.

The toolbar's **Bullet List** and **Numbered List** buttons do what the Paragraph menu's
commands do. A list's bullets, one for each depth, are the stylesheet's to choose
(see [Stylesheets](#stylesheets)).

## Links

- **Insert > Hyperlink...** (Ctrl+K, and the toolbar's Hyperlink button) makes the selected
  text a link, or changes the address of the link the caret is in. An empty address takes
  the link away and leaves its text, as the dialog says for a link that is there already.
  With no text selected and the caret in no link, it is greyed out.
- **A link to another document, by typing `[[`.** Type two opening brackets: a list opens at
  the caret with the Markdown documents in the folder of the document you are writing.
  Type some of a name to narrow it, choose with Up and Down, and press Enter or Tab, or
  click a line: what you typed becomes a link to that document, `[Notes](Notes.md)`, as
  one edit. Escape puts the list away and leaves the brackets as you typed them.
  - **Another folder:** the list has the folders too (`sub/`), and `../` for the folder
    above. Taking one, or typing its name and a slash, lists what is in it:
    `[[sub/Notes` makes `[Notes](sub/Notes.md)`.
  - **A heading:** after a document's name, type `#` for its headings:
    `[[Notes#Plan` makes `[Plan](Notes.md#plan)`. `[[#` alone lists the headings of the
    document you are in.
  - **Your own text for the link:** type it after a `|`: `[[Notes|see my notes` makes
    `[see my notes](Notes.md)`.
  - **A new document:** for a title no document has, the last line of the list is **New
    document "name.md"**. Its file is named as a wiki names its pages: the title without
    its articles and conjunctions (a, an, the, and, or, but, nor), in lowercase, with
    hyphens between the words, so `[[The Beta and Notes` offers `beta-notes.md`. Taking
    it makes that file in the folder, with the title as its heading, and links to it:
    `[The Beta and Notes](beta-notes.md)`. (Undo takes the link back; the file stays.) In
    a chapter of a book it makes a chapter, asking first, as following a link to a
    missing chapter does.
  - **Typing the closing `]]`** takes the document or the heading you named in full, or
    makes the new document; anything else stays as you typed it. The title you typed is
    the link's text: `[[notes]]` makes `[notes](Notes.md)`. A title also names the
    document whose own name comes out the same once simplified so: `[[the beta notes]]`
    links to `Beta Notes.md`, or to `beta-notes.md` where there is one.

  A document not saved yet has no folder, so it is offered its own headings only. Nothing
  is offered in code. **Tools > Options > Editing** has a box that turns the list off.
- **Insert > Remove Hyperlink**, with the caret anywhere in a link, makes the whole link
  plain text again: its address goes, and its text stays as it is, bold and all.
- **Ctrl+click** follows a link (in a read-only document, a plain click does). The pointer
  is a hand over a link while Ctrl is held. The status bar says where the link goes.
- **Generate Internal Link** (the text's right-click menu; MarkPad Pro) copies a link to the
  heading of the part the caret is in: the heading it is on, or the last one before it. Its
  text is the selected text, or else the heading's. Paste it anywhere to link to that part;
  the status bar says "Link copied". The outline's right-click menu has it too, for the
  heading you right-click.
- **Copy Link Address** (the text's right-click menu) copies the address of the link you
  right-click, as it is written in the document: `https://example.com`, `notes.md` or
  `#a-heading`. It is greyed out outside a link, and it works in a read-only document too;
  the status bar says "Link address copied".
- A link to a heading of this document puts the heading at the top of the window.
  **Edit > Go Back** (Alt+Left, or the toolbar's left arrow) returns to where you were
  before, as a browser does, and **Go Forward** (Alt+Right) goes to the heading again. Each
  link followed adds a step, a link that opens another Markdown file too: Go Back brings the
  tab you came from to the front, and opens its file again if you closed it. The steps are
  the window's, whichever tab you are in.

A link goes to one of three kinds of place:

- **A heading of this document**: `#heading-name`. The caret goes to the heading. A heading's
  name in a link is its text in lowercase, spaces made hyphens, letters, digits, hyphens and
  underscores kept and anything else left out (GitHub's rule); a second heading with the
  same name is `-1`, a third `-2`. The contents of this manual are such links.
- **Another Markdown file**: opened in a tab of its own (or its tab brought to the front),
  and a `#heading` after its name is gone to.
- **Anything else**: a web page, a picture, a folder, opened in the program Windows has for
  it.

## Pictures

A picture MarkPad copies or saves for a document goes into the document's own pictures'
folder, beside it and named after it: `notes.md` has `notes.images`. MarkPad makes the
folder when the first picture goes in.

- **Insert > Image From File...** copies a picture into the pictures' folder and puts it in,
  pointing at the copy. A document that has not been saved has no folder to copy into: save
  it first. A picture can be a PNG, JPEG, GIF, BMP, TIFF or WebP file, or an SVG, which
  Windows draws: sharp at any zoom, and printed as a picture of twice its size. Its text
  and the styles of a `<style>` element in it are drawn too, the text in its place among
  the shapes, with its outline and any fill, and along its paths. An SVG Windows cannot
  read shows a labelled box in its place, as a picture MarkPad cannot find does.
- **Insert > Image File Reference...** points the document at a picture where it is,
  copying nothing.
- **Insert > Sample Image** saves a made-up picture in the pictures' folder and puts it in.
- **Dropping** pictures on the document puts them in, copied into the pictures' folder
  first.
- **Pasting** a picture (**Edit > Paste**, Ctrl+V), when the clipboard has one and no text
  (a screenshot, a picture copied from a web page, picture files copied in Explorer), saves
  it in the pictures' folder as `pasted.png` (or `pasted-2.png`...), or copies the files
  there, and puts it in. **Undo** takes it out and deletes the file it saved (and the
  folder, if that leaves it empty); **Redo** saves it again. A document that has not been
  saved has no folder to save into: save it first.
- **Cutting or copying** text that shows pictures of the document's own pictures' folder takes
  the pictures with it. Pasted into another document, they are copied into that document's
  pictures' folder (as `pic-2.png` where another picture has the name already) and the text
  points at them there; pasted back into the same document, nothing is copied. A cut that
  leaves a picture shown nowhere in the document sends its file to the Recycle Bin. **Undo**
  takes the files back with the text, and **Redo** does it again.
- **Rename Picture...**, on a picture's right-click menu (MarkPad Pro), renames the
  picture's file, when it is on this computer and is not read-only. Every link and picture
  of the document that points at that file (and a link definition, `[name]: file.png`) is
  changed to the new name. A name without an extension keeps the picture's. **Undo** gives
  the file its old name back, and the addresses too. Other documents that point at the file
  are not changed.
- **Delete Picture**, on the same menu (MarkPad Pro), takes the picture out of the document.
  Its file goes to the Recycle Bin with it, without a question, when it is in the document's
  own pictures' folder and the document points at it nowhere else. For any other file (one
  the document shows or links to again, or one in `shared.images`, beside the document or
  anywhere else) MarkPad asks: **Yes** sends the file to the Recycle Bin too, **No** keeps
  it, and **Cancel** deletes nothing. **Undo** brings the picture back, and its file.

An address is written relative to the document's folder when the picture is on the same
drive, and as a `file:` address, with what an address cannot hold escaped, when it is on
another. A picture is shown at its own size, never wider than the text (nor larger than the
stylesheet says, if it says); a paragraph that is only a picture shows it in the middle (the
stylesheet can say otherwise). A picture that cannot be found is shown as a labelled box:
the document is never the worse for it. The pointer resting on a picture shows its title,
when the Markdown gives it one (`![text](picture.png "title")`).

## Tables

- **Table > Insert Table...** (and **Insert > Table...**) puts in a table with the columns
  you ask for: its header row, with the first header selected to type over. Add rows with
  the commands below.
- **Table > Convert Text to Table...** (MarkPad Pro) makes the paragraphs the selection
  touches (the caret's, without one) the cells of a table with the columns you ask for, row
  by row: the first row is its header, and empty cells fill the last row. A cell is a
  paragraph's text as it is written, its lines joined; a heading keeps its words. Paragraphs
  in a list, a quote or a table are not converted. One Undo takes it back.
- **Table > Convert Table to Text** (MarkPad Pro) does the opposite: each cell of the
  caret's table becomes a paragraph again, row by row, and an empty cell makes none. After
  Convert Text to Table it gives back the very text there was. A table in a list or a quote
  is left as it is.
- **Insert Table Row Above** and **Below**, **Insert Table Column Left** and **Right** add
  empty rows and columns beside the caret's.
- **Align Column Left**, **Center** and **Right** align the caret's column. **Align Column by
  Style** takes its alignment away again: its cells are aligned as the stylesheet says.
- **Select Table**, **Select Table Row** and **Select Table Column** are MarkPad Pro's.
  **Select Table** selects the whole table the caret is in. What you type or paste then
  takes its place; Backspace, Delete and Cut take it away. Copy copies its Markdown.
- **Select Table Row** selects the caret's row, from its first cell to its last. A click just
  left of a row, where the pointer becomes an arrow pointing right, selects that row.
- **Select Table Column** selects the caret's column, its cells whole. A click just above a
  column, where the pointer becomes an arrow pointing down, selects that column. Copy then
  copies the cells, one to a line; Delete, Backspace and Cut empty them (Undo puts their text
  back); typing, or a click anywhere, goes on from the start of the column's first cell.
- **Delete Row** (Ctrl+Shift+Backspace) takes away the rows the selection touches; **Delete
  Column** the caret's column; **Delete Table** the whole table.
- **Tab** and **Shift+Tab** go to the next and the previous cell.

A cell holds one paragraph: Enter does not split it. The right-click menu has the Table
menu's commands, but its conversions and Select Table Row and Column, in a Table submenu of
its own, for the cell that was clicked.

The columns share the width of the page as long as the cells of the table's second line are
in the Markdown (the line of dashes under the headers; in the raw view). `|---|-----|-|`
makes the second column five times as wide as the third and the first three times as wide;
colons count too, so `| :---: | -: |` is five to two. Tables that MarkPad puts in have `---`
in every column, so their columns are equal, and aligning a column keeps its width (MarkPad
writes `:-:`, not `:---:`).

To make a column wider or narrower (MarkPad Pro), drag the line between it and the next one
with the mouse: over the line the pointer becomes a double arrow, and a blue line shows
where it will go. Near where the two columns would be 1:1, 2:1, 3:1 or 4:1 (either way
about), the line snaps there and turns magenta. MarkPad then writes that second line of the
table again, its dashes shared as the columns are now drawn, in lowest terms with three
dashes at least: columns of 1:2 are `| --- | ------ |`. Undo takes it back.

## Other things to insert

- **Insert > Date and Time** (F5) types the date and the time at the caret, in the format
  **Tools > Options > Editing** gives (MarkPad Pro): letters that stand for the parts of the
  date, as in `yyyy-MM-dd HH:mm`. Left empty, and in MarkPad Free, it is the short date and
  time of your language. A letter alone is one of your language's formats: `d` the short
  date, `D` the long one, `t` the time, `f` the long date and the time, `M` the day of the
  month, `Y` the month of the year. The days and the months are named as your language names
  them, a month beside its day in the form your language gives it there. The date is in the
  calendar Windows has for you: the Japanese, the Hebrew, the Hijri or another one, with its
  own eras and months. Under the format, the Options dialog shows the date and time now as
  the format makes them, as you type. Below that, it offers a few formats, each with the
  date and time it makes now (a click on one puts it in the box), and under them it says
  what the letters of a format stand for.
- **A date, by typing `@`.** Type `@` and say the day in English: a list opens at the caret
  with the dates your words could mean, each with the date it would put in. Go on typing to
  narrow it (`@tom` leaves tomorrow), choose with Up and Down, and press Enter or Tab, or
  click a line: what you typed, the `@` with it, becomes the date, as one edit that Undo
  takes back. Escape puts the list away and leaves what you typed. Nothing is chosen until
  you have typed something after the `@`, so Enter right after an `@` is still Enter (Tab
  takes the first line then). The list knows:
  - `@today`, `@tomorrow`, `@yesterday`, `@now` (the date with the time);
  - a day of the week: `@friday` (the first one from today on), `@this friday`,
    `@next friday`, `@last friday`, where a week starts on Monday;
  - `@next week`, `@last month`, `@next year`;
  - `@in 3 days`, `@2 weeks ago`, `@in a month`, `@in 2 hours`;
  - `@end of month`, `@start of week`, `@end of next month`;
  - a date written out: `@nov 9`, `@25 december`, `@march 3rd, 2027`, `@2026-12-25`;
  - any of them with a time: `@tomorrow at 5pm`, `@friday 17:30`, `@today at noon`.

  The date goes in as `2026-11-18`, and a time after it as `17:00`. **Tools > Options >
  Editing** has the formats of both (MarkPad Pro; letters as above), and a box that turns
  the list off, after which an `@` is only an `@`. An `@` after a letter or a digit, as in
  an e-mail address, opens no list, nor does one typed in code. It works in the raw
  Markdown view too.
- **Insert > Special Character** puts in what the keyboard has no key for, in a submenu for
  each kind: punctuation (dashes, the ellipsis, the non-breaking space and hyphen; Ctrl+M
  puts in an em dash), quotes, symbols (the copyright and trademark signs and others),
  arrows, mathematics and currencies. **User Defined** has your own characters (MarkPad
  Pro): **Edit User-Defined Characters...** asks for them one a line, the character (or a
  few that go together) and, if you like, a name for it after a space (`★ Star`). The menu
  lists each by its name, with the character and its Unicode code beside it, and they are
  remembered.
- **Insert > Horizontal Rule** puts a line after the block the caret is in.

## Table of contents

**Insert > Table of Contents** puts `[TOC]` on a line of its own, after the block the caret
is in (or on the empty line it is on). Typing `[TOC]` on a line by itself does the same.
MarkPad shows it as a list of the document's headings, each on a line of its own, set in by
its level, and each a link to its heading: **Ctrl**+click goes to that heading (**Go Back**
comes back), and a plain click puts the caret on the line, as on any other. The arrow keys go
through the list a line at a time. Nothing in the list can be typed or deleted, and the
commands that would change the text at the caret are off there; **Enter** at the start of its
first line makes a paragraph above it, and at the end of its last line one below it. A
selection that holds the whole list deletes it, `[TOC]` too; one that reaches into it deletes
only the text outside it, and **Copy** of its lines alone copies their text. Find leaves the
list out: its words are the headings', found there. The list follows your edits: change,
add or remove a heading, and it changes with it.

The Markdown keeps only `[TOC]`, as Typora and other editors write it; with the caret on its
line, `[TOC]` shows, to edit or delete. It must be a paragraph of its own at the top level:
in a quote or a list, or with other text on its paragraph, it is just text.

A heading just above it, with nothing but blank lines between (`## Contents`, then
`[TOC]`), is its own title, and is not listed.

To list only some levels, say them after `TOC`: `[TOC 2]` lists the headings of the second
level and deeper, leaving out Heading 1, and `[TOC 2-4]` those of the second to the fourth.
**Insert > Table of Contents** puts `[TOC 2]` in a document whose first heading is its only
Heading 1, as a title usually is, and `[TOC]` in any other.

Its paragraph type is TOC: the toolbar's type box says **Table of Contents** on it (chosen
there elsewhere, it puts one in, as the Insert menu does). Its look is the stylesheet's
`tableOfContents`, **Table of Contents** in **Styles > Document Styles...**: the font, size
and weight of its lines, the room and border around it, and the room between its lines, as in
a paragraph: with none, they are as close as a paragraph's lines are, and a negative room pulls
them closer still. The room around it is around the whole list, not each line. Its headings
are in the links' color, not underlined, unless it gives a text color of its own.

A web page, Word or RTF file, e-book, PDF or printout made from the document has the table
of contents as a list of the headings, each a link to its heading.

## The Text menu

The Text menu is MarkPad Pro's, but for Convert Soft Line Breaks to Paragraph Breaks and EOL
Conversion.

- **Convert Case to**: **UPPERCASE**, **lowercase**, **Title Case** and **rEVERSE cASE**
  change the letters of the selection, or of the word the caret is in.
- **Join Paragraphs** makes the paragraphs the selection touches one, a space where each
  break was; with no selection, the caret's paragraph and the next.
- **Wrap at Column...** breaks paragraphs where a line would run past the column you give,
  at a space. Join Paragraphs puts them back together.
- **Delete Empty Paragraphs** and **Insert Empty Paragraphs** take out the empty paragraphs,
  or put one between every two blocks, in the selection or the whole document.
- **Remove Redundant White Space** takes out the spaces and tabs the text does not need: at
  the start and the end of a paragraph and of its lines, and all but one between two words.
- **Blank Operations**, as Notepad++ has them, work on each line of the paragraphs the
  selection touches, or of the whole document, lines of code too. **Trim Trailing Space**,
  **Trim Leading Space** and **Trim Leading and Trailing Space** take out the spaces and tabs
  at the ends of each line. **EOL to Space** makes each line ending of a paragraph a space
  (a hard break too) and joins the paragraphs as Join Paragraphs does; **Trim Both and EOL
  to Space** trims the lines first. **TAB to Space**, **Space to TAB (All)** and **Space to
  TAB (Leading)** make tabs spaces, and spaces tabs, with a tab stop every four characters.
  The Markdown's own syntax, such as a list's indent, and code spans are left as they are.
- **Remove Duplicate Paragraphs** takes out each paragraph or heading with the text and the
  style of one before it, in the selection or the whole document; the first one stays.
- **Reverse Paragraph Order** puts the paragraphs and headings of the selection, or of the
  whole document, the other way round: the last one first.
- **Convert Soft Line Breaks to Paragraph Breaks** makes every line break inside the
  paragraphs the selection touches (all of them, with no selection) a paragraph break, so
  that each line is a paragraph of its own: how text pasted with a line break at the end of
  every line becomes paragraphs. In a quote the new paragraphs stay in the quote, and in a
  list item they stay in the item. The line breaks inside code and headings stay as they
  are.
- **Sort > Sort Paragraphs in Ascending Order** and **Sort Paragraphs in Descending Order**
  put the paragraphs and headings of the selection, or of the whole document, in the order
  of their text, as the language of Windows orders words: punctuation and symbols first,
  then digits, then letters, a hyphen or an apostrophe counting ("co-op" before "coop").
- **Add Prefix...** and **Add Suffix...** ask for a text and put it at the start, or at the
  end, of each paragraph of the selection, or of the caret's paragraph: after a list item's
  marker or a heading's hashes, so that an item stays an item. What you give is Markdown, as
  what you type is. **Remove Prefix...** and **Remove Suffix...** take it from the paragraphs
  that start, or end, with it. Each offers the text it was given last.
- **EOL Conversion** makes every line ending of the document one kind: **Windows (CRLF)**,
  **Unix (LF)** or **Macintosh (CR)**, a mix of them too. The kind the document has is
  checked, and the status bar says it.

Each is one step of the history. The commands that take out paragraphs, or change their
order, move each one with its own Markdown (its list marker, its hashes) and leave what is
between them where it is: blank lines, code, rules, tables and empty paragraphs. A numbered
item that moves takes the number of the place it moves to. Where a paragraph would become
part of the one before it (put right after a list item, say), a blank line goes between them,
so that each stays what it was.

## Finding and replacing

- **Search > Find...** (Ctrl+F) shows the find bar under the toolbar. What you type is
  found as you type: every match is marked, and the first one after the caret selected.
  **Enter** and **F3** go to the next match, **Shift+Enter** and **Shift+F3** to the one
  before. **Match case** (**Aa**) and **Whole word** (**|ab|**) narrow it, and are remembered.
  Opened over a selection inside a paragraph, the bar looks for the selected text; opened
  over a selection of several paragraphs, it looks only in them while **Selection only** (the
  sign of lines in a box) is down. **Replace** (the sign of an arrow going down and over) shows
  the row to replace in, under the row to find in.
- **Regular expression** (the `.*` beside Whole word; MarkPad Pro) looks for what you type
  as a .NET regular expression: `\d+` finds numbers, `colou?r` both spellings, `^#` a `#` at
  the start of a paragraph. The replacement can name its groups: with `(\w+)@(\w+)` found,
  `$2: $1` turns `jane@example` into `example: jane` (`$&` is the whole match, `$$` a dollar
  sign). A match is within one paragraph. What is not a regular expression is said in the
  find bar, and one that takes too long stops, and says so; so does a rare one that .NET
  itself fails on ("the expression could not be searched for").
- **Search > Replace...** (Ctrl+H) shows the find bar with a replacement: replace the
  selected match and go to the next (Enter in the replacement does it), or replace every
  match at once, which is one step of the history.
- **Escape** takes the find bar down.
- **Search > Find in Files...** (Ctrl+Shift+F; MarkPad Pro) looks for a term in many
  documents at once: the documents open in tabs (as they are now, unsaved changes and all),
  an open book's chapters, or the Markdown files of a folder (the kinds of files are a list,
  `*.md;*.txt`, and its subfolders can be searched too). Match case, Whole word and Regular
  expression work as in the find bar. The matches are listed in the **Find Results** pane,
  which the search shows (View > Find Results shows and hides it): each document with how
  many matches it has, and under it each line with a match, the match in bold. A click on a
  match opens its document, or brings its tab to the front, with the match selected. While a
  search goes on, the pane's square button stops it. The bin clears the results, and the X
  closes the pane; View > Find Results brings it back, the results with it. Files are
  searched as Markdown, line by line, as the raw view shows them. The dialog can be made
  wider, for a long term or folder, and opens as wide as you last left it.

In the formatted view, finding looks at the text as it is shown: the Markdown marks are left
out, so `DOM is` is found in `**DOM** is`. In the raw Markdown view it looks at the Markdown.

### Regular expressions

Regular expressions are MarkPad Pro's. With **Regular expression** on (the `.*` in the find
bar, or the box in Find in Files), what you type is a pattern, a .NET regular expression,
instead of the words themselves. **Match case** and **Whole word** still apply (a whole word
has no letter, digit or `_` right before or after it). A match never runs past the end of a
paragraph, or of a line in the raw view. A pattern that is not one is said in the find bar,
and one that takes more than a second over a paragraph stops, and says so.

What a pattern is made of:

| Write | To find |
|---|---|
| `.` | any one character |
| `\d`, `\w`, `\s` | a digit; a letter, digit or `_`; a space or a tab |
| `\D`, `\W`, `\S` | any character but those |
| `[aeiou]`, `[0-9A-F]` | one of the characters listed, or one in the range |
| `[^0-9]` | one character that is not listed |
| `*`, `+`, `?` | what comes before it any number of times, at least once, at most once |
| `{3}`, `{2,4}` | what comes before it 3 times, 2 to 4 times |
| `*?`, `+?` | as few times as will do, rather than as many |
| `^`, `$` | the start and the end of the paragraph |
| `\b` | the edge of a word |
| `cat`\|`dog` | either one: a vertical bar between two patterns |
| `(` and `)` | a group: the replacement can name what it found |
| `\.`, `\(`, `\$`, `\\` | the character itself: a `\` before a character that means something |

In the replacement, `$1`, `$2` and so on are what the groups found, counted by their opening
parentheses; `${name}` is what a group written `(?<name>...)` found; `$&` is the whole
match, and `$$` a dollar sign. Everything else is put in as it is.

Examples:

| Find | Replace with | What it does |
|---|---|---|
| `\b(\w+) \1\b` | `$1` | a word typed twice, "the the", once |
| `(\d{1,2})/(\d{1,2})/(\d{4})` | `$3-$1-$2` | 10/7/2026 becomes 2026-10-7 |
| ` {2,}` | one space | two spaces or more become one |
| `\s+$` | nothing | the spaces at the end of a paragraph go |
| `"([^"]*)"` | `“$1”` | straight quotation marks become curly ones |
| `colou?r` | | finds both *color* and *colour* |
| `\b[A-Z]{2,}\b` | | finds words in capitals (with Match case on) |
| `(?<user>\w+)@(?<host>[\w.]+)` | `${host}: ${user}` | jane@example.com becomes example.com: jane |

In the formatted view the Markdown syntax is out of sight, so it is not searched: there, `^#`
finds a `#` you typed at the start of a paragraph, not a heading's. To work on the syntax
itself, such as making every second-level heading a third-level one (`^## ` replaced with
`### `), use the raw view (View > Raw Markdown View, Ctrl+Shift+R), where every character
of the file is searched.

## WYSIWYG and raw Markdown

**View > Raw Markdown Toggle** (Ctrl+Shift+E or F12, or the **MD** button) switches between
the formatted view and the Markdown itself. **Ctrl+Shift+W** goes to the formatted view,
**Ctrl+Shift+R** to the raw one. They are two views of one document, with one undo history:
what you change in one is in the other. The caret, and what is selected, stay where they were
in the text as you switch.

The raw view shows the Markdown as text, with its marks colored, in the stylesheet's RAW font.
The line the caret is on is marked by a band of very light yellow, whose color is the
stylesheet's too (**Styles > Document Styles...**, the **RAW** tab, **Document**, **Line the
caret is on**; a transparent one, `#00FFFFFF`, marks none). The formatting commands, the
paragraph type box and the Table menu are off there: the text is the Markdown, and you change
it as text. A Line Separator character (U+2028) in the file, which Markdown does not take for
the end of a line, shows there as a box, and stays what it is when you edit the text.

## Comparing with the saved version

**Compare > Compare with Saved Version** (F7) shows what you have changed since the document
was last saved, in the text itself, as a web page shows the changes to a file:

- A paragraph you **added** stands on light green.
- A paragraph you **changed** stands on light green too, with the words that are new on a
  stronger green. Above it, on light red, is the paragraph as the file has it, with the words
  that are gone on a stronger red.
- A paragraph you **removed** is shown on light red where it was.

Choose it again, or press F7 again, to turn it off. The status bar says what the document is
compared with and how much differs: "Compared with the saved version: 2 changed, 1 added".

The comparison is a view of its own, apart from the formatted and the raw one: turn it on in
either, and it stays on as you switch. In the formatted view the paragraphs are compared, by
the Markdown they are written as, so that text made bold counts as changed; a row of a table
is compared as one. In the raw view the lines are.

You go on writing while it is on. What you type is marked as you type it, and what is on red
is the file's, not the document's: the caret does not go into it, and nothing changes it. It
is not printed or saved. When you save, the file is the document, and nothing is marked until
you change something again. A file with other line endings than the document's is the same
text: the status bar then says "the same but for line endings or blank lines".

**Compare > Next Difference** (Alt+Down) takes the caret to the next place that differs, and
**Previous Difference** (Alt+Up) to the one before; after the last comes the first again.

A document that has no file yet has no saved version, and the command is off for it. Each
tab has its own comparison.

The colors are the stylesheet's: **Styles > Document Styles...**, **Differences**, in the
**WYSIWYG** tab for the formatted view and in the **RAW** tab for the raw one (`diff` in the
file; see [Stylesheets](#stylesheets)). There you can also have the removed text in a color
of its own, or struck through.

### Comparing with another file

**Compare > Compare with File...** asks for another Markdown file and shows how the document
differs from it, in the same way: what the document has and the file has not is on green, and
what the file has and the document has not is on red, where it would be. The file is not
opened, and no tab is made for it. The status bar names it: "Compared with older.md: 1
changed, 1 removed". If the file is written while you compare, the marks follow it when you
come back to MarkPad; if it is deleted, the status bar says that it cannot be read.

A document is compared with one thing at a time: the file takes the place of the saved
version, and the other way round. Choose **Compare with File...** again to turn it off.

### Comparing two open documents

**Compare > Compare with Open Document** lists the other documents open in the window.
Choose one, and the two are compared with each other, each in its own tab: this document
shows how it differs from that one, and that one, in its tab, how it differs from this. What
a document has and the other has not is on green; what the other has and it has not is on
red, where it would be.

Both follow as either is edited: change one, and the marks in both tabs are as the two
documents are now. Neither document is changed by the other. Choose the checked document
again to turn the comparison off, in both tabs; closing one of the two ends it too.

To see the two side by side, drag one of the tabs out of the window (MarkPad Pro): it gets a
window of its own. Then choose **Compare with File...** in each window and pick the other
document's file, since a comparison between tabs is within one window.

### Turning a comparison off

**Compare > Turn Comparison Off** turns off whichever comparison the document shows: with
the saved version, with a file, or with another open document, in that one's tab too. The
document stays as it is. While nothing is compared, the item is off.

## Marks, numbers and types

The **View** menu, and the **¶**, **#** and `<p>` buttons, show what is otherwise out of
sight:

- **Paragraph markers** (F8): the ends of paragraphs (¶), line breaks (↵), where a line
  wraps (↴), tabs (→) and spaces (·). Which of them are shown is a setting (**Tools >
  Options > View**; MarkPad Pro: MarkPad Free shows them all).
- **Paragraph numbers** (MarkPad Pro): each paragraph's number, beside it.
- **Paragraph types** (MarkPad Pro): what each paragraph is (`para`, `h1` to `h6`, `bullet`,
  `num`, `quote`, `code`, `table`, `image`, `hr-line`...), beside it. In the raw Markdown
  view it is what Markdown makes of each line, named as **Document Styles** names the kinds
  (Paragraph, Heading 1, Bullet List Item, Code Fences, Table, Horizontal Rule...), and it
  follows what you type.

None of it is in the Markdown: it is only shown.

The numbers, the types and the outline marks are in the margin beside the text, which a thin
gray line separates from the text. **Tools > Options > View**, **A line between the gutters and
the text**, turns the line off; its color and thickness are the stylesheet's (**Styles >
Document Styles...**, **Gutter Border**, under Gutters).

## The outline

MarkPad has two outlines.

**Outline marks** (View > Outline Marks, on by default): a small triangle in the margin beside
each heading that has something under it. A click folds away everything under the heading, down
to the next heading of its level or higher, and a click shows it again. The triangle points
down while the heading is folded and to the right while its part shows (**Tools > Options >
View** can turn it the other way round, and set its size: **Outline marks' size**, in percent
of the heading's small letters, 80 at first). **View > Collapse All** folds every heading, so that
only the headings are seen; **Expand All** shows everything again (the toolbar has both too).
They are off while the outline marks are not shown, and turning the marks off shows every
part folded away. Folding changes nothing in the document. The triangles are in the paragraph
numbers' color unless **Styles > Document Styles...**, **Outline Marks** (under Gutters),
gives them their own.

**Panes beside the text** (MarkPad Pro). The outline, the book, the links, images and
bookmarks lists, and the find results are panes beside the text, in four panels: two at the
left, one over the other, and two at the right. At first the outline is at the left top,
with the book's pane beside it as a tab while a book is open, and the links, the images, the
bookmarks and the find results are at the left bottom, as tabs; a click on a tab brings its
pane to the front. Drag a pane by its caption, or by its tab, to another panel, to the top
or the bottom of a side, to the other side of the window, or among the tabs of a panel.
While you drag, the places where a closed panel would open are marked faintly, and where the
pane will go is marked more strongly, with what it will do ("Move to the Right Top panel");
**Esc** while you drag leaves it where it was. The small arrow at the right of a pane's
caption opens its menu: **Move To** another panel (Left Top, Left Bottom, Right Top or Right
Bottom), and **Hide**. The X just before it hides the pane too (the Book pane's closes the
book, and the pane with it; the find results have an X of their own). The line between two
panels, or between a side and the text, is dragged to share the room between them, and snaps
to a half, a third and the like; double-click it to put it at the nearest of those. The View
menu shows and hides the panes, and **View > Reset Layout** puts them all back as they were
at first. Where they are, in what order, and which are shown, is remembered. MarkPad Free
shows none of them.

**The outline panel** (View > Outline, F9): the document's headings as a tree beside the
text, each under the heading above it of a higher level. A click on a heading goes to it,
opening the headings it is folded in; the keyboard stays in the outline, where the arrow
keys go from heading to heading, the text with them, and Enter takes you to the text.
Ctrl+click selects several headings, and Shift+click or Shift+Up and Down a run of them;
Promote and Demote then change them all; Copy, Cut and Delete Sections take their sections,
one after another, even when they are apart; Move and Select Sections take them when they
follow one another in the document. A heading too wide for the pane shows its whole text
when you point at it. The outline scrolls sideways only when you scroll it; once you have,
a click on another heading shows it from its left edge again. It is a pane beside the text,
at the left at first. Its caption has
**Expand All** and **Collapse All** for the tree (not the document). Its headings are in the
font of the document's text, at its size and zoom, and follow the document as you write;
**Tools > Options > Outline** can give them a font, a size, bold, a color and room between
two of them (each empty: as it was; MarkPad Pro). Beside a heading is how many headings are
right under it, in parentheses and smaller than the heading; Options > Outline sets that
number's font, bold, italic and color. Between the heading and that number is the number of
the heading's paragraph, as the paragraph numbers beside the text count it and in their
color, and only while they are shown beside the text; **Paragraph numbers after the
headings** in Options > Outline turns it off. A font there is chosen from the computer's
fonts, or typed, or chosen in the Font dialog (see Choosing a Font). The heading the caret
is under is highlighted in it, a moment after the caret moves (or, when that heading is
inside one closed in the panel, the closed one). Whether it is shown, and where, is
remembered. In the raw Markdown view it lists the heading lines, without their `#` marks or
their underline, and a click goes to the line.

A heading can be edited in the panel: **Edit Headline** on its right-click menu, **F2**, or
a second click on a heading you have selected (not a double click). Its text is in a box:
**Enter**, or clicking elsewhere, puts the change in the document, as if you had typed it
there, and **Escape** leaves it as it was. Only what you changed is replaced, so the rest of
the heading keeps its formatting, and **Undo** takes the change back.

The right-click menu works on the heading you right-click and its **section**: the heading
and everything under it, down to the next heading of its level or higher.

- **Go to Heading** (Enter) goes to it, as a click does.
- **Edit Headline** (F2) edits it, as above; **Generate Internal Link** copies a link to it.
- **Promote** (Alt+Shift+Left) and **Demote** (Alt+Shift+Right) make it a heading one level
  up or down, and every heading of its section with it. A top-level heading is not
  promoted, and a section with a Heading 6 in it is not demoted.
- **Move Up** (Alt+Shift+Up) and **Move Down** (Alt+Shift+Down) move the whole section
  before the section of the same level above it, or after the one below it, under the same
  heading. A heading inside a quote or a list is not moved.
- **Drag a heading** in the panel to move its whole section anywhere else: a line between
  the headings shows where it will go (before the heading below the line, or at the end of
  the document), and letting go puts it there. Its headings keep their levels. **Escape**
  while dragging leaves it where it was.
- **Select Section** selects it in the text; **Copy Section** and **Cut Section** copy or
  cut it, as a copy or a cut of it selected would (your selection is left as it was after a
  copy); **Delete Section** deletes it.
- **Copy Heading Text** copies the heading's text (it has no key: Ctrl+C is Copy's).
- **Expand All** and **Collapse All** open and close the whole tree; **Fold Current Level**
  and **Unfold Current Level** close and open the headings of that heading's level and the
  deeper ones, in the tree (the document is left as it is).

Each change is one step that **Undo** takes back. The keys work in the panel, on the
heading selected there.

**The links panel** (View > Links): every link of the document in a list beside the text,
each with its text as it reads and the address it leads to under it. Links written inline,
by reference, or as an address on its own are all listed; pictures are not. Its caption says
how many there are. A click on a link, or **Enter**, goes to it and selects its text. The
list follows the document as you write, and is empty in the raw Markdown view. It is a pane
beside the text, as the outline is, at the left bottom at first.

**The images panel** (View > Images) lists every picture of the document the same way, each
by its text, or by its address if it has no text. A click on one, or **Enter**, goes to it
and selects it.

**The bookmarks panel** (View > Bookmarks) lists the bookmarks you have made in the document,
each by its name, with the start of the text it is at. A click on one goes to it. The + on its
caption makes one at the caret (so does **Insert > Bookmark...**, **Ctrl+Shift+F5**), by the
name you give it: one word that no other bookmark has, and one made from the text there is
offered. Give it the name of one there is already, and MarkPad offers to move that one to
the caret instead. The - deletes the one chosen in the list, and the last button clears them
all, after asking. A right click on one renames or deletes it. A paragraph with a bookmark has
a small blue ribbon at the left of its first line; point at it to see the bookmark's name. A
bookmark moves with the text as you write,
but Markdown has no bookmarks, so they are not saved: they last while the document is open, and
reading the file again (or opening another) starts with none. The raw Markdown view lists none,
and keeps them where they were.

## Front matter

Front matter is YAML at the very top of a file, between two `---` lines, that says what the
document is: its title, its author, its date and so on. MarkPad keeps it and does not show
it:

- **View > YAML Front Matter** shows it at the top of the document, to edit as text.
- **File > Properties...** shows it in a box of its own; what you leave there is the
  document's front matter (emptied, the document has none). Changing it there is MarkPad
  Pro's: MarkPad Free shows it, to read.
- **Paragraph > Front Matter** adds front matter to a document that has none, and goes to it.

## Zoom, width and the window

- **Ctrl** with the mouse wheel zooms, by 2% a notch; the toolbar's buttons and **View >
  Zoom in** and **Zoom out** by 10%. **View > Actual size**, or the toolbar's **100%**, goes
  back to 100%. Each of the two steps is a setting of its own (**Tools > Options**, View).
  The text and the room around it grow and shrink together. The zoom is remembered.
- **View > Document Width** holds the text to a width (600, 800, 1000 or 1200 pixels; 800
  to begin with), or lets it fill the window (**Fit to Window**), which is remembered too.
  **View > Center Document** puts text narrower than the window in its middle, and off, on
  its left; **Tools > Options**, Document, can also put it on the right. The scroll bar stays
  at the window's edge.
- **View > Full screen** (F11) fills the screen with the document; F11 again comes back.
  While it is on, the toolbar says so at its right, and how to leave.
- **View > Always on top** keeps the window in front of other programs' windows.
- **View > Focus Mode** (Ctrl+Shift+D; MarkPad Pro) makes the paragraph you are writing
  stand out and fades the rest of the document. With text selected, the paragraphs it
  touches stand out. It works in both views, and is remembered.
- **View > Theme** chooses how MarkPad looks, as the other Optimax programs do: **Light**
  and **Dark** in the look of Windows 11, **System** whichever of the two Windows is set to use
  for programs (changing when Windows does), and **Classic**, Windows' classic controls,
  light only. It colors the window, its menus, toolbar, tabs, panes, status bar and dialogs;
  a document's own colors are its stylesheet's, so its page stays white unless the
  stylesheet says otherwise. The theme is remembered, and Tools > Options > View has it too.
- **View > Toolbar** and **Status bar** show or hide them.

The window's place and size, and whether it is maximized, are remembered.

## Recovering unsaved changes

Every two minutes MarkPad keeps a copy of the changes you have not saved, in a folder of its
own (`%LOCALAPPDATA%\Optimax\MarkPad\Recovery`), never in your files; what you typed in the
raw Markdown view is kept too, even before you leave the view. If MarkPad stops
without closing properly (a crash, a power failure, the program ended from Task Manager),
the next MarkPad to start lists what it kept and asks whether to recover it:

- **Yes** opens each document in a tab, with your changes, not yet saved. One that had a
  file still has it: **Save** writes the changes there (and asks first if another program
  has changed the file since). One never saved asks where, as Save does for a new document.
  A chapter of a book comes back as a document of its own: save it into the book yourself.
- **No** lets those changes go.

Saving a document, or closing it without saving, removes its copy; closing MarkPad properly
removes them all. **Tools > Options**, Files, turns this off, or keeps the copy more or less
often (from every minute to every hour).

If MarkPad runs into an error it did not expect, it does not simply vanish. It keeps a copy
of every document with unsaved changes there and then (even with the copies every few
minutes turned off, and what you typed in the raw Markdown view too), writes what happened
to `errors.log` in `%LOCALAPPDATA%\Optimax\MarkPad`, says so, and closes, without asking
about your unsaved changes. The next MarkPad to start offers the copies, as above. If a copy
could not be kept, the message names its document. The log keeps the time, MarkPad's
version and Windows', and the error as the program knows it, never anything of your
documents.

## AutoSave

**File > AutoSave** (MarkPad Pro; off to begin with) saves a document that has a file by
itself: ten seconds after you stop typing, when you turn to another tab or another program,
and when you close it, instead of asking. It does not save a document that has no file yet
(the copy kept for recovery protects that one), a read-only document, one in the raw
Markdown view, one whose file another program has changed since (Save asks about that), or
one just made from another kind of file, an e-book, a STEAM or a text file, until you have
saved it yourself once. If saving fails, MarkPad says so once and leaves the document until
you save it yourself; while it says so, nothing saves that document by itself. With AutoSave on, there are no earlier versions to go back to: what
you type is what the file holds. **Tools > Options**, Files, sets how long after typing it
saves (from 1 second to 10 minutes).

## Read-only documents

A document is read-only when its file is read-only, when MarkPad was started with
`--read-only`, or when you make it so with **File > Read-Only**. The title says
`[Read-Only]`. A read-only document is for reading:

- Nothing changes it: typing, pasting and the commands that change a document do nothing.
- Markdown marks stay out of sight wherever the caret is, and no caret blinks unless you are
  selecting text. Selecting and copying work as ever.
- A **plain click follows a link**, as in a web browser, and the pointer is a hand over one.

**File > Read-Only** again makes the document one that can be changed. If its file is
read-only, MarkPad makes the file writable when you save. **Save As** makes a copy that can
be changed.

## Exporting as a web page, RTF or Word

**File > Export As...** writes a copy of the document as one of these:

- **Markdown** (`.md`): the document as it is now, unsaved changes and all, in a file of its
  own.
- **STEAM** (`.steam`), MaxWrite's documents: Export As asks first whether to lose what
  STEAM cannot keep.
- **A web page** (`.html`): one file, its look in it, its links and pictures made relative
  to where it is saved.
- **Rich Text Format** (`.rtf`), which word processors open, with its pictures in it.
- **A Word document** (`.docx`), with its pictures in it.
- **An e-book** (`.epub`), which e-book readers open, with its pictures in it and a table of
  contents made from its headings. Its title and language are the front matter's `title:` and
  `language:`, when it has them.

Each is what the document looks like: its headings, lists, tables, pictures, links and
formatting, in the stylesheet's fonts and colors. It is a copy: the document stays on its
own Markdown file, as changed as it was. All but Markdown are MarkPad Pro's. In RTF, Word
and an e-book an SVG picture is a PNG of it, drawn twice its size so that it stays sharp
shown larger, and shown at its own; a web page points at the SVG itself.

## Stylesheets

How the document looks, its fonts, sizes, colors and spacing, is a stylesheet's. MarkPad has
a built-in look, and a **default stylesheet** laid over it, `document-style.json` in the
settings folder (`%LOCALAPPDATA%\Optimax\MarkPad`). Stylesheets are MarkPad Pro's: MarkPad
Free draws every document in the built-in look, and leaves the file as it is, for Pro.

The file begins by saying what it is: a stylesheet, of the present version, 2. Then it has a
section for each view, the formatted one (`WYSIWYG`) and the raw Markdown one (`RAW`), as it
is shown (`VIEW`) and as it is printed (`PRINT`, laid over the one it is shown with):

```json
{
  "disposition": "stylesheet", "application": "MarkPad", "version": 2,
  "sections": [
    { "target": "WYSIWYG", "intent": "VIEW",
      "document": { "fontSize": 18 } },
    { "target": "WYSIWYG", "intent": "PRINT",
      "document": { "textColor": "#000000" } },
    { "target": "RAW", "intent": "VIEW",
      "document": { "currentLineColor": "#21201B" } },
    { "target": "RAW", "intent": "PRINT" }
  ]
}
```

A stylesheet says only what it changes: everything it leaves out is the built-in look's, and
a section it leaves out says nothing. MarkPad writes all four sections, one with nothing to
say as its target and intent alone, ready to be filled in. Markdown carries no styles of its
own, so the look is MarkPad's, not the file's. A stylesheet of an older form (version 1, one
view's alone) is not read: the built-in look is in effect, and MarkPad says so, and what the
file must begin with. The program a stylesheet names in `"application"` does not matter when
it is read: a stylesheet of MaxMark's works in MarkPad as it is, and one of MarkPad's in
MaxMark. MarkPad writes its own name there.

### Document Styles

**Styles > Document Styles...** (MarkPad Pro) edits the stylesheet in a dialog, every
section of it. The tabs at the top choose the view, **WYSIWYG** (the formatted one) or
**RAW**; those at the bottom choose **VIEW** (as it is shown) or **PRINT** (as it is
printed, laid over what is shown). The dialog opens on the view in front. A section the file
has of another target or intent has tabs of its own. Every part of a section is listed on
the left: the document, each kind of paragraph (paragraphs, headings, quotes, list items,
code, tables, rules...), inline code, links and the Markdown marks, pictures and lists, the
gutters, and the formatting marks. The RAW pages list only what the raw view draws: the
document's font and colors (and the band behind the caret's line); the text of each kind of
line (a Heading 1 line, a Bullet List Item line, a Code Fences line...: its font, size,
weight, style and colors), which the raw view shows each line in, as the Paragraph Types
gutter names it; the gutters; and the paragraph, tab and line feed marks. A gutter or a mark
they say nothing of looks as the WYSIWYG page has it. The part you choose is a form on the
right: its font (chosen from the computer's fonts, typed, or chosen in the Font dialog
with the **…** beside it), size, weight and style, its colors (typed, or chosen
in the color dialog, which **...** and a click on the color's swatch open), the room around
and inside it, its border, and how it is laid out. The Font dialog opens on the font the
part is drawn in, what it inherits too, and changes only what you change in it: a size or a
weight the part inherits stays inherited unless you change it.

- An empty field says nothing, and the built-in look is drawn; its value is shown beside the
  field.
- **The kinds of paragraph inherit.** Every kind takes from **Paragraph** what it does not
  say itself, and each heading level from **Heading**, which is what all six share (no
  paragraph is a Heading itself). So a font given to Paragraph reaches the headings and the
  list items, and a color given to Heading reaches every heading. What a kind's own look has,
  it keeps: a heading's size, code's font. Beside a field, "From Heading:" or "From
  Paragraph:" says that the value comes from what you gave that kind.
- **Document** is under them all. Besides the font and colors every paragraph starts from,
  it has a paragraph's room, border and layout (margin, padding, first line indent, room
  between lines, border, alignment, keeping with the next): every kind takes them where
  neither it nor Paragraph (or Heading) says its own, nor has one of its own built in.
- A field that cannot be used (a size of "huge", three sides of a margin) is marked in red
  and changes nothing, and **OK** waits until it is put right.
- **The color dialog** has the square of shades in its hue ring at the left, and the HSV, HSL
  and RGB sliders with the opacity (A) at the right, each with its number in a box beside it.
  Under them are **Opacity %** and **Web color** (`#AARRGGBB`, or `#RRGGBB` for an opaque
  color); what you type in either changes the color. Under the square are swatches: under
  **Standard**, black, white, light gray and gray; under **Recent**, the last twelve colors you
  chose with **OK**, the latest first. A click on a swatch makes its color the dialog's. The
  recent colors are kept with your settings.
- Every change shows in the document at once. **OK** keeps the stylesheet in its file,
  **Cancel** puts back the one there was, and **Reset This Part** takes out everything the
  stylesheet says of the part shown. **Reset to Built-In** takes everything out of it, so
  that every part is drawn in the built-in look, and **Reset to Default** puts back the
  default stylesheet as it was when the dialog opened, undoing every change made in it.
- **Load...** fills the form from a stylesheet file you choose; **OK** then makes it the
  default stylesheet. **Save As...** saves the stylesheet as the form has it to a file you
  name, and the default stays as it is, unless the file you choose is the default
  stylesheet's own: then it is the default at once, even if you then Cancel.

### Choosing a Font

The **…** beside a font's box, wherever a font is chosen (Document Styles, and
Tools > Options > Outline), opens the Font dialog on the font the box has. It lists the fonts
of the computer, named in Segoe UI so that every name can be read. Type a name in the box
above the list to go to the first font it begins, or choose one in the list; a name no font
has is kept as you typed it (a font of another computer's). Beside the list are the styles
(Regular, Italic, Bold, Bold Italic) and the sizes (in pixels, 96 an inch), where the box it
was opened from has them, and under them a sample of the font, on what the box above it
says: some letters and digits, a sentence that has every letter, or words you type, wrapped
when they are long. **OK** puts the font in the box, with its style and size where the place
has them; an empty size is the place's own (the text's, for the outline's headings).

### Stylesheet commands

The **Styles > Stylesheets** menu (MarkPad Pro):

- **Edit Document Stylesheet** opens the default stylesheet in the program Windows has for
  `.json` files (writing the built-in look there first, if there is none yet). What you save
  there is taken up when you come back to MarkPad.
- **Load Document Stylesheet...** makes a stylesheet file of yours the default, in effect at
  once.
- **Save Document Stylesheet As...** saves the default stylesheet as it stands, as a file you
  name.
- **Save Built-In Stylesheet...** saves the built-in look as a stylesheet: every setting it
  can have, a good place to start one of your own.

A stylesheet that cannot be read is said so, with what is wrong with it, and the look stays
as it was.

### File format and inheritance

A stylesheet is a JSON file. Comments (`//` and `/* */`) and trailing commas are allowed.
Property names are camelCase, colors are `#RRGGBB`, `#AARRGGBB` or a name (`SteelBlue`),
and lengths are pixels (96 an inch). An edge (a margin, a padding, a border) is one number
for all four sides, or a string of one to four numbers in CSS order (`"8 16"` is 8 above and
below, 16 left and right), or an array of four numbers, left, top, right, bottom.

A section of the formatted view, as it is shown, might say:

```json
{
  "target": "WYSIWYG", "intent": "VIEW",
  "document": { "fontFamily": "Georgia", "fontSize": 17, "textColor": "#222222",
                "backgroundColor": "#FFFDF7", "maxWidth": 760 },
  "paragraphs": {
    "paragraph": { "margin": "0 0 10 0", "lineSpacing": 2 },
    "h1": { "text": { "fontSize": 30, "fontWeight": "Bold", "textColor": "#1F3A5F" },
            "margin": "18 0 8 0" },
    "quote": { "padding": "4 12", "borderThickness": [3, 0, 0, 0],
               "borderColor": "#C9D3DF", "text": { "fontStyle": "Italic" } },
    "horizontalRule": { "rule": { "thickness": 2, "color": "#BBBBBB" } }
  },
  "inlineCode": { "fontFamily": "Consolas", "backgroundColor": "#F2F2F2" },
  "links": { "textColor": "#0B63C4" },
  "bullets": [ "•", "◦", "▪" ],
  "listIndent": 24,
  "images": { "alignment": "Center", "margin": "6 0" }
}
```

Every paragraph starts from `document`, and a paragraph type's rule is laid over it: what a
rule leaves out, the paragraph has from `document` and the built-in look.

### What a stylesheet can say

In a section:

| Property | What it is |
| -- | ---- |
| `target`, `intent` | Which view the section is of, `WYSIWYG` or `RAW`, and whether as it is shown, `VIEW`, or as it is printed, `PRINT`. |
| `document` | The text every paragraph starts from (see *Text*); `maxWidth`, the widest the text is, in pixels, when View > Document Width does not say one; and `currentLineColor`, the band behind the caret's line in the raw view. |
| `paragraphs` | A rule for each kind of paragraph (below), by its name. |
| `inlineCode` | The look of inline code (*Text*). |
| `links` | The look of links (*Text*). |
| `syntax` | The look of Markdown marks when they show (*Text*). |
| `codeTokens` | The look of each kind of token in highlighted code (*Text*), by its name: `keyword`, `type`, `string`, `comment`, `number`, `function`, `constant`, `preprocessor`, `attribute`, `tag`, `property`, `variable`, `operator`, or one your own languages use. See [Highlighted code](#highlighted-code). |
| `images` | Pictures: `alignment` (Left, Center, Right) and `margin` of a paragraph of one picture; `inlineMargin`, the room around a picture in a line of text; `maxWidth` and `maxHeight`, the largest a picture is drawn (one larger than either is drawn smaller, its proportions kept, until it fits both). |
| `bullets` | A list's bullets, one for each depth from the top, over again below the last: one to nine, each one to four characters. |
| `listIndent` | How far each level of a list is indented, in pixels: the left of the list's padding, where its items' markers go, when the list's own rule says none. |
| `listMargin` | The room around a list whose own rule says no margin (an edge). |
| `paragraphNumbers`, `paragraphTypes` | The look of the numbers and types shown beside the paragraphs (*Text*). |
| `paragraphMarkers`, `tabMarkers` | The look of the formatting mark at the end of a paragraph (¶) and of a tab (→), in both views (*Marks*). |
| `softLineBreakMarkers` | The look of the mark of a line break inside a paragraph (↵), in the formatted view (*Marks*). |
| `rawLineFeedMarkers` | The look of the mark of a line's end inside a block (↵), in the raw view (*Marks*). |
| `pagePadding` | The room around the document inside the window (an edge). |
| `diff` | How a comparison looks (Compare > Compare with Saved Version): `addedParagraphColor` and `addedWordsColor`, behind a paragraph that was added or changed and behind the words that are new in it; `removedParagraphColor` and `removedWordsColor`, behind what was removed; `removedTextColor`, the color of the removed text (left out, the colors it had); `removedStrikethrough` (`true` or `false`). The `RAW` section's are laid over the document's. |
| `pageHeader`, `pageFooter` | In a `PRINT` section: the line printed above, and below, the text of each page (its words are Tools > Options > Printing's). *Text* without `backgroundColor`, and `alignment`: where a line of one part goes, `Left`, `Center` or `Right` (one split with `|` puts its parts where they say). Left out: Segoe UI at 12 pixels, `#555555`, `Center`. |

**Text** is `fontFamily`, `fontSize`, `textColor`, `backgroundColor`, `fontWeight` (`Normal`,
`SemiBold`, `Bold`...; SemiBold or heavier is bold) and `fontStyle` (`Normal`, `Italic` or
`Oblique`).

**Marks** are *Text* and `character`: what is drawn for the mark, one to 16 characters. What
they leave out is MarkPad's own mark, in the paragraph's font at about its size, in blue; a
`fontSize` is the mark's own size, whatever the paragraph's.

The kinds of paragraph: `paragraph`, `h1` to `h6`, `codeBlock`, `codeFence` and
`codeBlockFrame`, `quote`, `bulletItem`, `numberedItem` and `taskItem`, `bulletList` and
`numberedList`, `table`, `tableCell` and `tableHeaderCell`, `horizontalRule`,
`tableOfContents`, `frontMatter`, `html`, `definition` and `unsupported`.

`bulletList` and `numberedList` are a list as a whole, a box around it: only their
`margin`, `padding`, `borderThickness` and `borderColor` count (a list's text is its
items'). The left of the padding is where the items' markers go; a list whose rule says no
padding is indented by `listIndent`, and one that says no margin has `listMargin`. A list
inside another is inside its box.

`codeBlockFrame` is a frame around a whole fenced block of code: its `margin` is outside the
block, and its `borderThickness` and `borderColor` are a line around it all, from the
opening fence to the closing one. Built in, it is a light gray line of one pixel, and a line
of code (`codeBlock`) has no border of its own. Every line of the block, the fences too, is
as wide as a line of code, so the frame is one box. A block indented instead of fenced has
no frame.

A paragraph's rule:

| Property | What it is |
| --------------- | --------------------------------------------- |
| `text` | Its text (*Text*). |
| `margin`, `padding` | The room outside its border and inside it (edges). |
| `borderThickness`, `borderColor` | Its border (an edge, and a color). |
| `alignment` | Left, Center, Right or Justify. |
| `textIndent` | How far its first line starts to the right of the others; negative hangs it (-500 to 500). |
| `lineSpacing` | Extra room below every line; negative packs the lines closer (-200 to 200). |
| `keepWithNext`, `keepTogether` | Kept with the next paragraph, and not split across pages, when printed and in an RTF or Word copy (the built-in headings have both). |
| `rule` | For `horizontalRule`, its line: `thickness` (0 to 100); `color`; `style`, which is `Solid`, `Dash`, `Dot`, `DashDot` or `Double` (two lines, each as thick as the rule, with as much between them); and `verticalAlignment`, where the line sits in the room the rule's margins give it above and below it together: `Top`, `Center` or `Bottom` (left out, the margins say). |

What older stylesheets said that MarkPad does not have, the look of an empty paragraph
(`emptyParagraph`), the height of every line (`lineHeight`) and the direction of the text
(`direction`), is read and left out: a stylesheet saved again does not have it.

## Highlighted code

In MarkPad Pro, a fenced block of code is shown in the colors of its language: its keywords,
strings, comments, numbers and the like each in a color of their own. The language is the
first word after the opening fence, in any case: ` ```cs `, ` ~~~ python `, ` ```{.json} `.
A block that names no language, or one MarkPad does not know, and a block indented instead
of fenced, stay in one color. Only the view changes: the Markdown is as you wrote it.

MarkPad knows C#, C++ (and C), CSS, Java (and Kotlin), JavaScript, JSON, Markdown, Pascal
(and Delphi), PowerShell, Python, Shell (Bash), SQL, TypeScript, XML (and HTML, XAML) and
YAML, each by its usual names (`cs`, `csharp`, `py`, `js`, `html`, `sh`...).

The colors are the stylesheet's (`codeTokens`, and **Styles > Document Styles...** under
*Highlighted code*); built in, they are those of Visual Studio's light theme, on the light
grey of a block of code.

### Your own languages

A language is a JSON file in the **languages folder**,
`%LOCALAPPDATA%\Optimax\MarkPad\languages`. One of yours with the name of one of
MarkPad's takes its place. The **Styles > Code Languages** menu (MarkPad Pro):

- **Open Languages Folder** opens the folder (making it first, if it is not there).
- **Save Built-In Language** lists MarkPad's own languages: one chosen is saved in the
  folder as MarkPad has it, a good place to start one of your own, and opened in the program
  Windows has for `.json` files. If the folder has a file of that name already, you are
  asked first.

What you save there is taken up when you come back to MarkPad. A file that is not a language
is said so, with what is wrong with it, and left out.

```json
{
  "name": "Toy",
  "aliases": ["toy", "ty"],
  "ignoreCase": false,
  "spans": [
    { "token": "comment", "begin": "/\\*", "end": "\\*/" }
  ],
  "rules": [
    { "token": "comment", "pattern": "//.*" },
    { "token": "string", "pattern": "\"[^\"]*\"" },
    { "token": "keyword", "words": ["if", "else", "return"] },
    { "token": "number", "pattern": "\\b\\d+\\b" }
  ]
}
```

| Property | What it is |
| -- | ---- |
| `name` | The language's name, which a fence may say too (needed). |
| `aliases` | The other names a fence may say for it. |
| `ignoreCase` | Whether its words and patterns match whatever the case of the code (SQL's, Pascal's). |
| `rules` | What a stretch of a line is: a `token`, and a `pattern` (a regular expression, read as the find bar reads one: see [Regular expressions](#regular-expressions)) or `words` (whole words). |
| `spans` | What goes from a `begin` to an `end` (both regular expressions), across lines if it must: a block comment, a string of several lines. Its `token` is all of it. |

At each place in a line, whatever matches first is its token; when several match at the same
place, the one listed first wins, spans before rules. Text that nothing matches is in the
code's own color. A pattern that runs away, trying too many ways to match, is given up from
then on, and the code is shown without it, so that it cannot hang MarkPad.

## Settings

MarkPad remembers its settings in `%LOCALAPPDATA%\Optimax\MarkPad\settings.json`. It writes
them a moment after you change one, and each window writes only what it changed, so that
windows open at the same time keep each other's changes. Among them are the sizes of the
dialogs you can resize (Options, Document Styles, Properties, Keyboard Shortcuts and Help's
list of them, Windows, Find in Files, and the questions such as Rename): each opens at the
size it had when you last closed it. A dialog never gets smaller than it first opens, and
one with nothing to show in more height, such as Find in Files or Rename, only gets wider.

**Tools > Options...** shows the settings you are most likely to change, in groups:

- **Document**: the width the text is held to (empty: the window's; a stylesheet's wins),
  and where narrower text sits: on the left, in the middle or on the right.
- **View**: the theme (as View > Theme), the toolbar, the status bar, a frame around the
  part of the window the keyboard is in, the page or a pane (none at first), and the frame's
  color (empty: the theme's color for what is chosen), the color of the bar under the tab in
  front (empty: the theme's highlight, as every row of tabs marks the tab in front), the
  outline marks (whether a collapsed heading's points down, and their size), a line between the gutters and the text, the paragraph types and numbers
  (MarkPad Pro), the paragraph markers and which of them are shown (which: MarkPad Pro), the
  zoom steps, how long an alert (such as the reloaded notice) takes to fade away, in seconds
  (MarkPad Pro), the caret's thickness and blinking, and the thickness of the line that
  shows where dragged text will go.
- **Outline** (MarkPad Pro): the font, size, boldness and color of the outline's headings,
  the room between two of them, their paragraph numbers, and the font, boldness, italics and
  color of the counts of their subheadings.
- **Editing**: Find's match case, whole word and regular expression (MarkPad Pro), Wrap at
  Column's column, whether typing `@` offers dates and typing `[[` offers documents to link
  to, whether a line of Vim's is a line on the screen (see "Vim keys"), and the formats of
  the dates (MarkPad Pro): Insert > Date and Time's (empty: your language's), and that of a date typed with `@`
  and of its time.
- **Files**: opening files in a new window; whether a file opened from Explorer opens in a
  new window or in a tab of the window already open (a tab, to begin with); reading changed
  files again without asking, reopening the last document, whether closing the last tab
  closes the window (to begin with, a new document takes its place), whether a new tab goes
  right after the one in front (to begin with, at the end), whether Open, Save As and Export
  As start in the folder of the document in front (to begin with, they do), how many recent
  files are kept, keeping unsaved changes to recover them after a crash and how often,
  AutoSave and how long after typing stops it saves, and whether MarkPad looks for a newer
  version of itself when it starts (once a day at most; to begin with, it does, once there
  is a place updates are published).
- **Auto-correct**: whether spelling is checked as you type, the color of the line under a
  word spelled wrong (#RRGGBB or a name such as Blue; the swatch beside it opens the color
  dialog; MarkPad Pro), whether common typing errors are corrected as you type, and the
  corrections (MarkPad Pro: MarkPad Free corrects with the list it comes with), one to a
  line: what is typed by mistake, `->`, and what it becomes (`teh -> the`). Change, add or
  delete lines as you like; a line that is not like that is left out.
- **Printing** (MarkPad Pro): the header and the footer of each page (empty: none), with
  fields between double braces, as the page lists them: `{{Page}}` the page's number,
  `{{Pages}}` how many there are, `{{Date}}` and `{{Time}}` when it is printed,
  `{{FileName}}` and `{{FilePath}}` the file's name and full path, `{{Title}}` the title of
  the front matter (`title:`). An example of each is shown below it; the footer is "Page
  {{Page}} of {{Pages}}" unless you change it. A line splits at `|` into parts:
  `left|right`, or `left|middle|right`. The first page can have a header and footer of its
  own, and so can the even pages (the ones above are then the odd pages'): check the box
  above their pair of boxes. The font, the color and the place of a line of one part are the
  stylesheet's (**Styles > Document Styles...**, `PRINT`, Header and Footer): Segoe UI at 12
  pixels (9 points), dark grey, in the middle, unless it says otherwise.

What is MarkPad Pro's is shown in MarkPad Free under **PRO**, as the settings keep it, and
cannot be changed there. OK puts them on the window at once; Cancel changes nothing. **Edit
Settings File...** in the dialog opens the settings file itself.

**Tools > Settings > Edit Settings...** (MarkPad Pro) opens the settings file in the program
Windows has for it. Every setting is there, with its name as the program has it
(`ShowToolbar`, `ZoomWheelIncrement`, `DocumentWidth`, `KeyBindings`...). What you save
there is taken up when you come back to MarkPad; a file that cannot be read is said so, and
nothing changes.

The same menu saves copies of the settings, in three tiers (MarkPad Pro):

- **Save Built-in Settings As...**: what MarkPad starts with when it has no settings file.
- **Save Default Settings As...**: the settings file as it stands.
- **Save Current Settings As...**: the settings in effect in this window now.

Four of the settings are also items of the Tools menu, checked when on: **Check Spelling as
You Type**, **Reopen last document at startup**, **Open files in a new window** and **Read
changed files again without asking**. So is **Vim Keys** (see "Vim keys").

## Vim keys

**Tools > Vim Keys** gives the keyboard the keys of the Vim editor, in every tab and in both
views; choose it again for the keyboard as it was. The status bar says the mode the keys are
in.

Vim's keys work in modes. In **Normal** mode, where the text starts, the keys are commands:
they move the caret and change the text. A command that asks to type (`i`, `a`, `o`, `c`
and others) goes to **Insert** mode, where the keys type as ever, and **Escape** comes back
to Normal. `v` and `V` start a **Visual** mode, in which the keys that move extend a
selection, for a command to work on. The caret is a block on the character a command would
work on.

Most commands take a count before them (`3w`, `2dd`), and `d`, `c` and `y` take a motion or
a text object after them (`dw`, `c$`, `yap`, `di(`).

| Keys | What they do |
| --- | --- |
| `h` `j` `k` `l`, the arrows | Left, down, up, right. |
| `w` `b` `e` | The next word, the word before, the end of the word. |
| `0` `^` `$` | The start of the line, its first character that is not a space, its end. |
| `gg` `G`, a number and `G` | The first paragraph, the last, the one of that number. |
| `{` `}` | A paragraph back, a paragraph on. |
| `f` `t` `F` `T` and a character, `;` `,` | To that character in the line, or just short of it; again, and the other way. |
| `%` | The bracket that pairs with this one. |
| `H` `M` `L` | The top, the middle and the bottom of what is on the screen. |
| `i` `a` `I` `A` | Type before the caret, after it, at the start of the line, at its end. |
| `o` `O` | Open a line below, or above, and type. |
| `x` `X` `r` `~` | Delete the character, the one before; replace it; change its case. |
| `d` `c` `y` and a motion | Delete, change (delete and type), or yank (copy). |
| `dd` `cc` `yy`, `D` `C` `Y` `s` `S` | The same for the whole line, to the end of the line, or one character. |
| `p` `P` | Paste after the caret, or before it; whole lines, below or above. |
| `J` | Join the next line to this one. |
| `u`, Ctrl+R | Undo, redo (the document's own). |
| `.` | The last change again. |
| `v` `V` | Select characters, or whole lines; then `d`, `c`, `y`, `p`, `J`, or `o` for the other end. |
| Ctrl+V (or Ctrl+Q) | Select a block: the same columns of several lines. Then `d`, `y` or `c`; `I` or `A` to type before it or after it on every line; `r`, `~`, `u`, `U`; `o` and `O` for the other corners; `$` to the lines' ends. |
| `iw` `aw` `ip` `ap`, `i"` `a"`, `i(` `a(` and the like | Text objects: a word, a paragraph, what is in quotes or brackets, without or with them. |
| `/` `?` and a text, `n` `N`, `*` `#` | Find, on or back; again; the word at the caret. |
| `:` and a command | `:w` save, `:q` close the tab, `:wq` or `:x` both, `:wa`, `:qa`, `:e`, `:tabnew`, `:tabn`, `:tabp`, `:noh`, `:help`, and a number, to go to that paragraph. |
| `:s/old/new/`, `:%s/old/new/g` | Replace: in the caret's line, or in every line; `g` for every match in a line, not only the first. Typed in Visual mode, `:` is `:'<,'>`: the lines selected. |
| `ZZ` `ZQ` `gt` `gT` | Save and close, close, the next tab, the tab before. |
| `zz` `zt` `zb` | Scroll the caret's line to the middle, the top, the bottom. |
| `R` | Type over the text. |

What is different from Vim here:

- **A line is a line on the screen.** A long paragraph wrapped into several lines is that
  many lines, as you see them: `0` and `$` go to the ends of the line on the screen, `dd`
  deletes it, `yy`, `cc`, `D`, `I`, `A`, `V`, `f` and `:s` take it, and `j` and `k` move by
  it. Where a line wraps, the space it wraps at is its line break. `o` and `O` open a line
  after or before the paragraph's line (in the raw view, the Markdown's line), and whole
  lines you yank are pasted there too, since a line opened in the middle of a wrapped
  paragraph would split it; `J` joins those lines, and a block (Ctrl+V) takes them too.
  This is **Vim keys: a line is a line on the screen** in **Tools > Options > Editing**,
  checked at first. Unchecked, a paragraph of prose is one line however it wraps (in the
  raw view, each Markdown line is one), and `j` and `k` still move by the lines on the
  screen, as Vim's `gj` and `gk`. Without Vim keys, none of this changes anything.
- **The clipboard is the one register:** what you yank or delete is on the clipboard, and
  `p` pastes what the clipboard has. There are no named registers.
- **A selection is what is shown.** In Visual mode a command works on what is highlighted.
- **`:s` replaces as Replace All does:** in what you see (in the formatted view, the text
  without its Markdown), and as one step that one `u` takes back. Its pattern is Vim's:
  `\(` `\)` group, `\|` is "or", `\+` `\?` `\{2,3}` repeat, `\<` `\>` are a word's edges,
  `^` and `$` a line's, and `\v` makes those work without the backslash. In the
  replacement, `&` is what was found and `\1` a group. The range before `s` can be `%`
  (every line), `'<,'>` (what was selected), `.` (this line), `$` (the last), a paragraph's
  number, or two of those with a comma between; `+2` and `-1` after one count lines from
  it. After the last `/`: `g` (every match), `i` (no matter the case), `n` (only count
  them), `e` (say nothing if there is none). An empty pattern is the last one looked for,
  and `:s` alone does the last replacement again. Regular expressions are MarkPad Pro's: in
  MarkPad Free a pattern of plain text works, and any other offers Pro.
- **A block (Ctrl+V)** is typed into as in Vim: what you type after `I`, `A` or `c` shows in
  the first line, and goes into the others when you press Escape (not if you pressed Enter
  or an arrow while typing). `A` fills out a line too short for the block with spaces; `I`
  leaves it alone. A column is a character's place in its line, a tab counting as one.
  What you yank or delete of a block is pasted as a block. Each change of a block is one
  step for `u`, and the typing in the other lines one more. In Insert mode Ctrl+V pastes,
  as ever.
- **`:q!` asks** about unsaved changes, as closing a tab always does.
- Ctrl+F, Ctrl+B and Ctrl+U are MarkPad's own (Find, Bold and Underline) while those keys are
  theirs; Page Up and Page Down scroll. **Tools > Keyboard Shortcuts...** can free them.

Not there: named registers (`"a`), marks (`m`, `'`), macros (`q`, `@`), `p` and `J` on a
block, indenting (`>`, `<`, `=`), changing case with an operator (`gu`, `gU`, `g~`),
sentences and tags as text objects, the other commands of the `:` line, folding with `z`,
and windows (Ctrl+W). Of `:s`: asking about each replacement (`c`), `\zs` and `\ze`,
looking around (`\@`), matches across lines, line breaks and changes of case in the
replacement. A key that is no command here is named in the status bar, as is what `:s`
cannot do.

## Keyboard shortcuts

**Tools > Keyboard Shortcuts...** (MarkPad Pro) lists every command with its keys. Select
one, press keys in the box (it says which command has them now), and **Assign** them to it,
besides the keys it has: they are taken from the command that had them. **Remove** takes a
command's keys away, **Reset** gives it back its own, and **Reset All to Defaults** gives
every command its own again; each button's tooltip says what it does. **Save As...** saves
every command's keys in a file, and **Load...** takes them from such a file, made on this
computer or another. OK keeps what you changed (the `KeyBindings` setting), and the menus
and tooltips show the keys as they are now. A command whose keys are not its own has them in
bold, with its own beside them under **Default**; check **Changed only** to list just those.
**Help > Keyboard Shortcuts** lists the keys the same way, to read. MarkPad Free has the
keys MarkPad starts with; the ones you gave the commands wait in the settings for Pro.

The keys MarkPad starts with:

| Keys | Command |
| ------------------- | ----------------------------------------- |
| Ctrl+N, Ctrl+O, Ctrl+S | New, Open, Save |
| Ctrl+Shift+N | New Window |
| Ctrl+Shift+S | Save As |
| Ctrl+P, Ctrl+F2 | Print, Print Preview |
| Ctrl+W, Ctrl+F4 | Close Tab |
| Alt+F4 | Exit |
| Ctrl+Tab, Ctrl+Shift+Tab | Next Tab, Previous Tab |
| Ctrl+Z, Ctrl+Y | Undo, Redo |
| Ctrl+X (or Shift+Delete), Ctrl+C (or Ctrl+Insert), Ctrl+V (or Shift+Insert), Ctrl+A | Cut, Copy, Paste, Select All |
| Ctrl+G | Go To |
| Alt+Left, Alt+Right | Go Back, Go Forward |
| Ctrl+F, Ctrl+H | Find, Replace |
| F3, Shift+F3 | Find Next, Find Previous |
| Ctrl+Shift+F | Find in Files |
| Ctrl+Shift+E, F12 | Raw Markdown on or off |
| Ctrl+Shift+W, Ctrl+Shift+R | The formatted view, the raw Markdown view |
| F8 | Paragraph markers |
| F9 | The outline |
| F11 | Full screen |
| F7 | Compare with the saved version, on or off |
| Alt+Down, Alt+Up | The next difference, the one before |
| Ctrl+Shift+D | Focus Mode |
| Ctrl+K | Hyperlink |
| F5 | Date and Time |
| Ctrl+Shift+F5 | Bookmark |
| Ctrl+1 to Ctrl+6, Ctrl+0 | Heading 1 to 6, an ordinary paragraph |
| Ctrl+=, Ctrl+- | Increase and decrease the heading level |
| Ctrl+Shift+[, Ctrl+Shift+] | Ordered list, bullet list |
| Ctrl+Shift+T | Task list |
| Ctrl+Shift+Q | Quote |
| Ctrl+Shift+C | Code fences |
| Ctrl+Shift+L | Horizontal rule |
| Ctrl+Shift+Backspace | Delete the table row |
| Ctrl+B, Ctrl+I, Ctrl+U | Bold, italic, underline |
| Ctrl+\`, Ctrl+Space | Inline code, clear formatting |
| Ctrl+M | An em dash (—) |
| F1 | User Manual |

Not listed, and not to be changed: the arrows, Home, End, Page Up and Page Down (with Ctrl
to go by words and to the ends of the document, with Shift to select), Backspace and Delete
(with Ctrl, a word), Enter, Shift+Enter, Tab and Shift+Tab, Escape (closes the find bar) and
Ctrl with the mouse wheel (zoom).

## Help

- **Help > Getting Started** opens a short guide to MarkPad, read-only, in a tab of its own.
- **Help > User Manual** (F1) opens this manual, read-only, in a tab of its own.
- **Help > Keyboard Shortcuts** lists every command with its keys, to read (and a box to
  find one by its words); **Tools > Keyboard Shortcuts...** is where you change them: see
  [Keyboard shortcuts](#keyboard-shortcuts).
- **Help > Report a Problem...** opens a short form in your web browser, to tell us of a
  problem, an idea or a question. MarkPad fills in its version, its edition (Free, Pro trial
  or Pro) and your version of Windows; you say what happened, and leave your e-mail address if
  you'd like an answer. Nothing is sent until you send the form, and you need no account to
  send it.
- **Help > License...** says whether MarkPad is Free, Pro, or on a trial of Pro, and whose
  license it is: see [Free and Pro](#free-and-pro).
- **Help > About MarkPad** says which version you have: its version, 1.0, and in
  parentheses its build, the date and time it was built, in UTC, and after a hyphen the
  commit of MarkPad's source it was built from (2026.9.29.421-0a6687d is 29 September
  2026, 04:21 UTC), then whether it runs as a 64-bit or a 32-bit program, and which
  edition it is.
- **Help > Check for Updates...** looks on the web for a newer version of MarkPad: see
  [Updates](#updates).

### Updates

MarkPad finds out by itself when a newer version is out, and installs it when you say so.
Its versions are published on the web at <https://github.com/optimax/markpad-releases>, where
each one's installers can also be downloaded by hand.

- **When it starts**, MarkPad looks on the web for a newer version, at most once a day,
  without stopping you from working. If there is one, a bar across the top of the page says
  so, with three buttons:
  - **What's New** shows what is new in it, and offers to download and install it;
  - **Skip This Version**: you are not told of this version again when MarkPad starts (Help
    > Check for Updates still shows it);
  - **Not Now** closes the bar: you are told again another day.

  To turn this off, clear **Tools > Options > Files > Look for a newer version of MarkPad
  when it starts (once a day)**.
- **Help > Check for Updates...** looks at once. It says that you have the newest version,
  or shows the newer one, or says why it could not find out (no connection to the web, for
  example).
- **Download and Install** downloads the installer, shows how far it is (Cancel stops it),
  and checks that it is the very installer Optimax published. Then MarkPad asks about the
  documents with unsaved changes, as File > Exit does, closes, and runs the installer, which
  replaces the version you have. Windows asks whether to let it make changes to your
  computer; the installer then works as when you first installed MarkPad. Its last page has
  **Start MarkPad**, checked: Finish starts the new version.
- **A copy of MarkPad you did not install with its installer** (one copied to a folder)
  cannot be replaced by it: there the button is **Download**, which downloads and checks the
  installer and shows it in its folder, for you to run.

To look for a newer version, MarkPad asks the web for a small file that says what the newest
version is. It sends nothing about you or your documents: the web server only sees your
computer's address and "MarkPad" with the version you have. The installer is downloaded to
`%LOCALAPPDATA%\Optimax\MarkPad\Updates`.

## Free and Pro

MarkPad is one program. Without a license it is **MarkPad Free**; with a license key from
Optimax it is **MarkPad Pro**; and once, for 30 days, it can be Pro on trial, after which it
is Free again. Your Markdown files are the same in either: Free opens and saves every
Markdown file Pro writes. STEAM files, books, e-books opened as Markdown, saving as a web
page, RTF, Word, PDF or an e-book, and code highlighted in its language's colors are Pro's.

In Free, a Pro command is still on its menu, with a small **PRO** beside it; the pointer on
the mark says that it is part of MarkPad Pro. Choosing it says so too, and offers the trial,
or a license key, instead of doing it; after the first time, until MarkPad is started again,
the status bar says so instead.

So do the other things that are Pro's in Free: a tab's Close Multiple Tabs, Pin Tab,
Rename... and Open Containing Folder (marked **PRO** on the tab's menu); a tab dragged out
of the window; a sixth document open at once; Reopen All Recent Files (Open Recent lists
the five newest files in Free); a table's columns dragged wider or narrower; Tab and
Shift+Tab at the start of a heading; and the find bar's regular expressions. The panes
beside the text -- the outline, links, images, bookmarks and find results -- are not shown
in Free, and are where you left them once Pro is. In **File > Properties**, Free shows the
front matter but does not change it.

What you set up for Pro stays where it is in Free, and is used again when Pro is: the keys
you gave the commands, your stylesheets, your own corrections and special characters, the
dates' formats, printing's stylesheet, headers and footers, which paragraph markers are
shown, the paragraphs' numbers and types, how long an alert takes to fade, the outline's
look, regular expressions in the find bar, a document's own spelling language (`language:`
in its front matter) and the color of the line under a word spelled wrong. Free does not use
them: it draws every document in the built-in look, has the keys MarkPad starts with, prints
with "Page 2 of 5" at the foot of each page, shows every marker, checks spelling in Windows'
language, and Tools > Options shows those options greyed, under **PRO**. Starting the trial
or entering a key puts them back at once.

**Help > License...** shows the edition, whom the license is for and until when, and the day
the trial started. **Start 30-Day Trial** starts the trial, and **Enter License Key...** takes
a key: your name and email (and your company, if your license names one), as the license
gives them, and the key itself, pasted from its first line, `-----BEGIN OPTIMAX
LICENSE-----`, to its last. A key on the clipboard is pasted in for you. **Import from
File...** reads them from the text file your license came in instead: the key, and, where
the file also says whom the license is for, your name, company and email. From a file of
the key alone, it reads the key, and what you typed of the rest stays.
