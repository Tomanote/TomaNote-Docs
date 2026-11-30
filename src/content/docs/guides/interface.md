---
title: Interface overview
description: A tour of every region of the TomaNote interface.
---

TomaNote's interface is split into a few clearly separated regions. On larger screens you get a left sidebar, a horizontal tab strip, the editor and a right sidebar with tools. On phones and other small screens the app switches to a note list, a top search bar and a full-screen editor.

![interface-desktop-light](/screenshots/interface-desktop-light.png)

## Left sidebar (desktop)

The narrow left sidebar gives you quick access to the app's main actions, each with a tooltip. **Search** sits at the top; the rest of the buttons sit at the bottom:

- **Search** — opens the command palette (`Ctrl+K`).
- **Support** — opens the support modal.
- **Zen mode** — enters full-screen writing mode.
- **Keyboard shortcuts** — opens the shortcuts help (`Alt+/`).
- **Settings** — opens the settings modal (`Alt+S`).

The TomaNote logo sits at the top of the sidebar.

![interface-sidebar-left](/screenshots/interface-sidebar-left.png)

### Zen mode

Zen mode expands TomaNote to the whole screen with the browser's Fullscreen API, leaving nothing but the app and your note.

- Click the **Zen mode** button in the left sidebar to enter it; click it again (now labelled **Exit Zen mode**) to leave.
- `Esc` and your operating system's own fullscreen shortcuts also leave it — the button icon and label always follow the real state.
- Zen mode is presentation only: it never touches your notes, tabs or save state.

### Support modal

The **heart** button in the left sidebar — and on the mobile bottom bar — opens the support modal: a small, accessible dialog with four actions.

| Action | Opens |
| --- | --- |
| Give TomaNote a Star | The GitHub repository |
| Report an Issue | The GitHub issue tracker |
| Buy Me a Coffee | buymeacoffee.com |
| Support on Ko-fi | ko-fi.com |

The links open in a new tab. Close the modal with its **X**, by clicking outside it, or with `Esc`.

## Tab strip

Your open notes live as tabs in a horizontal strip at the top of the main area:

- Click a tab to switch to that note.
- Hover a tab to reveal its **rename** and **delete** buttons.
- **Pinned** tabs stay at the front and keep their emoji.
- Drag a tab to reorder it, or press `Alt+1` to `Alt+9` to jump to a specific tab.
- Press **+** (or `Alt+N`) to create a new note.

## Editor

The main area is the editor, where you write. Its paper background can be **flat**, **underlined** or **gridded** (see [Settings](/guides/settings/)). When there are no open notes, an empty state appears: "Oops… nothing here!".

![interface-empty-state](/screenshots/interface-empty-state.png)

## Right sidebar (desktop)

On desktop (screens of 768 px and wider) a static panel on the right side hosts the tools:

- **+** — create a new note.
- **Content** — redo, undo, copy, paste.
- **Font** — bold, underline, italic.
- **Tab** — pin, rename, delete the active tab.

See [Tools & right sidebar](/guides/tools/) for details.

## Mobile: list, search and editor

On screens up to 768 px the layout changes completely: the tab strip becomes a **note list**, search moves to a **top bar** and opening a note fills the screen.

1. **Search** at the top filters the list as you type.
2. **The list** shows every note as a full-width row, with pinned notes grouped first.
3. **Tap a note** to open it in the full-screen editor.
4. **Return**, in the top-left corner, commits the edit, saves and takes you back to the list.

The bottom bar keeps the **Content** and **Font** groups, plus **Support**, **Settings** and the **+** button. See [Mobile app](/guides/mobile-app/) for the full flow.

![interface-mobile](/screenshots/interface-mobile.png)

## Save indicator

When you pause typing, a small **Saved** indicator appears at the bottom-right of the editor. `Ctrl+S` shows it instantly.
