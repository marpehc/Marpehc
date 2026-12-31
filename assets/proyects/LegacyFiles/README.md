[← Back to the portfolio](../../../README.md)

# <img src="logo.png" width="34" alt=""/> Legacy Files

**Android · v0.7.0 in development · Spanish interface · Private source**

I’m building Legacy Files for Android. It uses Android’s Storage Access Framework so users can choose a folder through the system picker. The storage provider determines which actions are available, including creating, renaming and moving files.

## Browsing on a phone

The bottom bar puts files, favorites, recent items and storage within reach. Tabs preserve each folder’s filters and sort order.

> All screenshots in this gallery come from the Windows test environment, including the compact layouts. Android device testing is pending. This preview does not include an APK.

<p align="center">
  <img src="compact.png" alt="Compact file browser with navigation at the bottom" width="35%"/>
  <img src="filters.png" alt="Filters for file type, date and minimum size in the compact layout" width="35%"/>
</p>

## Development gallery

I use Windows to test layouts and file operations. These examples show the prototype. Recursive comparison, PDF text search and batch renaming still need Android integration.

![Wide test layout with two folder tabs, shortcuts and a file list](desktop.png)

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

## Connect folders and control local history

The Windows test build can browse network shares, open locally synced folders and download files over HTTPS from a read-only WebDAV connection. Recent files and thumbnails can be turned off independently.

<p align="center">
  <img src="network.png" alt="Connection options for WebDAV, Windows shares and synced folders" width="49%"/>
  <img src="privacy.png" alt="Privacy settings with recent files and thumbnails disabled" width="49%"/>
</p>

## Android implementation

- **Python and Kivy** handle touch controls, folder tabs and navigation. File operations run on a background worker.
- **Pyjnius** connects the app to Android’s folder picker, document providers, PDF renderer and share sheet.
- **Buildozer** is configured for Android 7.0 and later on ARM devices. The app requests access to user-selected folders through the system picker.

[← Back to the portfolio](../../../README.md)
