[← Back to the portfolio](../../../README.md)

# <img src="logo.png" width="34" alt=""/> Legacy Files

**Windows x64 · Version 0.7.0 · Spanish interface · Active development**

Legacy Files is a desktop file manager I built in Python and Kivy. It brings folder comparison, document search and file previews into one window. The source code is private. The app is free for personal, non-commercial use.

![Desktop view with two folder tabs, shortcuts and a file list](desktop.png)

## Check a backup before copying

In this example, both folders contain an identical calendar and different versions of `Ideas.txt`. Only the left folder contains `Bocetos/Fotos/Lugares.txt`. Selecting the missing file leaves both versions of the notes untouched.

![Side-by-side comparison of two folder trees with identical, different and missing files](folder-comparison.png)

The review shows the source, destination, relative paths and total size. When pasting from the clipboard, users can skip a name conflict or keep both copies under different names. They can apply that choice to the remaining conflicts.

<p align="center">
  <img src="copy-review.png" alt="Reviewing the selected file and total size before copying" width="49%"/>
  <img src="paste-conflicts.png" alt="Resolving a name conflict by skipping it or keeping both copies" width="49%"/>
</p>

## Find a document by a phrase

Searching for *bosque de hayas* (beech forest) finds the phrase in a PDF itinerary and two Word documents. Each result includes a snippet, the folder and the page or paragraph number.

![Search results for the same phrase across PDF and DOCX files](document-search.png)

Opening a result takes the reader to page two of the itinerary or highlights the phrase in the Word document. Search runs on demand without saving queries or building a permanent index. PDFs need an extractable text layer.

<p align="center">
  <img src="pdf-viewer.png" alt="PDF itinerary open on page two at the matching day" width="49%"/>
  <img src="docx-match.png" alt="Matching phrase highlighted in the second paragraph of a Word document" width="49%"/>
</p>

## Organize files and review storage

The storage view groups files by type and size. Duplicate detection checks file contents so copies with different names appear together. The example below identifies two copies of the same task list.

<p align="center">
  <img src="storage.png" alt="Storage breakdown by category and largest files" width="49%"/>
  <img src="duplicates.png" alt="Two identical files with different names grouped for review" width="49%"/>
</p>

Batch renaming previews every proposed filename and supports undo during the session. The table viewer opens CSV and spreadsheet data directly in the app.

<p align="center">
  <img src="batch-rename.png" alt="Preview of five numbered filenames with their original extensions" width="49%"/>
  <img src="spreadsheet.png" alt="Weekly schedule displayed as a table in the CSV viewer" width="49%"/>
</p>

## Work in a narrow window

When the window gets smaller, navigation moves to the bottom. Users can still filter files by type, modification date and minimum size.

<p align="center">
  <img src="compact.png" alt="Compact file browser with navigation at the bottom" width="35%"/>
  <img src="filters.png" alt="Filters for file type, date and minimum size in the compact layout" width="35%"/>
</p>

## Connect folders and control local history

Legacy Files can browse Windows network shares, open locally synced folders and download files over HTTPS from a read-only WebDAV connection. Recent files and thumbnails can be turned off independently.

<p align="center">
  <img src="network.png" alt="Connection options for WebDAV, Windows shares and synced folders" width="49%"/>
  <img src="privacy.png" alt="Privacy settings with recent files and thumbnails disabled" width="49%"/>
</p>

## Implementation

- **Python and Kivy** handle navigation, tab state and the desktop interface. File operations run on a background worker so the interface stays responsive during scans.
- **PDFium via pypdfium2** renders PDF pages and extracts text. **defusedxml** reads document XML, and **Pillow** generates image previews.
- **PyInstaller** packages the application for Windows x64. Tests cover folder comparisons, clipboard conflicts and document search, along with interactive checks at desktop and compact window sizes.

[← Back to the portfolio](../../../README.md)
