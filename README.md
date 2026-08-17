# Favorites Editor for OnionOS

A single-file, offline editor for the OnionOS favorites list - `favourite.json` and
`favourite-folders.json`. Drop your `Roms` folder onto the page, rearrange things with a mouse,
and write the files back with a backup.

**One HTML file. No dependencies, no build step, no install, no network access.**

For best results, use a patched MainUI binary from [github.com/robcodedev/onionos-mainui-patcher](https://github.com/robcodedev/onionos-mainui-patcher) 
with folder support.

![The editor showing the favorites list, the folder tree and the system rail](screendump.png)

---

## Contents

- [Quick start](#quick-start)
- [Important: stock vs. patched MainUI](#important-stock-vs-patched-mainui)
- [Features](#features)
- [Repairing a corrupted favorites file](#repairing-a-corrupted-favorites-file)
- [Keyboard and mouse](#keyboard-and-mouse)
- [Browser support](#browser-support)
- [What it reads and writes](#what-it-reads-and-writes)
- [How it works](#how-it-works)
- [Limitations](#limitations)
- [Changelog](#changelog)
- [License](#license)

---

## Quick start

1. Download `onionos-favorites-editor.html`.
2. Switch the handheld off and put its SD card into your computer.
3. Open the HTML file in Chrome or Edge - either by double-clicking it, or by serving the folder
   over `http://localhost` (see [Browser support](#browser-support) for why localhost is better).
4. Drag `/mnt/SDCARD/Roms` onto the page, or press **Choose folder…**.
5. Edit. Press **Save…** when you're done, then eject the card through your operating system so the
   writes are flushed before you pull it out.

Nothing leaves your machine, and no file on the card is touched until you press Save.

---

## Important: stock vs. patched MainUI

Stock OnionOS reads `favourite.json` and **nothing else**. Folders live in a separate sidecar file
that stock builds ignore entirely, so for folder support you need a MainUI patched with
[onionos-mainui-patcher](https://github.com/robcodedev/onionos-mainui-patcher). That means not every change reaches every device:

| Change | Stock MainUI | Patched MainUI |
|---|---|---|
| Remove a favorite | ✅ | ✅ |
| Rename a label, fix a path, change a type | ✅ | ✅ |
| Add a game from the library | ✅ | ✅ |
| Reorder and sort | ✅ *(see below)* | ✅ |
| Folders, folder names, folder membership | ❌ | ✅ |

Ordering can reach a stock build, but only because the editor rewrites the record order inside
`favourite.json` itself. The **Write the display order into favourite.json** checkbox in the Save
dialog controls this and is **on by default**.

There is no perfectly faithful flat form of a folder tree, because folders are not records in
`favourite.json` - they simply do not exist there. What the editor writes is a grouped flattening:
for each folder in order, that folder's own items, then its subfolders' items, and finally the
loose items at the root. Games that sit together in a folder stay together and keep their relative
order, so a tree degrades into a sensibly grouped list rather than vanishing. It is not literally
the nested order you see on screen. Patched builds take their order from the sidecar regardless, so
the option changes nothing for them.

The Save dialog restates this every time, so it's never a surprise.

---

## Features

### Reading the card

- Parses `favourite.json` and `favourite-folders.json`, preserving unknown fields on every record it
  can read. Lines that are not valid JSON are reported and dropped. A record that stops mid-object -
  a truncated file, or a line cut short - has its closing brace restored so the surviving fields can
  be read, and is listed on load as repaired, since saving writes the repaired form back. Records
  carrying a repeated JSON key are flagged too, because only the last value of a repeated key
  survives parsing.
- Reads the box art in each system's `Imgs` folder, so favorites and library games show a preview.
- Reads every `<SYSTEM>_cache6.db` to build a searchable library of every ROM on the card,
  including the `PORTS/Shortcut/Shortcut_cache6.db` special case.
- Cross-references favorites against the caches and flags any that point at a ROM no cache knows
  about - usually a deleted file, sometimes a system that hasn't been browsed on the device since
  it changed.
- Warns when the sidecar assigns one game to more than one folder. Only the last such row counts,
  which is what gets loaded and what saving rewrites, and the load report names both the folder that
  was dropped and the one that was kept.
- Warns when `favourite-folders.json` is absent, which means the device is running a stock MainUI
  with no folder support. Everything except folders still works and still applies on the device.
- Warns about system folders that hold ROMs but have no cache database - folders that are empty, or
  hold nothing but an `Imgs/` box-art folder, stay quiet since there is nothing to cache. Also warns
  about caches left in write-ahead mode, where recent changes may still sit in an unreadable
  `-wal` file.
- Only folders matching `^[A-Z0-9]+$` are treated as systems, so `testFC`, `FC_2`, `Imgs` and
  dotfolders are skipped rather than generating false warnings. Whatever was skipped is listed on
  load. This is a compatibility heuristic matching the Onion naming convention, not a rule MainUI
  itself enforces - a custom system folder with an underscore or lowercase letters will be ignored
  here even if the device is happy with it.

### Organizing

- Two-pane explorer: folder tree on the left, contents on the right, as a list or as cover art.
- **Search finds games in every folder**, not just the one you are in. Each hit carries a badge
  showing which folder it lives in; click the badge to jump there. A toolbar button narrows the
  search back to the current folder, and remembers your choice.
- Dragging works the same whether or not a filter is on: the row you drop next to decides both the
  position and the folder, so dropping a result beside one from another folder moves it there.
- **Cover art view** shows each favorite as a tile with its box art, read from the card. Each cover
  sits in an 80x80 frame and is shown whole, never cropped or enlarged, so a wide screenshot and a
  tall boxart both fit the same grid. Folders take a double-width tile. Selection, context menus,
  drag and drop all behave exactly as in the list; arrow keys move by row and column. The toggle is
  the rightmost button on the toolbar.
- Multi-select with click, Ctrl-click and Shift-click.
- **Folders can be selected too.** A plain click still opens one, but Ctrl-click or Shift-click
  selects instead, in the list, the cover art view and the sidebar tree alike. In the sidebar, the
  folder you are currently inside is marked with an amber bar down its left edge; a folder you have
  selected gets a blue outline. They are different things - being somewhere is not the same as
  having picked it - so Ctrl-click the current folder as well if you want it included. Selected folders can
  be moved, deleted or dragged as a group. Folders and favorites are selected separately - picking
  one kind clears the other - so Move and Remove are never ambiguous about what they will act on.
- **Deleting a folder asks what to do with what is inside.** `Delete` removes the folder and the
  favorites in it. The context menu also offers *Delete folder, keep the favorites*, which is the
  older behaviour: the folder goes and its contents move up a level. Both say exactly how many
  favorites and subfolders are involved before you commit, and both are a single undo step. Either
  way the ROM files on the card are untouched.
- Selecting a folder and something inside it and then moving them moves the outer one only, since
  the inner folder travels with it.
- A drop target only lights up if the drag can actually land there, and when it cannot it says why
  while the drag is still in the air: the row turns red and a message names the reason - *"Racing has
  subfolders of its own, and MainUI allows only three levels"*, *"a folder called Bravo is already
  there"*, *"that is inside Shmups"*. This matters more than it sounds, because the three-level limit
  refuses a lot of otherwise reasonable moves, and a target that simply ignores you is
  indistinguishable from a broken one. When a move works for some of a selection but not all, the
  ones that stayed are listed afterwards with their reasons.
- After a move, the folders that could not go stay selected and everything else is deselected. What
  remains highlighted is exactly what did not move, so the next drag carries only that - never a
  leftover from an earlier command you had forgotten was still selected.
- **Full drag and drop in both panes.** Every folder row has three drop zones: the top and bottom
  edges reorder it among its siblings, marked by an orange insertion line, while the middle drops
  it inside, marked in green. Items reorder the same way. Drag onto a breadcrumb, the tree, or the
  up-one-level button to move things out. Hovering a collapsed folder in the tree for a moment
  springs it open so you can reach a nested target in one gesture.
- Right-click menus for items, folders and empty space - move to top/bottom/up/down, move to any
  folder via a submenu of the whole tree, sort the selection, new folder from selection, copy ROM
  path, remove.
- Quick ⤒ / ⤓ buttons on every row, and an up-one-level button pinned to the left of the toolbar. It
  greys out at the root rather than disappearing, so the toolbar never shifts. `Esc` does the same
  thing once there is no menu or selection to dismiss.
- Folder names accept a path: typing `Arcade/Shmups/Cave` builds all three at once, reusing any level
  that already exists. A checkbox in the dialog controls whether you are taken into the new folder or
  left where you are - handy when creating several in a row. The choice sticks until you reload the
  page.
- A rescan button re-reads everything from disk - useful after rebuilding a cache on the device. It
  asks first if you have unsaved changes.
- Create, rename, move and delete folders, with all of OnionOS's rules enforced live: 3-level depth
  cap, 256-folder cap, 255-byte path cap, no `/` or control characters, no sibling name collisions,
  and MainUI's leading-`.`/`>`/space stripping.
- **Split into one folder per system** turns a flat list into a tidy tree in one step.
  Also: flatten to root, delete all empty folders.

### The library

The Library tab lists every ROM on the card, read straight from the cache databases.

- Search the lot, or narrow to one system by clicking its chip in the rail.
- Click a row's star to add or remove that game on its own; double-click the row does the same.
- Select rows with click, Ctrl-click and Shift-click, exactly as in the favorites list, then
  right-click for the batch:
  - **Add to Favorites** - everything selected that isn't one already, into the folder you are
    currently viewing.
  - **Add to folder ▸** - pick any folder from a submenu of the whole tree.
  - **Add to a new folder…** - name it and the games go straight in.
  - **Show in Favorites** - jumps to the existing favorite, selects it and scrolls it into view.
  - **Remove from Favorites**, copy ROM path, filter to this system, select all shown, select none.
- Right-click empty space for list-wide actions, including **Add every shown game**, which turns a
  search like `metal slug` into a batch add.
- **Drag a selection straight into the favorites list** - onto a folder row, a tree node, a
  breadcrumb, the up-one-level button, or between two items to drop them at an exact position. As
  with ordinary drags, the row you drop beside decides the folder, so this behaves the same whether
  or not a search is spanning folders. The
  cursor shows a copy badge rather than a move one, since the library is never altered. Games
  already favorited are skipped rather than duplicated.
- `Ctrl/⌘ A` selects every shown game when the Library tab is open, leaving the favorites list alone.
- New records get their `launch` script from the emulator directory named in the cache's own paths,
  not from the ROM folder name. The two are not always the same - `Roms/PS` is driven by `Emu/PSX` -
  and a launch pointing at the wrong emulator folder simply does not start the game. Where an
  existing favorite already uses that emulator directory, its exact script name is copied, so a
  non-standard launcher is preserved rather than assumed to be `launch.sh`.

### Copy, cut and paste

`Ctrl/⌘ C`, `Ctrl/⌘ X` and `Ctrl/⌘ V` work on the favorites list. Cut rows dim until you paste or
press `Esc`.

Copied favorites go to the real system clipboard as tagged NDJSON, so **you can paste them into
another browser tab** holding a different card - the fast way to carry a curated set from one SD
card to another. Pasted text is validated field by field, and anything malformed is skipped rather
than trusted. Cut is deliberately tab-local, since moving something out of one card and into another
would mean two different files disagreeing about where it lives.

**A game can only be in one folder,** so pasting one that is already a favorite moves it rather than
creating a second copy. This is not a limitation of the editor: the sidecar keys assignments on
`(type, key)`, and the spec is explicit that duplicates are invalid and that the last one wins.
`favourite.json` can never gain a duplicate record this way, and duplicate ROM paths remain a
save-blocking error regardless of how they got there.

### Sorting

- By name, by system, by type, by ROM path, or reverse the current order.
- Ascending or descending.
- Four scopes: this folder, this folder and its subfolders, everything, or the current selection
  only - the selection sort rearranges the selected rows in place, leaving everything else alone.
- **Case-sensitive toggle**, off by default, giving human-friendly case-insensitive ordering.
  Note that this is `Intl.Collator`, not SQLite's `COLLATE NOCASE`: the collator is Unicode-aware,
  locale-dependent, numeric-aware and often accent-insensitive, whereas SQLite's `NOCASE` folds
  ASCII only and compares `Game 10` before `Game 2`. Results can therefore differ from MainUI's own
  *Sort A-Z* for accented characters, punctuation and embedded numbers. This does not affect
  correctness of the saved files, since the editor always writes explicit `order` values.
- Numeric-aware throughout, so `CPS1 → CPS2 → CPS3` and `Final Fight` before `Final Fight 2`.
- All sort settings persist across navigation and re-renders.

### Checking and repairing

**Check and repair** validates both files against the format's rules and offers one-click fixes (18 in all):

| Detects | Fixes |
|---|---|
| Duplicate labels *(blocks saving)* | Renames to `Title (SYSTEM)` |
| Duplicate identities (same type and path) | Drops the extras |
| Two records pointing at the same ROM under different types | Drops the extras |
| Empty labels | Rebuilds from the ROM filename |
| Unknown item types | Sets them to 5 (Game) |
| Illegal characters in folder names | Cleans them |
| Invalid folder ids | Reissues and re-points children |
| Missing parent folders | Moves to root |
| Parent cycles | Breaks them to root |
| Folders deeper than 3 levels | Moves to root |
| Sibling name collisions | Renames |
| Items in folders that don't exist | Moves to root |
| `launch` naming a different emulator folder than the ROM paths | Repoints it at the right one |
| Over-long labels and folder paths | Shortens |
| Sidecar rows with no matching favorite | Drops them |

Three more tools sit under Clean up and Transfer:

- **Find missing box art** looks in each system's `Imgs` folder for a picture named after the ROM and
  fills in the image path of any favorite whose art is missing or dangling. Matching tries the ROM
  filename, its tidied title, and the label. Favorites whose art already loads are skipped, and it
  reports what it could not match and why.
- **Find near-duplicates** groups favorites that look like the same game - the same title under two
  systems, or two dumps of one ROM. These are all valid entries, so nothing is broken; tick the ones
  you do not want, or keep the first of each group.
- **Export / import a `.favset` file** writes the same tagged NDJSON the clipboard uses, so a set can
  be backed up before experimenting, shared, or moved between cards without both tabs open. Imports
  run through the same validator as paste, and never create a duplicate.

Two bulk rename scripts sit alongside them, both with a preview of every change before you commit:

- **Tidy titles** strips trailing bracketed groups - region, revision, language, dump flags - so
  `Metal Slug (USA, Europe) (Rev A)` becomes `Metal Slug`.
- **Prefix every title with its system** rewrites labels as `SYSTEM - Title`, taking the system from
  the ROM path. An existing prefix is replaced rather than stacked, so running it twice is safe.

Both refuse to create a duplicate: where two labels would collide - `Contra (USA)` and
`Contra (Japan)` both wanting to become `Contra` - the first is renamed and the rest are listed as
left alone, because identical labels are what corrupts the file. They also skip anything that would
end up empty or over 127 bytes, and run against the whole list or just the selection.

Saving is **blocked**, not merely discouraged, while any error remains. Warnings are informational
and never block.

### Saving

- Write directly back to the card, or download both files.
- Timestamped backups of both files (`favourite.json.20260725-143012.bak`), written before anything
  is overwritten, plus a refreshed `favourite-folders.json.bak` afterwards. If that last refresh
  fails, the save still counts - both live files are already on the card - and you get a warning
  rather than a false "save failed".
- The two files are written in sequence. If the first succeeds and the second does not, you are told
  exactly that: which file reached the card, why the other failed, and that saving again rewrites
  both. The editor marks itself unsaved so nothing looks finished when it is not, even if the save
  started from a clean state.
- A successful write clears the load-time complaints it has just resolved, so the warning counts
  describe the files now on the card rather than the ones that were read.
- Byte sizes and record counts previewed before you commit.
- `generation` increments once a save completes. In download mode the browser does not report
  whether a file actually reached your disk, so that counts as success - check your downloads
  folder for both files.
- Files are always written UTF-8 without a BOM, LF line endings, one record per line, ending with a
  trailing newline. A missing trailing newline is how the corruption below starts, so this matters.

### Box art previews

Both `favourite.json` and the cache databases store artwork as a device-absolute path such as
`/mnt/SDCARD/Emu/GB/../../Roms/GB/./Imgs/Cave Noire (Japan) (En) (1.0).png`. The editor collapses
that to a path relative to the folder you dropped and reads the file straight off the card.

- **Hover a row** in the favorites list or the library, pause for about half a second, and a card
  appears beside it with the artwork, the game's name and its full ROM path. When there is no
  artwork the same card becomes a plain text tooltip instead, naming the path and why the preview is
  missing. This replaces the browser's own tooltips on those rows, so nothing ever draws on top of a
  preview. It loads asynchronously and is skipped entirely while you are dragging, while a context
  menu is open, or while a dialog is up.
- **Editing a favorite** shows a live thumbnail next to the *Image path* field. Change the path and
  the thumbnail follows, telling you whether the file was found, how big it is, or why it could not
  be shown - missing, or outside the folder you dropped.
- Resolved images are cached with a 240-entry limit and their object URLs revoked on eviction, so
  scrolling a large library does not accumulate memory.
- Nothing is written. Artwork is opened read-only, and a wrong or dangling `imgpath` simply reports
  *no art* rather than being treated as an error.

### Everywhere

- Undo/redo covering every action - drags, menu commands, sorts, repairs, deletions. The history
  holds the last 60 steps.
- Live stats: favorites, folders, library size, per-file byte sizes, orphan count, generation.
- Full UTF-8 support, including CJK and emoji in labels and folder names.

---

## Repairing a corrupted favorites file

MainUI has a long-standing bug ([OnionUI/Onion#61][issue61]): **when two favorites share an
identical label, MainUI rewrites the entire file onto a single line.** Every `}\n{` becomes a bare
`,`, producing one enormous JSON object with repeated keys.

This is nastier than it sounds, because the result is *still valid JSON*. Any ordinary reader parses
it successfully, sees one object, and reports a single favorite - the rest look permanently lost.
They aren't; all the data is still there.

The editor detects this on load and rebuilds the records with two string- and brace-aware scanners,
rather than the string-replace recipe from the issue thread, which would mangle any label containing
the sequence it searches for. A collapsed 51-record file comes back as 51 records with every ROM
path intact.

One consequence: a repeated `"label"` key in `favourite.json`, or a repeated `"kind"` in the
sidecar, is read as a record boundary rather than as a duplicate key, because that is exactly the
shape this corruption produces. Repeated keys anywhere else in a record are reported normally.

It then flags the duplicate labels that caused it, and the repair renames them to
`Title (SYSTEM)` - the fix the Onion maintainers themselves recommend, and rather more useful than
`Title (2)` when you're looking at two games with the same name.

Trigger it yourself, if you want to see it: put `mario.zip` in `FC` and `mario.zip` in `SFC` and
favorite both.

[issue61]: https://github.com/OnionUI/Onion/issues/61

---

## Keyboard and mouse

| | |
|---|---|
| `Ctrl/⌘ Z` · `Ctrl/⌘ Shift Z` | Undo · Redo |
| `Ctrl/⌘ S` | Save |
| `Ctrl/⌘ F` | Focus the filter |
| `Ctrl/⌘ A` | Select everything in view - favorites, or the library when that tab is open |
| `↑` `↓` `Home` `End` `PgUp` `PgDn` | Move through the list; `←` `→` too in cover art view |
| `Shift ↑` `Shift ↓` | Extend the selection |
| `→` on a folder · `Enter` | Open a folder · edit an item |
| Type any letters | Jump to the first entry starting with them |
| `Esc` (nothing selected) | Go up one folder |
| `Ctrl/⌘ click` · `Shift click` on a folder | Select it instead of opening it |
| `Delete` on a folder selection | Delete the folders and the favorites inside them |
| `Alt ↑` · `Alt ↓` | Move selection up · down |
| `Alt Shift ↑` · `Alt Shift ↓` | Move selection to top · bottom |
| `Ctrl/⌘ C` · `Ctrl/⌘ X` | Copy · cut the selected favorites |
| `Ctrl/⌘ V` | Paste into the folder you are viewing |
| `F2` | Edit the selected favorite |
| `Delete` | Remove the selection |
| `Esc` | Close a menu · clear the selection · otherwise go up one folder |
| Double-click | Open a folder · edit an item · add or remove a library game |
| Right-click | Context menu - items, folders, empty space, library rows, library background |
| Drag a row's edge | Reorder among siblings · drag its middle to drop inside |
| Drag from the library | Add the selection to wherever you drop it |

---

## Browser support

| Browser | Reading | Writing back to the card |
|---|---|---|
| Chrome, Edge, Opera 86+ | ✅ | ✅ |
| Firefox | ✅ | ❌ download only |
| Safari | ✅ | ❌ download only |
| Mobile browsers | ❌ | ❌ |

Writing back needs the File System Access API, which only Chromium browsers implement. Everywhere
else the editor falls back to a read-only folder picker and Save produces two downloads for you to
copy over yourself.

**Serve it from `http://localhost` if you can.** The File System Access API requires a
non-opaque secure origin, so the directory picker is unavailable on `file://`. Any static server
works:

```sh
python3 -m http.server 8000
# then open http://localhost:8000/onionos-favorites-editor.html
```

Opening the file directly still works for reading and downloading; you just lose direct write-back.

---

## What it reads and writes

| File | Access | Notes |
|---|---|---|
| `Roms/favourite.json` | read + write | NDJSON, one record per line |
| `Roms/favourite-folders.json` | read + write | NDJSON sidecar: header, folders, item assignments |
| `Roms/<SYSTEM>/<SYSTEM>_cache6.db` | read only | SQLite, table `<SYSTEM>_roms` |
| `Roms/PORTS/Shortcut/Shortcut_cache6.db` | read only | the one nested exception |
| `Roms/<SYSTEM>/Imgs/*` | read only | box art, for previews only |
| `Roms/*.bak` | write | timestamped backups, created before overwriting |

ROM files are never opened. Box art is opened read-only for previews. Nothing outside the two
favorites files and their backups is ever modified.

Format limits enforced as save-blocking errors: 8 MiB per output file, 10,000 items, 256 folders,
3 folder levels, 127-byte labels and folder names, 511-byte `launch`, 1023-byte paths, 255-byte
folder paths, 1182-byte sidecar keys, item types 3, 5, 17 and 24, and a valid schema-1 sidecar
header. A card with more than 1,000 favorites raises a warning rather than an error: it saves
fine, but MainUI rebuilds the whole list every time the favorites screen opens, so the device gets
noticeably slow past roughly that many. Folders do not help - it is the record count that costs.

---

## How it works

A few notes for anyone reading the source.

**No WebAssembly, no SQLite library.** Reading a `.db` file usually means shipping ~1 MB of
`sql.js` WASM, which can't be inlined into a single portable HTML file. Instead there's a ~60-line
read-only SQLite b-tree walker: file header, `sqlite_master`, root page, leaf and interior page
traversal, overflow-page reassembly, and full serial-type decoding. It also detects write-ahead
mode and warns that a `-wal` file may hold rows it can't see. It is read-only and bounded, but it
is not SQLite and is not hardened against a deliberately malicious database file; the assumption is
that these caches come from your own device.

**Paths are normalized for comparison only, never rewritten.** The cache stores
`/Emu/GB/../../Roms/GB/./game.gb` while `favourite.json` stores the same file without the `./`.
Both are collapsed to a canonical form purely to match them up; whatever is on disk is preserved
byte-for-byte on save.

**Identity follows the format spec:** a record is keyed by its `rompath` when it has one, and by
`type|launch|label` when it doesn't. Sidecar rows key against the same value, so renaming a label
never orphans a folder assignment.

**No network access, enforced.** The app makes zero `fetch`/XHR/WebSocket calls, and a
`Content-Security-Policy` meta tag sets `connect-src 'none'` so the browser guarantees it rather
than you having to take our word for it. `default-src 'none'` and `form-action 'none'` back it up,
and `img-src` allows only `data:` and `blob:` - the box-art previews are local object URLs, not
network requests.

---

## Limitations

- Folders require a MainUI patched for favorites-folder support. See
  [stock vs. patched](#important-stock-vs-patched-mainui).
- Desktop browsers only. No mobile browser offers a usable folder picker.
- Unparseable lines that can't be recovered are dropped rather than preserved. The load report names
  every one of them, so back up first if a malformed line matters to you.
- A `-wal` file left by an unclean shutdown can't be read. Shut the device down properly for an
  exact picture of the library.
- Reading a card with tens of thousands of ROMs takes a few seconds, since every cache database is
  parsed up front.
- Known JSON fields are coerced to their expected type rather than rejected, so `"type": "5"` loads
  as `5` without being reported. Records that fail to parse at all are reported and dropped, but a
  malformed line does not by itself block saving.
- Writing to the card is best effort with backups, not an atomic transaction. The two files are
  written in sequence, so an interruption between them - a pulled card, a closed tab - can leave
  membership and folder assignments from different generations. The timestamped backups written
  immediately beforehand are the recovery path.
- The editor does not fall back to `favourite-folders.json.bak` when the primary sidecar is
  damaged, though MainUI does. It writes that backup but never reads it.
- When a sidecar has an invalid header, the editor still loads the folder and assignment records it
  contains and offers to write a clean header over them. MainUI faced with the same file may have
  rejected it and used `favourite-folders.json.bak`, or shown a flat root - so the hierarchy you see
  here can be one the device was not actually using. The load dialog says so at the time. Check the
  `.bak` beside it yourself if the folders look unfamiliar.

---

## Changelog

### 1.2 - 2026-08-17

- **Multiple folders can be selected.** Ctrl-click or Shift-click a folder in the list, the cover 
  art view or the sidebar instead of opening it, then move, delete or drag the selection as a group. 
  In the sidebar the folder you are inside is marked with an amber bar and a selected folder with a 
  blue outline, so the two are never confused.
- **Deleting a folder asks what to do with its contents.** `Delete` removes the folder and the
  favorites inside it; the context menu also offers the older behaviour of keeping them and moving
  them up a level.
- **Drop targets say what they will do, and why they will not.** Both the green drop-inside area and
  the orange insertion line refuse a drag they cannot take, and name the reason while the drag is
  still in the air - three-level limit, a name already taken at the destination, an over-long path,
  or a folder being dropped inside itself. When a move works for part of a selection, the folders
  that stayed are listed with their reasons and remain selected.
- Assorted robustness: every recursive walk over the folder tree is now depth- and cycle-guarded,
  and a batch move that is rejected leaves the model exactly as it was.

### 1.1 - 2026-08-15

- **Cover art view.** A grid of tiles showing each favorite's box art, with the same selection,
  context menus, drag and drop as the list. Arrow keys move by row and column.
- **Search finds games in every folder**, not just the one you are in, with a badge on each hit
  showing where it lives and a toolbar button to narrow the search back to the current folder.
- **Full keyboard navigation**: arrows, `Home`/`End`, `PgUp`/`PgDn`, `Shift`+arrow to extend the
  selection, `Enter` to open or edit, and type-ahead.
- **Find missing box art** fills in the image path of any favorite whose art is missing or dangling,
  matching against each system's `Imgs` folder.
- **Find near-duplicates** groups favorites that look like the same game under two systems, or two
  dumps of one ROM.
- **Export and import a `.favset` file**, so a set can be backed up, shared, or moved between cards.
- **Deselect all** sits beside Select all. The selection buttons are always present and disable
  themselves, so the toolbar keeps its shape instead of shifting as you select.
- Bugfix: Drop targets that would change nothing - the folder you are already in, a folder's current parent -
  no longer light up.
- Bugfix: Dragging a multiple selection dims every row being moved, not just the one under the pointer.

### 1.0 - 2026-08-14

Initial release.

- Drag-and-drop reading of the `Roms` folder, both favorites files and every `*_cache6.db`.
- Folder tree with drag-and-drop reordering in both panes, spring-loaded folders, context menus and
  full rule enforcement.
- Library browser with search, multi-select, batch add and drag-and-drop into any folder.
- Box art previews: hover cards in both lists, and a live thumbnail in the edit dialog.
- Sorting with scope, direction and case-sensitivity controls.
- Check and repair with automatic fixes; saving blocked while errors remain, including oversized
  output, over-long labels and an invalid sidecar header.
- Recovery from the MainUI duplicate-label file corruption ([#61][issue61]).
- Copy, cut and paste with keyboard shortcuts, including pasting between browser tabs.
- Undo/redo, live statistics, rescan, and orphan detection against the caches.
- Save to the card with timestamped backups, or download both files.
- Optional write-through of display order into `favourite.json` for stock MainUI.

---

## License

The source code and its documentation are licensed under the GNU General Public License v3.0
only (`GPL-3.0-only`). See [`LICENSE`](./LICENSE).

Copyright (C) 2026 robcodedev

OnionOS, MainUI, Miyoo firmware, and related trademarks and binaries belong to their respective
owners. This project is independent and is not affiliated with or endorsed by OnionUI or Miyoo.
