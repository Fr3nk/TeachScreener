# teachScreener

Version: 1.0.0

teachScreener is a Chrome Manifest V3 extension derived from TeachFastDeluxe.
It helps teachers, trainers and support teams screen a visible browser tab,
capture it, annotate it and turn it into a local teaching document.

The product identity is intentionally minimal: white and light gray surfaces,
orange outlines and a compact screen-frame icon set.

## Architecture

- `manifest.json`: MV3 extension metadata, popup, service worker and icon paths.
- `background.js`: user-initiated visible-tab capture, document persistence,
  branding persistence and storage stats.
- `popup.html/css/js`: document dashboard, new capture, blank document creation,
  add-capture flow and deletion.
- `editor.html/css/js`: document editor, layered screenshots, crop, annotations,
  text boxes, reusable header logo, local save, HTML/Markdown/JSON export and
  print-to-PDF layout.

Saved documents use the local Chrome storage key `teachscreener_documents`.
Reusable logo settings use `teachscreener_branding`.
Pending captures use `pendingTeachScreenerCapture` in `chrome.storage.session`.

## Feature Set

- Capture the currently visible browser tab after a direct user click.
- Create or reopen local screen documents.
- Add one or more screenshots to the same document.
- Move, resize, overlap and reorder screenshots.
- Crop a selected screenshot.
- Duplicate screenshots as detail overlays.
- Annotate with pen, highlighter, rectangle, arrow and text.
- Add movable text boxes.
- Add optional orange or custom screenshot borders.
- Edit title, subtitle, export header and export footer.
- Store a reusable header logo locally in Chrome.
- Choose left, center or right logo alignment.
- Write or dictate explanatory text when browser speech recognition is available.
- Save documents in `chrome.storage.local`.
- Export editable HTML, Markdown and JSON backup.
- Print or save as PDF through the browser print dialog.
- Choose portrait or landscape page layout.

## Chrome Web Store Notes

The extension has one clear purpose: creating local teaching and support
documents from screenshots the user explicitly captures.

Requested permissions:

- `activeTab`: used only after the user clicks Capture or Add capture.
- `storage`: used for local document and branding storage.
- `unlimitedStorage`: needed because screenshot-based documents can exceed the
  default extension storage quota.

The extension does not load remote code, does not include analytics, does not
include ads and does not transmit captured content to a developer backend.

## Improvement Opportunities

- Add an import flow for `.teachscreener.json` backups.
- Add optional data minimization controls, such as removing source URLs from a
  document before export.
- Add a local storage cleanup screen with bulk delete and estimated document sizes.
- Add keyboard shortcuts for common editor tools.
- Add a small onboarding panel explaining Chrome's visible-tab capture limitation.
