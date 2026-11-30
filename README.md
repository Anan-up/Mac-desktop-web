[English](README.md) | [简体中文](README_Simplified_Chinese.md) | [繁體中文](README_Classical_Chinese.md)

# macOS · Web Desktop

A **macOS Sonoma–style web desktop** written in pure HTML / CSS / JavaScript. One single file, no build step, no framework, no network needed (icons load locally) — just double-click `index.html` and it runs.

> Goal: recreate as much of macOS's look and feel as possible inside a browser — **the original system icons**, frosted glass, Dock lens magnification, eight-way window resizing, menu bar dropdowns, Spotlight, Control Center, **right-click context menus everywhere**, **desktop icons you can drag, marquee-select and right-click**, a **login / lock screen with a password field**, and **33 apps that genuinely work**.

![project-screenshot](project_screenshot.png)
---

## Quick Start

**Option 1: Open it directly**

Unzip, then double-click `index.html`. (Keep `index.html` and `assets/` in their relative positions, or the icons will fail to load.)

**Option 2: Local server (recommended)**

```bash
cd mac-desktop
python3 -m http.server 8000
# then visit http://localhost:8000
```

**Option 3: Deploy to a website**

Upload the whole directory to your site root and visit `/index.html`. Purely static — no backend required.

---

## Login Screen

Opening the page first runs a "boot → login" sequence; you must unlock before reaching the desktop, just like a real machine.

| Element | Description |
|------|------|
| **Time & date** | Large, thin-weight time at the top with the date above it; **refreshes every second against the system clock**, tabular figures so nothing jitters |
| **User avatar** | Circular default avatar (light grey field + white figure, pure SVG) plus the username "User" |
| **Password field** | Translucent input with the placeholder "Enter Password" and a circular arrow button on the right; **press Enter or click the arrow to unlock**; submitting an empty password **shakes and warns**; `Esc` clears it |
| **Hint line** | "Touch ID or Enter Password" below the field, turning red on error |
| **Bottom buttons** | "Restart…" blacks out with a spinner, then reloads; "Shut Down…" blacks out, click the screen to power back on |
| **Background** | The instant you lock, the wallpaper is blurred 46px and dimmed, and **the menu bar, Dock, windows and desktop icons fade out together**; unlocking reverses it, with previously open windows still there |
| **How to get there** | Automatic on boot; at any time via the 🍎 menu ("Lock Screen / Sleep / Log Out") or `⌃⌘Q` |
| **While locked** | Global shortcuts (`⌘Space`, `F4`, etc.) are blocked; clicking empty space focuses the password field |

---

## The Desktop System

### Menu Bar

| Item | Description |
|------|------|
| 🍎 menu | About This Mac / System Settings / Sleep (lock) / Restart / Shut Down |
| App menu | **Every app gets its own menu set**, with labels switching to the current app; **clicking the app name** opens "About / Preferences / Services / Hide / Quit" |
| Dropdowns | Genuinely clickable: New Window, Open, Close Window, Get Info…, with `⌘N` / `⌘W` shortcuts shown on the right, disabled items greyed out, and horizontal mouse movement sliding between menus |
| Status area | Input method (**click "拼" / "A" to switch**), Bluetooth / battery / Wi-Fi (**each with its own status menu**, toggleable and linking into settings), the Spotlight magnifier (click or `⌘Space`), Control Center, and a live clock (click to open Notification Center) |

### Desktop Icons

Anything in Finder's "Desktop" location appears on the right side of the desktop, tiling from the top-right corner downward, like the real thing.

| Capability | Description |
|------|------|
| **Arrangement** | Fills downward from the top right; when it exceeds screen height it wraps into a new column on the left |
| **Click / ⇧-click** | Single- or multi-select; selected filenames turn white on blue, with a translucent highlight behind the icon |
| **Marquee select** | Press and drag on empty desktop space; icons inside the rectangle highlight **in real time** |
| **Drag to position** | Drop anywhere and it snaps within the screen; coordinates are written to `localStorage` and persist across reloads |
| **Multi-drag** | Drags every selected icon at once, preserving relative positions |
| **Double-click** | Folder → opens Finder **straight into** that folder; file → opens with the matching app |
| **Right-click** | Open, Open With ▸, Get Info, Rename (inline field), Copy, Make Alias, Compress, Move to Trash, Arrange By ▸ |

> Creating / renaming / deleting / compressing from desktop icons **syncs both ways** with Finder windows, and vice versa.

### Desktop Widgets

| Widget | Trigger | Contents |
|------|----------|------|
| **Spotlight** | `⌘Space` / the magnifier in the menu bar | Global app search supporting **Chinese, English keys and pinyin initials** (e.g. `yj` → Mail); ↑↓ to select, Enter to open, Esc to close |
| **Launchpad** | The leftmost Dock icon | Full-screen grid with **33 apps** (82px icons, 7 columns, last row auto-centred); while open, the **wallpaper gets a depth-of-field blur and dim, and windows and desktop icons disappear entirely**; the top search box accepts Chinese / English / pinyin |
| **Control Center** | The Control Center icon in the menu bar | Wi-Fi / Bluetooth / AirDrop toggles, Focus / Stage Manager / Dark Mode, and **draggable brightness and volume sliders** (capsule track + circular knob) |
| **Notification Center** | The clock in the menu bar | Large clock, weather (with icon), today's calendar events, plus Mail and Messages notification cards |
| **Wallpaper switching** | Desktop right-click → Change Desktop Background | Cycles through 5 gradient wallpapers; the choice is saved locally |
| **Desktop right-click** | Right-click empty desktop space | New Folder (it really shows up in Finder) / Change Wallpaper / Launchpad / Spotlight / System Settings / About This Mac |
| **Login / lock** | Automatic on boot; 🍎 menu / `⌃⌘Q` | Blurred wallpaper + large clock + avatar + password field, any password unlocks; shut down to a black screen (click to power back on) |

### Context Menus

Every right-click on the site is driven by one shared menu kernel: frosted background, rounded corners, drop shadow, icon column, right-aligned shortcuts, group headings, **checkable items**, **destructive items in red**, **multi-level submenus** (auto-flipping at screen edges), automatic avoidance when off-screen, and **↑ ↓ to select + Enter to run + Esc to cancel**.

| Right-click target | Menu contents |
|----------|----------|
| **Empty desktop** | New Folder / Change Desktop Background / Launchpad / Spotlight / System Settings / About This Mac |
| **Finder · file** | Open, Open With ▸ (Preview / TextEdit / Photos), Get Info, Rename (**inline field**), Copy, Move to Trash |
| **Finder · blank area** | New Folder, Get Info, View as Icons / List, Sort By ▸, Change Wallpaper |
| **Finder · title bar** | Tile Window to Left / Right of Screen, Zoom / Restore, Minimize, Bring to Front, Cycle Through Windows, Close |
| **Finder · back / forward** | The `‹` `›` toolbar buttons really work, pairing with double-clicking folders to descend a level |
| **Dock · app** | Show Main Window / Open, Keep in Dock, Open at Login (checkable), Close, Quit |
| **Dock · base** | Dock Settings, Show Recent Applications, Open Launchpad |
| **Menu bar · clock** | Today's date, Show Notification Center, Date & Time Settings, 24-Hour Time, Show Date |
| **Mail · list row** | Reply, Forward, Mark as Read / Unread, Flag, Copy Subject, Move to Junk |
| **Messages · conversation** | Open Conversation, Mark as Read, Pin Conversation, Delete Conversation |
| **Music · song** | Play, Play Next, Add to Library, Add to Playlist ▸, Get Info, Remove from Library |
| **Photos · thumbnail** | Open, **Set as Desktop Wallpaper**, Export, Duplicate, Favorite (yellow frame), Get Info, Move to Trash |
| **Calendar · event** | Open Event, Edit, Change Color ▸ (5 colors, instant), Duplicate to Next Slot, Delete Event |
| **Reminders · item** | Mark as Completed / Incomplete, Priority ▸, Remind Me, Delete |
| **Notes · sidebar** | Show Note, New Note |
| **Terminal · content area** | Copy, Paste, Select All, Clear Screen, Reset Terminal, Get Info |
| **Preview · thumbnail** | Show This Page, Rotate Left, Export as PDF, Copy Page, Get Info |
| **Safari · bookmark** | Open in New Tab, Copy Link, Delete Bookmark |
| **Safari · page** | Reload, Back, Forward, Save As |
| **Calendar · timeline** | New Event, Get Info, Show in 24-Hour Time, Show Weekends, Refresh Calendars |
| **App Store · app card** | Get (progress → Open), View Details, Share, Copy Name |
| **System Settings · row** | Restore Defaults, Look Up in Help, Show All Settings |
| **Input / textarea** | Undo, Redo, Cut, Copy, Paste, Select All (real clipboard operations) |

> Every "Move to Trash / Delete / Rename / Change Color / New" **actually mutates data and repaints the UI** — no dummy actions; results are reported through a capsule toast at the bottom.

### Windows and the Dock

| Feature | Description |
|------|------|
| **Dock lens magnification** | Hovering magnifies the icon and **pushes its neighbours aside** (non-linear displacement compensation) — not a plain scale-up |
| **Dock auto-hide** | Hidden by default; moving the pointer to the **bottom screen edge slides it out immediately**, and leaving **hides it at once** (no delay). Toggleable in System Settings or the context menu |
| **Window dragging** | Drag by the title bar, constrained to the viewport |
| **Eight-way resizing** | Four edges plus four corners — 8 drag handles in total; resizing is disabled once maximised |
| **Traffic lights** | Hovering red / yellow / green shows × / − / ＋; double-clicking the title bar maximises / restores; inactive windows grey their lights out |
| **Minimize "genie"** | Computes the offset between the window and its Dock icon and animates it being "sucked in"; click the Dock icon to restore |
| **Stacking and shadows** | Click to raise; layered shadows (0.5px stroke + near + mid + far diffusion) |
| **Dark mode** | A System Settings toggle with full coverage of the menu bar / windows / all apps / Spotlight / Control Center / Notification Center; the preference is saved locally |

---

## App Features (all genuinely clickable)

> **Every app's left-hand list is interactive**, and it **really swaps the content** rather than just moving a highlight: Finder's 7 locations (Trash included), Mail's 7 mailboxes, Photos' 5 categories, Music's 4 views, App Store's 9 categories, System Settings' 5 panes, Podcasts' 5 views, TV's 4 tabs, Books' 6 shelves, News' 4 channels, Console's 5 sources, Keychain Access' 3+3 filters, Font Book's 2 groups, Dictionary's 3 dictionaries + 5 history entries, Script Editor's 4 scripts, Stickies' 4 notes. The Dock ships with 18 icons + a separator + the Trash.

| App | What works |
|------|----------|
| **Finder** | Sidebar switches between "Desktop / Documents / Downloads / Music / Pictures" and **Locations → Macintosh HD / Home / Trash** (clicking the Dock's Trash jumps straight here too, and it can be emptied by right-click); **grid and list views**; live search filtering; **double-click a folder to descend a level**, with `‹` `›` back and forward and the path name tracking the level; the status bar shows item count and free space; each file type gets its own icon (folder / PDF / image / spreadsheet / document / movie / plain text); right-click to open / rename / move to Trash / view the **Get Info panel** (large icon, kind and size, location, created and modified dates, extension, sharing and permissions) |
| **Safari** | A left **sidebar** (4 bookmarks + 3 reading-list items, each really navigating, collapsible); address bar navigation on Enter, forward / back / reload (buttons grey out when unavailable), share; the start page shows 8 **real brand icons** (Apple, Google, GitHub, Zhihu, Bilibili, Wikipedia, Hacker News, Xiaohongshu) that **open actual site pages** rather than being dead buttons; nine built-in pages (apple / google / github / zhihu / bilibili / wikipedia / xiaohongshu / HN / example), with unknown URLs landing on a "Cannot Open the Page" screen |
| **Mail** | **Three-column layout**: a 7-mailbox sidebar that **really filters** (Inbox 4 / VIP 1 / Flagged 1 / Sent 2 / Drafts 2 / Junk 1 / Trash 1, counts live) + list + reading pane; switching mailboxes redraws the whole list and shows an empty state when there's no mail; three-line rows with unread blue dots and orange flag dots, with live search at top right; the toolbar can collapse the sidebar and **delete / reply to / forward the current message** |
| **Messages** | Conversation list (colored avatars / names / **timestamps** / **unread blue dots** / last message); click to switch chats; bubbles **auto-group with spacing by sender** and carry date separators, with the tail notch only on the last bubble of each group; press Enter or click ↑ to send, and the conversation preview updates in sync |
| **Maps** | A **hand-drawn vector basemap**: highways (dark yellow), arterials (white with casing), side streets, rivers, bays, parks, city labels; a left **sidebar** (4 favourite places + 3 recents — click one and the pin flies over, the card syncs, and the list is searchable; the toolbar button collapses it); Enter in the search box recenters and updates the card; ＋/− zoom the basemap |
| **Photos** | 12 SVG landscape illustrations + **5 category views**: All Photos (grid) / Featured (large) / Memories (16:10 cards) / People (circular avatars) / Albums (cover cards) / Recently Deleted (desaturated); **clicking opens a full-screen viewer** with `←` `→` paging and `Esc` to close; search filters by date; the sidebar collapses |
| **FaceTime** | A left **Recents** list (incoming / outgoing / missed — clicking one really "calls" and shows it connected); the avatar carries **pulsing ripples** during a call; microphone / camera / screen sharing toggle (red = off); hanging up shows the duration and "Call Again" |
| **Calendar** | **Follows the system clock exactly** (`new Date()`): the week view runs Monday to Sunday for the current week, the day view shows today, and the month view shows the real day count and first-day offset with today circled in red; **the left calendar list is checkable** (Personal / Work / Family / Birthdays / Holidays — unchecking one immediately removes its colored events from the grid); day / week / month views switch, `‹` `›` page through, and "Today" returns to the current week in one click |
| **Notes** | A **two-line sidebar list** (title + date + snippet) with 5 switchable notes, and "Old Draft" inside **Recently Deleted** also opens; selection gets a pale yellow highlight; large title + timestamp; **checklists are tickable** (blue check + strikethrough); the body is directly editable; the "＋" at top right **really creates a new note** and inserts it into the sidebar |
| **Reminders** | Sidebar switches lists; a circular button ticks items off; × deletes; the bottom field adds on Enter |
| **Music** | **Four sidebar views**: Songs (four columns: # / Title / Artist / Album / Time), Artists (avatar + song count, click to play), Albums (5 cover cards), Radio (4 stations); cover + title + artist; ⏮ / ⏸▶ / ⏭ controls; a **draggable progress bar** (advances during playback, click to seek, auto-advances at the end); the current track is highlighted |
| **App Store** | **Every sidebar category has real content**: Discover (10 apps), Arcade, Create / Work / Games / Develop (filtered by category), Categories (drillable), Updates (3 pending — click "Update" for a progress bar), Purchased, Redeem Gift Card (enter a code); the 10 apps each have a **hand-drawn icon** (Xcode hammer, Keynote lectern, Pixelmator brush, Things checkmark, Final Cut play key, Logic waveform, Pages document, Numbers spreadsheet); "Get" → "Installing…" → "Open" |
| **System Settings** | Two-column layout with 6 panes: Wi-Fi (toggle + known networks), Bluetooth (device battery), Appearance (dark mode), Desktop & Dock (auto-hide), Sound (volume slider), General (storage and date); toggles and sliders take effect instantly |
| **About This Mac** | Vertically centred layout: a **MacBook Pro official product shot** at the top (`assets/macbook.png`, a 660px transparent PNG, not hand-drawn), the `macOS Sonoma` version below it, then chip / memory / serial number in two aligned columns; "More Info…" expands startup disk, display, storage and graphics in place; the window is 320px wide to match the real proportions, and of the three lights only Close is enabled (Minimize / Full Screen are honestly greyed), while dragging and resizing work normally |
| **Terminal** | A real zsh prompt `user@macbook ~ %`; a `Last login` welcome line; commands: `help` `ls` `cd` `pwd` `open` `apps` `date` `whoami` `uname` `echo` `neofetch` `clear`; **`open safari` genuinely launches the app**; ↑↓ walk through command history |
| **Calculator** | Mac-style dark circular keys with a capsule 0 key; the display **shrinks long numbers automatically** (never clipped) with thousands separators and the expression shown above; **keyboard support** (digits, `+ - * /`, `Enter` `=` , `Esc` to clear, `Backspace` to delete, with keys flashing as you type); AC / C switch by state, ± / %, division by zero shows "Error"; the window shrinks to a 186×300 minimum and **green never goes full screen** (matching the real thing), while buttons never distort when stretched |
| **TextEdit** | The body is **genuinely editable**; selecting text and pressing B / i / U applies bold, italic, underline; the body / heading styles switch font sizes |
| **Preview** | 4 pages of **real typeset documents**: cover (badge + big title + subtitle + footer), overview (paragraphs + bullets), chart (SVG bar chart), table (version history); the left thumbnails render the same content, and clicking or **scrolling the wheel** pages through |
| **Podcasts** | 5 sidebar views, **each with content**: Browse (editor's picks + top episodes), Recently Updated (8 entries sorted by time, unplayed ones with blue dots), Saved (3), Downloaded (3 with file sizes and ✓), Subscribed Shows (5 wide cards). Clicking an episode **really starts playback**, and the bottom player's cover / title / progress advance every second with a **clickable progress bar** that seeks, looping at the end; the current episode highlights in the list |
| **TV** | Dark interface, 4 tabs with **different content each**: Watch Now (hero + continue-watching progress bars + recommendation grid), Apple TV+ (all originals), Library (purchased / downloaded lists with episode counts and file sizes), Search (field + trending terms + live filtering). Each of the 10 shows has its **own synopsis and episode count**; clicking a poster opens a detail card and "Play" shows a notice; the window title bar darkens in sync |
| **Books** | 6 sidebar categories that **truly filter**: All 8 / Reading 3 (with a **blue progress bar and read percentage** under each cover) / Want to Read 2 / Finished 3 / Design 5 / Technology 3, with titles and subtitles syncing on switch; clicking opens a **reader** — paper background, chapter numbers, body paragraphs, and a way back to the shelf |
| **Stocks** | 8 tickers (symbol, name, price, colored change block, **sparkline**); a large price on the right with an **SVG line chart** (gradient fill, three gridlines, end-point dot); 1D / 1W / 1M / 3M / 1Y switch re-samples the data; prices **tick every 3 seconds** |
| **News** | 4 sidebar channels whose **filtering really applies**: Today 6 / Technology 3 / Design 3 / Saved 2 (cards carry a "Saved" tag); returning to the list preserves the current channel; clicking a card opens the **article page** (source, 24px headline, timestamp, multiple body paragraphs, back) |
| **Voice Memos** | 4 recordings, switchable; a central **96-bar waveform** whose bars turn red one by one with playback progress, and **clicking anywhere on the waveform seeks**; play / pause, record (timer and waveform grow live, click again to stop), and **rewind** |
| **Dictionary** | A left "Dictionaries" group of 3 dictionaries plus 5 "Recent" entries that **look up on click**; the search box searches Chinese and English entries live (27px headword, monospaced phonetics, numbered senses with hanging indents, example sentences with a rule), and the source line follows the selected dictionary |
| **Font Book** | "All Fonts 9 / Favorites 3" **switches**, with the top-right count syncing; all 9 families render in their **actual typefaces**; a four-line preview with a **14–64 size slider driving it in real time** |
| **Disk Utility** | 3 disks, internal and external; a **segmented capacity bar with a legend** (System / Applications / Documents / Other / Free); 7 disk attributes (format, capacity, S.M.A.R.T., connection, model); "First Aid" runs a progress bar and prints check results |
| **Script Editor** | **4 sample scripts** on the left load into the editor (app list / Fibonacci / corner radius / greeting), the title following the filename; a monospaced code area with **line numbers kept in scroll sync**; "Run" uses `new Function` to **actually execute JavaScript**, with `console.log` output going to the results pane and exceptions shown as red error lines |
| **Stickies** | **4 sticky notes** switch on the left (titles sync to the first line) and "New Note" adds one; the body is **directly editable and saved back into the list**; 5 color dots at the bottom switch the paper color, with the current one outlined |
| **Time Machine** | A deep-space background with **random stars**; 6 snapshots stay **in sync both ways with the timeline slider** at the bottom; the file list uses the original folder icons, and **selecting a file shows it at the bottom**; "Back Up Now" has an in-progress state |
| **System Information** | A **MacBook product banner** across the top; four sections — Hardware / Software / Network / Storage — each with 8–10 real fields (model, chip, core count, serial number, UUID, GPU, display, macOS version, IP, DNS, capacity breakdown…); "About This Mac → System Information…" jumps straight here |
| **Console** | A dark log stream (monospaced, process names in blue, values in yellow); 5 log sources on the left plus device information **each with their own log template**, refilling and retitling on switch; afterwards **one line is appended every 1.4 seconds** with auto-follow scrolling (capped at 260 lines); pause / resume / clear; the timer stops automatically when the window closes |
| **Keychain Access** | 3 keychains (login 6 / iCloud 3 / System 6) and 3 categories (passwords 9 / certificates 2 / keys 2) **cross-filter**, with "N items · current scope" above the table and a hint for empty categories; three-column table rows highlight when selected |
| **Automator** | 15 actions in 4 library categories on the left, and **clicking one really appends it to the workflow**; **clicking a step card selects it and expands the parameter panel** (position / sort / rename rules and so on are editable, and "Apply" commits them); hovering a step reveals **✕ to remove**, with numbering re-flowing automatically; "Run" highlights each step in turn and finishes with "Completed · N actions" based on the actual steps |

---

## Icons and Assets

**Wherever real assets exist, nothing is hand-drawn.** Priority: your icon pack → original system bitmaps → built-in vector fallback.

| Purpose | Source | Implementation |
|------|------|------|
| **33 app icons** | The `Icons.zip` / `Icons1–4` you uploaded: a script parses the `.icns` containers directly (`ic10` / `ic14` / `ic09`…, taking the largest bitmap, including the JPEG-2000-encoded Keynote / Pages / Numbers), 1024px sources | `assets/icons/<key>.png`, loaded uniformly through `iconEl()`; when a file is missing it falls back to a built-in SVG, so no broken images appear |
| **Calendar icon** | `calendar.png` from the same icon set | The original's fixed "JUL 17" is erased and **the live system month and day** are overlaid (`calendar-blank.png` + SVG text) — original texture, but following the system date |
| **Folder icon** | Apple's original `GenericFolderIcon.BigSur` (512px, from the folderify project) | Replaces the desktop, Finder icon view and Finder list view |
| **MacBook for About This Mac** | Apple's official product image (front-facing MacBook Pro, colorful wallpaper, transparent PNG, cropped to content bounds) | `assets/macbook.png`, centred with `max-width/height:100%`, sized 246×164 |
| **Trash** | The icon pack has no Trash bitmap | Redrawn as a vector in the Big Sur glass idiom (translucent bin, elliptical rim, vertical inner ribs, bottom shadow); an `SVG_ONLY` allowlist avoids pointless requests. If you can supply a `trash.png` (512px) in `assets/icons/`, it swaps to the original automatically — no code change needed |
| **Document icons** (PDF / image / text / ZIP…) | The system generates these per file type; there is no standalone bitmap | Built-in SVG: white page + folded corner + type label, with a soft shadow beneath |
| **Menu bar / sidebar symbols** | macOS itself uses SF Symbols, which are vector | Built-in outline SVGs, following the same visual logic as the real thing |

> Preview screenshots from the earlier versions were rendered in a temporary directory, so the relative `assets/` paths broke and every image fell back to the built-in SVG — which looked "hand-drawn". The screenshot script now renders inside the project directory, so `preview.png`, `login-screen.png` and `about-window.png` all show the real icons loaded.

## Directory Structure

```
mac-desktop/
├── index.html                  # The whole desktop + apps + interactions (single file)
├── README.md                   # This document
├── preview.png                 # Four-panel preview (login / desktop / Launchpad / dark TV)
├── login-screen.png            # Login screen screenshot
├── about-window.png            # About This Mac screenshot
└── assets/
    ├── extract-macos-icons.sh  # (Optional) Export the original icons from a local macOS
    ├── macbook.png             # MacBook product image used by About This Mac / System Information
    └── icons/
        ├── README.md           # Icon status and naming cross-reference
        ├── finder.png             # Finder
        ├── launchpad.png          # Launchpad
        ├── safari.png             # Safari
        ├── mail.png               # Mail
        ├── messages.png           # Messages
        ├── maps.png               # Maps
        ├── photos.png             # Photos
        ├── facetime.png           # FaceTime
        ├── calendar.png           # Calendar (original plate)
        ├── calendar-blank.png     # Calendar plate (date erased)
        ├── notes.png              # Notes
        ├── reminders.png          # Reminders
        ├── music.png              # Music
        ├── podcasts.png           # Podcasts
        ├── tv.png                 # TV
        ├── books.png              # Books
        ├── stocks.png             # Stocks
        ├── news.png               # News
        ├── voicememos.png         # Voice Memos
        ├── dictionary.png         # Dictionary
        ├── fontbook.png           # Font Book
        ├── diskutility.png        # Disk Utility
        ├── script_editor.png      # Script Editor
        ├── stickies.png           # Stickies
        ├── timemachine.png        # Time Machine
        ├── sysinfo.png            # System Information
        ├── console.png            # Console
        ├── keychain.png           # Keychain Access
        ├── automator.png          # Automator
        ├── appstore.png           # App Store
        ├── settings.png           # System Settings
        ├── terminal.png           # Terminal
        ├── calculator.png         # Calculator
        ├── textedit.png           # TextEdit
        ├── preview.png            # Preview
        └── folder.png             # Folder
```

> **Trash**: the source assets don't include this icon, so a **metal mesh bin** is drawn in built-in SVG (no base plate, close to the real macOS Trash). If you want a bitmap, run `assets/extract-macos-icons.sh`, export `trash.png` into `assets/icons/`, and it replaces itself automatically.

---

## Customization

**Changing the wallpaper**: name an image `wallpaper.jpg`, drop it in `assets/`, then open `index.html?wall=1` and it overrides the default gradient wallpaper (the file isn't read by default, so the console stays free of pointless 404s). You can also just edit the CSS gradient on `#wall`.

**Changing icons**: put same-named PNGs (512×512 recommended — content filling the canvas looks best) into `assets/icons/` per the table above and refresh; missing icons fall back to built-in SVG, never blank.

**Exporting the original icons (optional)**: on macOS, run

```bash
bash assets/extract-macos-icons.sh
```

The script calls the built-in `sips` to extract `.icns` from `/System/Applications/*.app`, converts them to PNG, and writes them into `assets/icons/`.

**Adding an app**: add an entry (`name / icon / title / body`) to the `APPS` object in `index.html`, then hook up its interaction function in `WIRES`; if you want pinyin search in Launchpad / Spotlight, add an alias in `APP_PY`.

---

## Compatibility

- The latest **Chrome / Edge / Safari** is recommended (`backdrop-filter` support is required for the frosted glass)
- Single file, zero dependencies — no Node, no build step; works offline
- Desktop resolutions recommended; on narrow screens windows can scroll horizontally
- Shortcuts the browser reserves for itself (`⌘W` to close a tab, `⌘Q` to quit the browser, `⌘,` for browser settings) cannot be intercepted by a page, so the labels in menus are for reference only; the shortcuts the page does support are `⌘Space` (Spotlight), `⌘M` (minimize), `⌃⌘Q` (lock), `Esc` (dismiss overlay), `F4` (Launchpad)
- Each app has its own **minimum window size** (e.g. Messages 620×420, Calendar 640×430, Font Book 600×400, Dictionary 540×380), so dragging to the limit never clips the right-hand controls
- Input in search fields, the address bar and elsewhere is HTML-escaped before display, so typing something like `<img onerror=...>` just shows up as text

---

## Notes and Disclaimer

- This project is a **front-end technology demo**, not a real operating system, and it does not read or write your real files.
- Apple, macOS, Finder, Safari, App Store and other names and icons are trademarks / copyrighted assets of Apple Inc. The icons in `assets/icons/` come from public macOS icon resources and are intended **for learning and personal demonstration only** — do not use them for commercial distribution.
- For use in a real product, please replace them with properly licensed icons and assets of your own.

---
## License

[MIT](LICENSE)
