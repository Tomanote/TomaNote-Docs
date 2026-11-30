---
title: Mobile app
description: The TomaNote 0.5.9 mobile experience — note list, top search bar and full-screen editor.
---

Since **v0.5.9**, TomaNote on small screens (viewports up to 768 px) works as a **note list** instead of a squeezed desktop tab strip. You browse your notes in one place, search from the top of the screen and open any note into a full-screen writing surface.

*[Image: Mobile List View]*

## The note list

Each note is a **full-width row** rather than a narrow tab. Rows share the same height, so the list keeps an even rhythm no matter how long each title is.

- Tap a row to open that note in the full-screen editor.
- Pin, rename and delete controls live **inline on the row** — there is no separate tab submenu.
- The list is the only scroll surface while you browse your notes.

### Pinned notes

Pinned notes move to the **top of the list**, keep their **full title** (the desktop strip collapses them to a star instead) and wear the TomaNote star. A thin **rule** separates them from the rest of the list; it appears only when there is at least one pinned and one unpinned note, so a fully pinned list needs no divider.

### List view only

The List / Grid toggle is **gated in 0.5.9**: the grid controls exist in the markup but stay hidden and inert. List mode is the only mobile layout in this release — grid view is planned for a later version.

### The welcome state

An empty list shows the TomaNote welcome art. As soon as the first note exists the art steps aside so your rows get the whole screen, and it comes back if you delete the last note.

## The top search bar

The search field sits at the top of the mobile screen, above the list.

*[Image: Top Search Bar]*

- Type to filter your open notes **by title or by content**, the same way the [command palette](/guides/command-palette/) searches.
- Matching is case-insensitive and substring-based; rows that don't match are hidden, and clearing the field brings every row back.
- Press `Enter` to open the best match — the first visible row — and the query clears itself.
- Notes created while a filter is active are filtered too.
- The bar only exists in the mobile band: going above 768 px clears the query, so a leftover mobile term never filters the desktop tab strip.

## The full-screen editor

Tapping a note turns the list into a **full-screen writing surface** that covers the note list and reaches down to the floating bottom bar, with no dead strip underneath.

*[Image: Full-Screen Editor]*

- The editor keeps the same Markdown engine, formatting tools and keyboard behaviour as on desktop.
- The tools stay in the bottom bar: **Content** (undo, redo, copy, paste), **Font** (bold, underline, italic), **Support** and **Settings**, plus the **+** button for a new note. See [Tools](/guides/tools/).
- Keyboard shortcuts are desktop-only: on touch devices you work from the bottom bar.

## The Return button

While a note is open full-screen, a **Return** button (`Volver` in Spanish) sits in the top-left corner of the writing surface.

One tap runs the whole close transaction:

1. **Commit** the current edit — the live editor is flushed into the note model.
2. **Save** the tabs, exactly as the autosave loop does.
3. **Close** the writing surface.
4. **Return** to the note list at the top, without reloading the page.

The label follows your interface language immediately, and screen readers announce the same word you see.

:::tip
This single tap is the safe way to leave a note: it persists what you typed instead of relying on the autosave pause.
:::
