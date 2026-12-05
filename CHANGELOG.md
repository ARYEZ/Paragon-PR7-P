# Changelog

## 0.3.7

- **The header shows the PR7-P mark alone**, at the left where the word PARAGON was: PARAGON is off every family app's header (the owner's choice). The window's title, the installer and the app's name are unchanged.

## 0.3.6

- **Check for Updates works when GitHub is asked too often.** GitHub answers its update address only 60 times an hour per internet connection, and every family app and PR7-U count against the same 60 (PR7-U asks for all of them at once), so checks stopped at "GitHub couldn’t be reached (rate limit exceeded)". When GitHub says no, the newest release is now read from GitHub's web pages instead (its page, its files list and the notes from its CHANGELOG.md), which that limit doesn't cover; after a "rate limit" answer the pages are used straight away until GitHub resets. A download whose size the pages don't give is checked against its own length, so a broken one is still never run.

## 0.3.5

- The family list (`family.py`) knows the newest Paragon app: PR7-H (batch renamer and media manager),
  so links between the apps and the PR7-U offer find it.

## 0.3.4

- File > **Edit in Paragon Photo** (Shift+E, IrfanView's external editor key) opens the picture in the family's image
  editor. It appears once Paragon Photo is installed; a changed picture asks to save first.

## 0.3.3

- The family list (`family.py`) knows the three newest Paragon apps: PR7-HW (hardware information), PR7-BK
  (backups) and PR7-TM (terminal), so links between the apps and the PR7-U offer find them.

## 0.3.2

- The family list (`family.py`) knows the four newest Paragon apps: PR7-HX (hex editor), PR7-DB (SQLite browser),
  PR7-UN (uninstaller) and PR7-LN (launcher), so links between the apps and the PR7-U offer find them.

## 0.3.1

- The family's list knows the newest apps (PR7-HB, PR7-FS, PR7-AR, PR7-WM), so links between apps and Check for Updates find them.

## 0.3.0

- **One finish for the whole family.** Choosing OBSIDIAN or AURORA here switches every Paragon app, open ones included (within a couple of seconds), and every app starts in the family's choice.
- In AURORA, group titles and selected rows are dark and readable (they were white on the light finish).

## 0.2.1

- Knows the whole family: PR7-DU, PR7-CB, PR7-IS, PR7-PM and PR7-SM are in its list of family apps (their permanent install IDs), so the family links find them when they're installed.

## 0.2.0

- **Check for Updates knows PR7-U**, the family installer. When it's installed, the update window has **Update All in PR7-U**, and a check by hand that finds PR7-P up to date offers to open PR7-U for the rest of the family.

## 0.1.0

- First version: an image viewer that works the way IrfanView and ImageGlass work, in the Paragon family look.
- Reads JPEG, PNG, animated GIF, WebP, BMP, TIFF, ICO, SVG, TGA, AVIF, JPEG 2000, PCX and Photoshop files; the
  camera's orientation is applied.
- Moves through the folder (keys, wheel, thumbnail strip); fit only big images, fit to window, original size, zoom at
  the pointer; selection and moving the picture with the mouse.
- Rotate, flip, crop, resize, canvas size, auto-adjust, sharpen, colour corrections, greyscale, negative, with Undo.
- Save and Save as in JPEG (camera details kept, orientation reset), PNG, WebP, BMP, TIFF, GIF and AVIF.
- Copy to, Move to, Rename, Delete to the Recycle Bin, Show in folder, Set as wallpaper, Print.
- Image information with the camera details, Thumbnails, Slideshow, full screen.
- One window for every picture opened; Open with and Default apps; Check for updates; OBSIDIAN and AURORA.
