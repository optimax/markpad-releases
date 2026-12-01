# Getting Started with MarkPad

MarkPad edits Markdown the way a word processor edits a document: you see headings, lists,
links and tables as they look, and the file is plain Markdown that any other program can
read. This guide is open read-only; to try things, start a new document with **Ctrl+N**.

## Writing

Type as you would in a word processor. The marks Markdown uses (`**`, `#`, `>` and the
rest) stay out of sight; when the caret is in something they mark, they show, so that you
can change them.

- **Enter** ends a paragraph. **Shift+Enter** breaks the line inside it.
- In a list, **Enter** starts the next item; **Enter** on an empty item ends the list.
- **Tab** in a list item indents it, and at the start of a heading (MarkPad Pro) makes it
  one level lower; **Shift+Tab** does the opposite.
- **Ctrl+Z** undoes, **Ctrl+Y** redoes. Undo all the way back to where you saved, and the
  document is unchanged again.

## Formatting

| Keys | What they do |
| --- | --- |
| Ctrl+B, Ctrl+I, Ctrl+U | Bold, italic, underline (`==text==`) |
| Ctrl+1 to Ctrl+6, Ctrl+0 | Heading 1 to 6, or an ordinary paragraph |
| Ctrl+=, Ctrl+- | One heading level higher, or lower |
| Ctrl+Shift+[, Ctrl+Shift+] | Numbered list, bullet list |
| Ctrl+Shift+T | Task list, with boxes to check |
| Ctrl+Shift+Q | Quote      |
| Ctrl+Shift+C | Code block |
| Ctrl+Shift+L | Horizontal line |
| Ctrl+\`, Ctrl+Space | Inline code, clear formatting |

The **Format** and **Paragraph** menus have these and more: strikethrough, subscript and
superscript, inline code. The paragraph-type box on the toolbar says what the caret is in,
and changes it.

## Tables, pictures and links

- **Table > Insert Table...** makes a table; the Table menu adds and removes rows and
  columns, and aligns a column.
- **Insert > Image From File...** copies a picture beside the document and puts it in;
  **Insert > Image File Reference...** points at a picture where it is. A paragraph of one
  picture shows it centred.
- **Ctrl+K** (Insert > Hyperlink...) makes a link, and **Ctrl+click** follows one: to a
  heading of the document, another file, or a web page.
- **Insert > Special Character** puts in what the keyboard has no key for: dashes, curly
  quotes, the copyright and trademark signs, and more.

## Seeing the Markdown

- **Ctrl+Shift+R** shows the Markdown itself, and **Ctrl+Shift+W** goes back; **F12**
  switches from one to the other. Both views are the same document, with one undo history.
- **View** shows paragraph markers (**F8**), numbers and types, sets how wide the document
  is laid out, and zooms (so does **Ctrl** with the mouse wheel). **F11** is full screen.
- The small triangle beside a heading, in the margin, **collapses** everything under it
  and expands it again; **View > Collapse All** and **Expand All** do every heading.

## Finding your way

- **Ctrl+F** finds, **F3** and **Shift+F3** go to the next and previous match, and
  **Ctrl+H** replaces.
- **Ctrl+G** goes to a paragraph, and a column in it.
- **Alt+Left** goes back to where you were before a link or a Go To, and **Alt+Right**
  forward again.

## Files

- **File > Open in New Window** opens a file in another MarkPad, and leaves this one as it
  is.
- **File > Export As** writes a copy of the document as a web page (HTML), a Rich Text
  Format file, a Word document or an e-book, and leaves the document as it is, in its
  Markdown file; **File > Export as PDF** makes a PDF of it (both MarkPad Pro's).
- **File > Properties** counts the words and shows the document's front matter, the YAML
  block at the top of a file that says what it is.
- A file that is read-only opens read-only, as this guide does: nothing changes it, and
  **Save As** makes a copy that you can change.
- If another program changes the file you have open, MarkPad asks whether to read it again.

## Settings

**Tools > Options** shows the settings you are most likely to change, in groups: the
document, the view, the outline, editing, files, auto-correct and printing. OK puts them on
the window at once.

**Tools > Settings > Edit Settings...** (MarkPad Pro) opens MarkPad's settings file in the
program Windows has for it:
the window, the toolbar, the paragraph markers, what is reopened when MarkPad starts, and
more. MarkPad takes up what you change there when you come back to it.

## Free and Pro

Without a license, MarkPad is **MarkPad Free**. A command of **MarkPad Pro**'s is still on its
menu, marked **PRO**; choosing it offers Pro instead: a 30-day trial, once, or a license key
(**Help > License...**). Your Markdown files are the same in either. The manual's last
section, **Free and Pro**, says which parts are Pro's.
