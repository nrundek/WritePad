# Writepad

Editor for writing .docx, .rtf, .txt, ..md and .py files.

**Verzija:** 3.5

## Šta je novo

# Writepad

**English** | [Hrvatski](README.hr.md)

Writepad is an accessible Windows writing application for authors, students and anyone who wants to concentrate on writing. It is designed to work well with screen readers and braille displays, and for people with low vision or dyslexia. Its interface is available in Croatian, Serbian and English.

Current version: **3.5** (see [what has changed](CHANGE.md)).

Official website: <https://tiflolab.eu>

## Features

- **Documents** – opens and saves plain text (TXT), Microsoft Word (DOCX), RTF and Markdown (MD) documents; Save As can also produce PDF and HTML. New documents are saved as TXT by default.
- **Workspace** – after Ctrl+W closes the last document, Writepad stays open and a screen reader says "Writepad, workspace". From there choose what to do next in the File and Help menus.
- **A4 pages** – with Word wrap on, the document is shown as A4 sheets with equal 2.5 cm margins, like Microsoft Word. With Word wrap off it is one continuous sheet whose lines follow the window width.
- **New page** – Ctrl+Enter inserts a page break, as in Word.
- **Formatting** – headings 1–6, body text, bold, italic, underline, alignment, font and size.
- **Pandoc Markdown** – a Markdown writing mode with a rules guide, extensions, syntax check and HTML preview, using the bundled Pandoc. The heading list, counts, spell checking and Word/RTF export follow Pandoc's rules (blank line before headings, block quotes, links, images, `[text]{.underline}`, strikeout, super- and subscript, code and math), and long documents stay fast while typing.
- **Counters and goals** – words, characters (with and without spaces), pages, lines and text page units (1800 or 1500 characters), plus a writing goal with a progress bar.
- **Bookmarks and navigation** – bookmarks (Text tools > Bookmarks), Go to line, Go to page and a heading list.
- **Page numbers, header and footer** – Text tools > Page numbers puts the number at the top or bottom of the page, left, centre or right, as in Word, with formats 1, I, i, a, A, "Page 3" or "Page 3 of 10". Text tools > Header and Footer have left, centre and right text, a different first page and even pages, fields for the page number, number of pages, date, title and author, and the distance from the edge. They are shown on the pages, printed, saved to PDF and Word and read back from Word. When the caret moves to another page, Writepad speaks its header, page number and footer before the text (for example "Zaglavlje, lijevo, Naslov knjige. Broj stranice 2, lijevo.") and, with the NVDA add-on, the braille display shows `hd, left, Naslov knjige; pg 2, left` (`ft` for the footer). Speech follows the interface language; braille messages are in English.
- **Line spacing** – Text tools > Line spacing: 1.0, 1.15, 1.5, 2.0, 2.5 and 3.0, line spacing options (at least, exactly, multiple, space before and after) and adding or removing space before or after a paragraph. File > Accessibility > Announce line spacing speaks "Prored 1,5" (braille `msg ls 1.5`) when the caret enters a paragraph with other spacing. Line spacing is kept in the document, Word and RTF.
- **Tables** – Text tools > Tables > Insert table works like LibreOffice: name, columns, rows, heading rows that repeat on new pages, a table that is not split over pages, and borders. Rows and columns can be inserted and deleted, Tab in the last cell adds a row, Ctrl+Alt+arrows move between cells, and each cell is read with its column heading (braille `msg tbl r2 c1`). In Word it is a real table with its name and repeating heading row.
- **Safety** – automatic recovery copies every 30 seconds and up to 10 previous versions of each document for 30 days.
- **Python programs** – File > New Python program (Alt+Shift+P) opens a window for writing, running, checking and debugging Python, with its own menus and shortcuts (F1 in it lists them). .py files open there too. Running needs Python 3 from python.org.
- **Voice input** – File > Voice input > Start / finish recording speech (Alt+Shift+G) records the microphone and inserts the recognized text at the caret, using the same services and API key as Text transcript.
- **Dictation writing** – File > New dictation document opens a blank page with a small MP3/WAV player for transcribing recordings. Ctrl+Space plays and pauses the recording both in the text and in the player, the Left and Right arrows move 5 seconds back or forward while the player has focus, and Ctrl+Tab switches between the text and the player.
- **Text transcript** – File > Text transcript: Open audio file (Ctrl+Shift+T) turns the speech in an MP3 or WAV recording into text in an ordinary document window with every menu; Start transcription (Alt+Shift+T); Spoken language... and Choose transcription... open a list on Enter; Timestamps in the transcript; Service API key. Recognition runs in the cloud with your own API key, kept encrypted for your Windows account: Groq (free key with limits), OpenAI, Deepgram, AssemblyAI, ElevenLabs, Speechmatics, Gladia or Mistral. Recordings that are too large are sent in parts. A progress bar follows the work and the transcription ends with a "finished" message and OK.
- **Writing speed** – File > Writing speed times your typing from the first character until you press Enter twice, then writes the total time, characters including spaces and the average speed in characters, words and syllables per minute.
- **Writing journal** – a private journal and activity log for each document.
- **Typing sounds** – optional typewriter or Perkins braille writer sounds (File > Accessibility).
- **Spell checking** – Hunspell dictionaries for Croatian, Serbian (Latin and Cyrillic) and English.
- **Text tools** (formerly Tracking) – a Microsoft Word–style *Track changes* that suits screen readers: inserted text is marked, deleted text is kept outside the document, every change is spoken with its author and can be accepted or rejected from the keyboard or an accessible list. The same menu holds comments with replies, an accessible comment list and a right-click / Applications-key menu (Reply, Review, Delete comment). While you move through the text by letters, words, lines or paragraphs, Writepad speaks "Bold on" before formatted text and "Bold off" at its end (and the same for italic and underline), the font where it changes, and where comments and changes start and end, so you always know what is formatted, commented or changed and where. With the Writepad add-on for NVDA (installed from File > Accessibility) these markers are heard right before the text they belong to. Markdown writing has no formatting announcements. The comment and change lists name the exact text, page, line and sentence each entry refers to.
- **Formatting tones and braille messages** – bold, italic and underline are announced with tones instead of the words "Bold on" / "Bold off": low for bold, higher for italic, highest for underline, and the same tone a little lower and shorter where the formatting ends. With the Writepad add-on for NVDA the tones are heard in their place in the text and the braille display shows `msg b`, `msg i` or `msg u` before the formatted text, `msg h1`…`msg h6` before a heading (spoken as "Heading 1"…), `msg cmn` on commented text, `msg rev` on a revision and `msg arial 17` where the font changes ("msg" marks a message, not part of the text). File > Accessibility > Announce formatting with tones switches back to the spoken words.
- **Formatted text window** – Ctrl+Shift+W lists only the bold, italic and underlined text and the text with a comment or revision, one per line with its page and line; Enter goes to it in the document and Escape closes the window.
- **What's new** – Help > What's new describes the new features of the current version.
- **Updates** – checks tiflolab.eu for a newer installer and offers **Update** (install it, then restart Writepad with What's new) or **Download** (only save the installer). If Writepad is still open, the installer offers to close it and continue.

Formatting, goals, bookmarks and the journal of TXT and MD documents are stored privately by file name, with a content check, so the document folder contains only the document itself.

## Accessibility

- Every command is available from the menu, the right-click menu and the keyboard, with spoken and visual feedback.
- **Increase / Decrease font** (Ctrl++ / Ctrl+-) changes the size of the letters by one point between 12 and 34 points. The page keeps its size and the text reflows into lines and pages. This is a display preference; printing and the saved document keep their own font sizes. Ctrl+Shift++ restores the default size.
- **Dark mode** – light text on a dark background throughout the application.
- **Dyslexia-friendly display** – a legible sans-serif font, larger text, 1.5 line spacing, left alignment and a warm low-glare background.
- File > Accessibility also holds Announce new line, the typing sounds, every announcement setting (comments, revisions, bold, italic and underline, tones, font, headings, line spacing, header, footer and page number), Read formatting at cursor, the formatted text window and Install the NVDA add-on.
- Windows high-contrast themes are respected.

## Keyboard shortcuts

| Shortcut | Command |
| --- | --- |
| Ctrl+N | New document |
| Ctrl+O | Open document |
| Ctrl+S / Ctrl+Shift+S | Save / Save as |
| Ctrl+P | Print |
| Ctrl+W | Close the document and return to the workspace |
| Ctrl+Shift+T | Text transcript > Open audio file (speech in an MP3 or WAV file to text) |
| Alt+Shift+T | Text transcript > Start transcription |
| Alt+Shift+G | Voice input > Start / finish recording speech (the microphone recording is recognized by the chosen speech recognition service and inserted at the caret) |
| Alt+Shift+S | Merge files |
| Ctrl+Shift+P | Preferences |
| Ctrl++ / Ctrl+- | Increase / decrease font |
| Ctrl+Shift++ | Reset font size |
| Ctrl+Enter | New page (page break) |
| Ctrl+Z | Undo |
| Ctrl+M | Start / end selection |
| Ctrl+F5 | Insert date and time |
| Ctrl+F / Ctrl+Shift+F3 / Ctrl+H | Find / find next / replace |
| Ctrl+G / Ctrl+Shift+G | Go to line / go to page |
| Ctrl+Shift+F | Font and size |
| Ctrl+1 … Ctrl+6, Ctrl+7 | Headings 1–6, body text |
| Ctrl+Shift+1 / 2 / 3 | Bold / italic / underline line or selection |
| Ctrl+Shift+H | Heading list |
| Ctrl+Shift+E | Track changes on / off |
| F9 / Shift+F9 | Next / previous change |
| Ctrl+F9 / Ctrl+Shift+F9 | Accept / reject change |
| Ctrl+Shift+F2 | Read change at cursor |
| Ctrl+Shift+R | List of changes |
| Ctrl+Shift+K | New comment |
| F11 / Shift+F11 | Review comment / reply to comment |
| F12 / Ctrl+Shift+F12 | Next / previous comment |
| Shift+F12 | Writing journal |
| Ctrl+Shift+L | Comment list |
| Alt+Shift+P | New Python program |
| Ctrl+Shift+D | New dictation document |
| Ctrl+Shift+M | Writing speed |
| Shift+F1 / Shift+F2 | Read header / read footer of the current page |
| Shift+F3 | Read formatting at cursor |
| Ctrl+Shift+W | Formatted text window (Escape closes it) |
| Ctrl+Shift+U | Match font and size to surrounding text (Edit menu) |
| Tab / Shift+Tab | Next / previous table cell (Tab in the last cell adds a row) |
| Ctrl+Alt+arrows | Table cell above, below, left or right |
| Shift+F6 | HTML preview |
| F1 | Help |
| F2 | Word, character and page counts |
| F3 | Current line |
| F4 | Writing goal and progress bar |
| F5 / F6 / F7 / F8 | Bookmark and resume / add / go to / delete bookmark |
| Ctrl+F10 / Ctrl+F11 | Recover document / save recovery copy |

In the dictation window: Ctrl+Shift+O opens an audio file, Ctrl+Space plays / pauses, Ctrl+Shift+Space returns to the start, Left / Right arrow in the player go back / forward 5 seconds, Ctrl+Tab switches between text and player, Ctrl+S saves as TXT and Ctrl+W closes the window. In the writing-speed window, Ctrl+S saves as TXT and Ctrl+W closes it.

The complete list, with a description of every menu command, is in Help (F1).

## Installation

Run `writepad_setup_3.5.exe` and follow the installer. It can register Writepad as an available editor for text and DOCX files without changing the Windows default apps, and registers the `writepad` command for the Run dialog. Uninstalling keeps your documents and settings.

Requirements: 64-bit Windows 10 or 11 with .NET Framework 4.8. The HTML preview uses Microsoft Edge WebView2.

## Building from source

Writepad is a Windows Forms application written in C#. It is built with the C# compiler included in .NET Framework 4 (`C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe`); no Visual Studio project is required.

```powershell
powershell -ExecutionPolicy Bypass -File writer-build\build.ps1
```

The script compiles `Writepad.exe` into `.writer-build`, builds the installer `writepad_setup_3.5.exe` and the Writepad add-on for NVDA (`Writepad-3.5.nvda-addon`), and copies the release files to `writer-dist`.

### Microsoft Store package (MSIX)

After `build.ps1`, build the Store package with Python 3 (standard library only, no Windows SDK needed):

```powershell
python writer-build\make_msix.py
```

It writes `writer-dist\Writepad_<version>_x64.msix` and the unpacked layout `.writer-build\msix-layout`. Enter the values from Partner Center > Product identity in `writer-build\msix-identity.json` first. The package is unsigned; the Microsoft Store signs it. The logos are in `writer-native\MsixAssets`.

When Writepad runs from the package, the Store delivers updates, so the built-in update check is switched off, and the package manifest registers TXT, MD, DOCX and RTF files and the `writepad` command instead of the registry. To try the package locally, turn on Developer Mode and run `Add-AppxPackage -Register .writer-build\msix-layout\AppxManifest.xml`.

### Self-tests

The application contains automated self-tests, each writing its results to the given folder:

```powershell
.writer-build\Writepad.exe --self-test <folder>
.writer-build\Writepad.exe --v2-self-test <folder>
.writer-build\Writepad.exe --writing-self-test <folder>
.writer-build\Writepad.exe --pandoc-self-test <folder>
.writer-build\Writepad.exe --python-self-test <folder>
```

## Repository layout

| Path | Contents |
| --- | --- |
| `writer-native/` | Writepad source code, resources, dictionaries and third-party components |
| `writer-build/` | Build script |
| `writer-dist/` | Release files (installer, NVDA add-on, notices) |
| `CHANGE.md` | Summary of changes |
| `CHANGELOG.md` | Full technical version history |
| `THIRD-PARTY-NOTICES.txt` | Licences of bundled components |

## Third-party components

Writepad bundles Pandoc, Microsoft Edge WebView2, WeCantSpell.Hunspell and Hunspell dictionaries. Their licences are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt), and their sources are shipped as `THIRD-PARTY-SOURCES.zip`.


## Preuzimanje

- [Preuzmi Tiflolab_ScratchBlocks-1.4-setup.exe](https://github.com/nrundek/WritePad/releases/download/v3.5/Tiflolab_ScratchBlocks-1.4-setup.exe)
- [Stranica izdanja (Release)](https://github.com/nrundek/WritePad/releases/tag/v3.5)

## Slike aplikacije

![Slika aplikacije 1](screenshots/Tiflolab_ScratchBlocks-1.4-snimka.png)

---
*Objavljeno pomoću programa GH Programs.*
