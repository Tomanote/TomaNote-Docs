---
title: Backup & restore
description: Where TomaNote keeps your notes, what deletes them and how to back them up by hand today.
---

TomaNote is **local-first**: your notes are never uploaded anywhere, which also means there is no server copy to fall back on. This page explains what is stored, what can erase it, and how to keep your own backup until export/import ships.

## Where your notes live

- Every note and tab is stored in your browser's **local storage**, in a single entry named `tabsData`.
- The data belongs to the **browser profile** that created it, for the origin you use (for example `https://tomanote.app`). Another browser, another profile, a private window or another device starts empty.
- Browsers allow roughly **5 MB** per origin, which is a lot of plain text but not unlimited.

See [Privacy & data](/guides/privacy/) for the wider picture.

## What deletes your notes

- **Clearing site data** — "Cookies and other site data", "Cached images and files" combined with storage, or a browser cleanup tool.
- **Private / incognito windows** — everything is discarded when the window closes.
- **Resetting or reinstalling the browser**, or deleting its profile.
- **Storage cleanup by the browser** under pressure, which can evict local storage.

There is **no undo** for any of these: once the `tabsData` entry is gone, the notes are gone.

## Back up by hand (copy & paste)

Until export/import arrives, copying is the reliable route:

1. Open the note you want to keep.
2. Select everything in the editor (`Ctrl+A` / `Cmd+A`) and copy it (`Ctrl+C` / `Cmd+C`).
3. Paste it into a text file on your device — a `.md` file keeps the Markdown formatting, a `.txt` file keeps the plain text.
4. Name the file after the note and repeat for every note you care about.
5. Keep the files somewhere you already trust: a synced folder, an external drive or your own backup routine.

Include the note titles in your files or filenames: tabs are not part of the copied text.

:::tip
Do a backup round whenever a note matters to you. It takes seconds per note and is the only safety net while the app has no export button.
:::

## Advanced: copy the raw storage entry

If you are comfortable with developer tools, you can copy the whole store instead of note by note:

1. Open TomaNote and open the browser's developer tools.
2. Go to **Application → Local Storage** and select the TomaNote origin.
3. Copy the value of the `tabsData` key and save it as a `.json` file.

That file is a snapshot of every note and tab. Keep it as a backup; do not edit it by hand unless you know the format, and keep a copy of the current value before writing anything back.

## Restoring your notes

- **From copied text:** create a new note and paste the text back in. Formatting is preserved when the source was Markdown.
- **From a `tabsData` snapshot:** this is an advanced, manual operation performed in the browser's developer tools. Back up the current value first, restore only a snapshot you trust, and reload the app afterwards.

## No sync between devices

There are no accounts and no servers, so notes do not travel between devices on their own. Moving to a new device means backing up on the old one and restoring on the new one with the steps above.

## Coming in 0.6.x

A native **JSON / `.tmnt` export and import** is planned for the **0.6.x** milestone: one file with every note and tab, restorable on any device. This page will be rewritten with the exact steps when that lands; until then, manual copy is the supported workflow.
