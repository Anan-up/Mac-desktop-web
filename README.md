<p align="center">
  <img width="100%" src="https://repository-images.githubusercontent.com/1346039404/3ab75a9c-71ba-4042-acee-bf14f5319c11" alt="macOS Web Desktop · Anan Island pixel art">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Built%20with-HTML-32699a?style=flat-square&amp;labelColor=1e3553" alt="Built with · HTML">
  <img src="https://img.shields.io/badge/Apps-33-137768?style=flat-square&amp;labelColor=1e3553" alt="Apps · 33">
</p>

<p align="center">
  <strong><a href="#user-content-guide">Guide</a> · <a href="index.html">Source</a> · <a href="LICENSE">License</a> · <a href="https://github.com/Anan-up#user-content-01-studio">Anan Island</a></strong><br>
  <sub>English · <a href="README_Simplified_Chinese.md">Simplified Chinese</a> · <a href="README_Classical_Chinese.md">Traditional Chinese</a></sub>
</p>

> **Design note** · The Dock follows the way you move through it. On a desktop, icons grow under the pointer. On a phone, a sideways swipe brings more apps into reach.

<a name="guide"></a>

# macOS · Web Desktop

A **macOS Sonoma–style desktop** built with HTML, CSS and JavaScript. Open `index.html` and select **进入桌面** or press **Enter**. The interface is in Simplified Chinese. The icons and wallpaper load locally, so you can use it offline.

Explore **33 interactive apps** in Launchpad, find a simulated file with Spotlight or arrange windows side by side. The desktop includes a magnifying Dock, a menu bar, Control Center, context menus and draggable icons you can select in groups.

![Finder window, desktop icons and Dock against a mountain lake at sunset](preview.png)

**On a phone**, tap **菜单** for app menus. Swipe the Dock sideways to see more apps. Tap the rocket to open Launchpad and scroll vertically. Tap a desktop or Finder item once to open it.

---

## Quick Start

### Open locally

Extract the archive. Keep `index.html` beside `assets/` and open it in a browser.

### Run a local server (optional)

```bash
# Run from the directory containing index.html
python3 -m http.server 8000
# then visit http://localhost:8000 in your browser
```

### Publish on GitHub Pages

Upload the **contents** of the extracted folder to your repository. Publish the branch containing `index.html` and `assets/` with GitHub Pages, using the repository root as the source. For other static hosts, copy the same files to the site root. No build command or backend is required.

---

## Guest and lock screen

After the boot animation, use the guest button or press Enter to open Finder. The lock screen is part of the demo. Anyone with access to the page can reopen the desktop.

![Guest screen with clock, date, Enter Desktop button, Restart and Shut Down](login-screen.png)

| Element | Description |
|------|------|
| **Clock** | The date and time follow the device clock. Updates run once a minute and pause when the page is hidden. |
| **Guest** | The **进入桌面** button below the round avatar opens a password-free demo. |
| **Bottom buttons** | "Restart…" shows a black screen with a spinner, then reloads; "Shut Down…" goes to a black screen — click the screen to boot again |
| **Lock** | The wallpaper stays visible while windows, icons, menus and the Dock are hidden. Reopen the desktop to resume your windows. |
| **How to get there** | Automatic on boot; at any time use the 🍎 menu's "Lock Screen / Sleep / Log Out" or `⌃⌘Q` to return to the login screen |
| **While locked** | Desktop controls and app shortcuts are inactive. |

---

## Desktop System

### Menu Bar

| Item | Description |
|------|------|
| 🍎 menu | About This Mac / System Settings / Sleep (Lock Screen) / Restart / Shut Down |
| App menu | **Every app has its own menu**, with labels switching to the current app; **click the app name** to pop up "About / Settings / Services / Hide / Quit" |
| Dropdown menus | Genuinely clickable: New Window, Open, Close Window, Get Info…, with shortcuts such as `⌘N` `⌘W` right-aligned, disabled items greyed out automatically, and horizontal mouse movement switching between menus |
| Status area | Input source (**click "拼" / "A" to switch**), Bluetooth / battery / Wi‑Fi (**each pops up its own status menu**, can be toggled, and jumps to Settings), Spotlight magnifier (click or `⌘Space` to open Spotlight), Control Center, live clock (click to open Notification Center) |

### Desktop Icons

Everything in Finder's "Desktop" also appears on the right side of the desktop, stacked downward from the top-right corner just like the real machine.

| Capability | Description |
|------|------|
| **Arrangement** | Starts at the top-right and stacks downward; when it runs past the screen height it wraps automatically to a column on the left |
| **Click / ⇧-click** | Single select / add to selection; selected filenames turn white on blue, and the icon gets a translucent highlight behind it |
| **Marquee selection** | Press and drag on empty desktop space; icons inside the box highlight **in real time** |
| **Drag to reposition** | Drop anywhere, then snap to stay within the screen; coordinates are written to `localStorage` and persist across reloads |
| **Multi-select drag** | Drags all selected icons at once, keeping their relative positions |
| **Double-click or tap** | Open a folder in Finder or a file in its associated app. |
| **Right-click** | Open, Open With ▸, Get Info, Rename (inline field), Copy, Make Alias, Compress, Move to Trash, Clean Up By ▸ |

> Finder and the desktop share one simulated file tree. Rename a folder without losing its contents, even when another folder elsewhere has the same name. In Trash, right-click an item to put it back. A number is added on name conflicts. Emptying Trash deletes those items permanently.

### Desktop Components

| Component | Trigger | Contents |
|------|----------|------|
| **Spotlight** | Menu bar magnifier, `⌘Space` or `Ctrl+Space` | Search apps by Chinese name, English key or pinyin alias (`yj` finds Mail). Search simulated files and folders by name. Use ↑↓ and Enter to open an app or locate a result in Finder. Esc closes search. |
| **Launchpad** | Rocket in the Dock or `F4` | Scroll through 33 apps in a grid that adapts to your screen. Filter by name or pinyin and press Enter in the search field to open the first result. Close with × or Esc. |
| **Control Center** | Control Center icon in the menu bar | Toggle Wi-Fi, Bluetooth, AirDrop, Focus, Stage Manager or Dark Mode. Drag the brightness and volume sliders or use the arrow keys. Adjustments affect the demo only. |
| **Notification Center** | Click the clock in the menu bar | Large clock, weather (with icon), today's calendar events, Mail and Messages notification cards |
| **Wallpaper** | System Settings → Desktop & Dock | Choose the default mountain sunset or one of five gradients. Right-click the desktop to cycle through all six. Your choice is saved locally. |
| **Desktop right-click** | Right-click empty desktop | New Folder (it really appears in Finder) / Change Wallpaper / Launchpad / Spotlight / System Settings / About This Mac |
| **Lock screen** | Apple menu or `⌃⌘Q` | Return to the guest screen. Press Enter to resume. |

### Right-Click Menus (Context Menus)

Every right-click across the whole site is driven by one menu engine: frosted-glass background, rounded corners, drop shadow, icon column, right-aligned shortcuts, section headers, **checkable items**, **danger items in red**, **multi-level submenus** (auto-flipping at the screen edge), automatic avoidance of screen overflow, and support for **↑ ↓ to choose + Enter to run + Esc to cancel**.

![Right-clicking a file in Finder: Open / Open With ▸ / Get Info / Rename / Copy / Make Alias / Compress / Move to Trash (in red)](context-menu.png)

<sub>Right-clicking a file in Finder: section headers, icon column, right-aligned shortcuts, submenu arrow (`Open With ▸`), danger item in red (`Move to Trash`).</sub>

| Right-click location | Menu contents |
|----------|----------|
| **Empty desktop** | New Folder / Change Wallpaper / Launchpad / Spotlight / System Settings / About This Mac |
| **Finder · file** | Open, Open With ▸ (Preview / TextEdit / Photos), Get Info, Rename (**inline field**), Copy, Move to Trash |
| **Finder · empty space** | New Folder, Get Info, as Icons / as List, Sort By ▸, Change Wallpaper |
| **Finder · title bar** | Tile Window to Left / Right of Screen, Zoom / Restore, Minimize, Bring to Front, Cycle Through Windows, Close |
| **Finder · Back / Forward** | The toolbar `‹` `›` buttons really work, and together with double-clicking folders they move you down the hierarchy |
| **Dock · app** | Show Main Window / Open, Keep in Dock, Open at Login (checkable), Close, Quit |
| **Dock · base** | Dock settings, Show Recent Applications, Open Launchpad |
| **Menu bar · clock** | Today's date, Show Notification Center, Date & Time Settings, 24-Hour Time, Show Date |
| **Mail · list row** | Reply, Forward, Mark as Read / Unread, Flag, Copy Subject, Move to Trash |
| **Messages · conversation** | Open Conversation, Mark as Read, Pin Conversation, Delete Conversation |
| **Music · song** | Play, Play Next, Add to Library, Add to Playlist ▸, Get Info, Remove from Library |
| **Photos · thumbnail** | Open, **Set as Desktop Wallpaper**, Export, Copy, Favourite (yellow frame), Get Info, Move to Trash |
| **Calendar · event** | Open Event, Edit, Change Colour ▸ (5 colours switch instantly), Copy to Next Slot, Delete Event |
| **Reminders · incomplete item** | Mark complete, set priority, schedule or cancel a reminder, delete |
| **Notes · sidebar** | Show, create, copy text, move to Recently Deleted, restore or delete permanently |
| **Stickies · sidebar** | Show, create or delete a sticky |
| **Terminal · content area** | Copy, Paste, Select All, Clear Screen, Reset Terminal, Get Info |
| **Preview · thumbnail** | Show This Page, Rotate Left, Export as PDF, Copy Page, Get Info |
| **Safari · bookmark** | Open in New Tab, Copy Link, Delete Bookmark |
| **Safari · page** | Reload, Back, Forward, Save As |
| **Calendar · timeline** | New Event, Get Info, Show in 24-Hour Time, Show Weekends, Refresh Calendar |
| **App Store · app card** | Get (progress → Open), View Details, Share, Copy Name |
| **System Settings · setting row** | Restore Defaults, Find in Help, Show All Settings |
| **Input field / text area** | Undo, Redo, Cut, Copy, Paste, Select All (real clipboard operations) |

> File actions apply to the simulated file tree. Clipboard operations depend on browser permissions.

### Windows and Dock

| Feature | Description |
|------|------|
| **Dock magnification** | On a wide screen, hover over an icon to magnify it and move adjacent icons aside. Reduced motion disables magnification. |
| **Dock visibility** | Visible by default. On wide screens, enable auto-hide in System Settings → Desktop & Dock, then move the pointer to the bottom edge to reveal it. On touch or narrow screens, the Dock stays visible and scrolls horizontally. |
| **Window dragging** | Drag by the title bar; constrained to the viewport |
| **Eight-way resizing** | Four edges + four corners = 8 drag handles; resizing is disabled automatically when maximized |
| **Traffic lights** | Hovering red/yellow/green shows × / − / ＋; double-click the title bar to maximize / restore; traffic lights turn grey in inactive windows |
| **Minimize and restore** | Click the yellow light to minimize. Open the same app from the Dock or Launchpad to restore its window, even during the animation. |
| **Layering and shadows** | Click to bring to front; multi-layer shadow (0.5px stroke + near + mid + far diffuse) |
| **Dark Mode** | A switch in System Settings; menu bar / windows / all apps / Spotlight / Control Center / Notification Center fully adapt; the preference is saved locally |

---

## Apps

> The Dock has 18 icons plus Trash. Launchpad lists all 33 apps. Safari displays built-in example pages. Calls, media playback, downloads, stock prices and device settings use simulated data.

| App | Available features |
|------|----------|
| **Finder** | The sidebar switches between "Desktop / Documents / Downloads / Music / Pictures" and **Locations → Macintosh HD / Home / Trash** (clicking Trash in the Dock also jumps straight here, and it can be emptied by right-clicking); **grid / list views**; search filters in real time; **double-click a folder to go down a level**, toolbar `‹` `›` to go back and forward, with the path name changing as you descend; the status bar shows the item count and free space; each file type has its own icon (folder / PDF / image / spreadsheet / document / movie / plain text); right-click to Open / Rename / Move to Trash / view the **Get Info panel** (large icon, kind and size, location, created and modified dates, extension, sharing and permissions) |
| **Safari** | Left **sidebar** (4 bookmarks + 3 Reading List items; clicking really navigates, and it can be collapsed); the address bar navigates on Enter, back / forward / reload (buttons grey out automatically when unavailable), Share; the start page has 8 **real brand icons** (Apple, Google, GitHub, Zhihu, Bilibili, Wikipedia, Hacker News, Xiaohongshu) that open built-in demos; built-in pages for apple / google / github / zhihu / bilibili / wikipedia / Xiaohongshu / HN / example — nine in total; unknown addresses show a "Cannot Open Page" screen |
| **Mail** | **Three-column layout**: the mailbox sidebar has 7 mailboxes that **really filter** (Inbox 4 / VIP 1 / Flagged 1 / Sent 2 / Drafts 2 / Junk 1 / Trash 1, with live counts) + list + reading pane; switching mailboxes redraws the whole list, and an empty state appears when there is no mail; three-line rows + blue unread dots + orange flag dots; top-right search filters live; the toolbar can collapse the sidebar, **delete the current email / reply / forward** |
| **Messages** | Conversation list (coloured avatars / names / **timestamps** / **blue unread dots** / last message); click to switch chats; bubbles are **grouped by sender with spacing** and date separators, with tail spikes only at the end of each message group; press Enter or click ↑ to send, and the conversation preview updates in sync |
| **Maps** | **Hand-drawn vector basemap**: freeways (dark yellow), arterial roads (white + outline), side streets, rivers, bays, parks and green space, city labels; left **sidebar** (4 favourite places + 3 recents; click one and the pin flies there, the card syncs, the list is searchable, and a toolbar button collapses it); Enter in the search box locates and updates the card; ＋/− zoom the basemap |
| **Photos** | 12 SVG landscape illustrations + **5 category views**: All Photos (grid) / Featured (large) / Memories (16:10 cards) / People (round avatars) / Albums (cover cards) / Recently Deleted (greyed out); **click to open a full-screen viewer**, `←` `→` to page, `Esc` to close; search filters by date; the sidebar is collapsible |
| **FaceTime** | Select an incoming, outgoing or missed call from Recents to simulate a call. The avatar pulses while connecting. Microphone, camera and screen-sharing buttons change state inside the demo. Hang up to see the call duration or call again. |
| **Calendar** | **Fully follows system time** (`new Date()`): the week view runs Monday to Sunday of the current week, the day view shows today, the month view uses the current month's real day count and first-day offset, and today is circled in red; **the left-hand calendar list is checkable** (Personal / Work / Family / Birthdays / Holidays — unchecking one makes its coloured events vanish from the grid immediately); day / week / month view switching, `‹` `›` to page, and "Today" returns to the current week in one click |
| **Notes** | Create a note with ＋, edit its title and text, and add or tick checklist items. The sidebar previews each note. Right-click to copy the full text or move a note to Recently Deleted, where you can restore it or delete it permanently. |
| **Reminders** | Choose a list and press Enter to add a task. Use the circle to mark it complete or × to delete it. Right-click an unfinished task to set priority or schedule an alert in 5 minutes, in 30 minutes or at the next 20:00. Click the time or finish the task to cancel the alert. |
| **Music** | The sidebar has **four views**: Songs (a four-column list of # / Title / Artist / Album / Duration), Artists (avatar + song count, click to play), Albums (5 cover cards), Radio (4 stations); cover + song title + artist; ⏮ / ⏸▶ / ⏭ controls; **draggable progress bar** (advances during playback, click to seek, moves to the next song automatically when one ends); the current track is highlighted |
| **App Store** | **Every category in the left sidebar has real content**: Discover (10 apps), Arcade, Create / Work / Play / Develop (filtered by category), Categories (click through to open), Updates (3 pending; click "Update" to watch progress), Purchased, Redeem Gift Card (enter a code); the 10 apps each have **hand-drawn icons** (Xcode hammer, Keynote lectern, Pixelmator brush, Things checkmark, Final Cut play button, Logic sound wave, Pages document, Numbers spreadsheet); click "Get" → "Installing…" → "Open" |
| **System Settings** | Six panes cover Wi-Fi, Bluetooth, Appearance, Desktop & Dock, Sound and General. Choose a wallpaper, resize the Dock, enable auto-hide or switch to Dark Mode. General shows storage, the date and a reset button for your local edits. |
| **About This Mac** | Vertically centred layout: at the top is the **official MacBook Pro product image** (`assets/macbook.png`, a 660px transparent PNG, not hand-drawn), with `macOS Sonoma` and its version number below, then chip / memory / serial number in two aligned columns; "More Info…" expands in place to show the startup disk, display, storage, and graphics card; the window is 320px wide to match the real proportions, and of the three lights only Close is enabled (Minimize / Full Screen are honestly greyed out); dragging and resizing work normally |
| **Terminal** | A simulated zsh prompt displays `user@macbook ~ %` and a `Last login` line. Try `help` `ls` `cd` `pwd` `open` `apps` `date` `whoami` `uname` `echo` `neofetch` `clear`. Type `open safari` to launch the demo browser. ↑↓ recall commands. |
| **Calculator** | Mac-style dark round keys + a capsule-shaped 0 key; the display **auto-shrinks the font for long numbers** (never clipped) + thousands separators + the expression shown above; **keyboard supported** (digits, `+ - * /`, `Enter` `=`, `Esc` to clear, `Backspace` to delete, and the keys flash in response); AC / C switch with state, ± / %, division by zero shows "Error"; the window can shrink to as little as 186×300, **the green light does not go full screen** (just like the real machine), and buttons never distort when stretched |
| **TextEdit** | Format a selection with B / i / U, change the text size, and press Enter in the search field to find a match. `Ctrl+S` or `⌘S` downloads a plain text copy. This editor shares one local draft across all simulated files. |
| **Preview** | A 4-page **properly typeset document**: cover (badge + big title + subtitle + footer), overview (paragraphs + bullet points), chart (SVG bar chart), table (version history); the left thumbnails render the same content; click or **scroll the mouse wheel to turn pages** |
| **Podcasts** | The 5 sidebar views **each have their own content**: Browse (editors' picks + popular episodes), Latest (8 entries sorted by time, unplayed ones with blue dots), Saved (3), Downloaded (3 with file sizes and ✓), Subscribed Shows (5 horizontal cards). Clicking an episode starts simulated playback; the bottom player bar's cover / title / progress advance every second, and the **progress bar can be clicked to seek**; playback loops at the end; the current episode is highlighted in the list |
| **TV** | Dark interface; the 4 tabs **each hold different content**: Watch Now (featured + Continue Watching progress bars + recommendation grid), Apple TV+ (all originals), Library (purchased / downloaded list with episode counts and file sizes), Search (input box + trending terms + live filtering). Each of the 10 shows has its **own synopsis and episode count**; clicking a poster pops up a details card, and clicking "Play" shows a notice; the window title bar turns dark in sync |
| **Books** | The 6 sidebar categories **really filter**: All 8 books / Reading 3 (**blue progress bar + percentage read** below each cover) / Want to Read 2 / Finished 3 / Design 5 / Technology 3; the title and subtitle update in sync when switching; click to enter the **reader** — paper-coloured background, chapter numbers, body paragraphs, and a way back to the library |
| **Stocks** | 8 stocks (ticker, name, price, change colour block, **mini sparkline**); on the right, a large price + **SVG line chart** (gradient fill, three grid lines, dot on the last point); the 1D / 1W / 1M / 3M / 1Y tabs resample the chart; prices **really tick every 3 seconds** |
| **News** | The 4 sidebar channels **really filter**: Today 6 articles / Tech 3 / Design 3 / Saved 2 (cards carry a "Saved" tag); the current channel is kept when returning to the list; clicking a card opens the **article page** (source, 24px headline, time, multiple body paragraphs, back) |
| **Voice Memos** | 4 recordings in a list, switchable; **96 waveform bars** in the centre that turn red one by one with playback progress; **click anywhere on the waveform to seek**; play / pause, record (timer and waveform grow in real time, click again to stop), **rewind** |
| **Dictionary** | On the left, "Dictionary Library" with 3 dictionaries + 5 recent lookups — **click one to look it up directly**; the search box searches Chinese and English entries instantly (27px headword, monospaced phonetic transcription, numbered senses with hanging indent, example sentences with a vertical bar), and the source line changes with the dictionary |
| **Font Book** | "All Fonts 9 / Favourites 3" **are switchable**, and the top-right count updates in sync; each of the 9 font families renders in its **real typeface**; four preview lines + a **font-size slider 14–64 that updates in real time** |
| **Disk Utility** | 3 disks in total, internal and external; **segmented capacity bar + legend** (System / Apps / Documents / Other / Free); 7 disk info fields (format, capacity, S.M.A.R.T., connection, model); "First Aid" runs a progress bar and prints the check results |
| **Script Editor** | Load any of four sample scripts from the sidebar. The editor uses a monospaced font with synchronised line numbers. Run executes JavaScript in the page using `new Function`. The output panel shows `console.log` messages and highlights errors. Only run scripts you trust. |
| **Stickies** | Switch between four sample notes, add or delete notes, and choose from five paper colours. Edit the first line to change the title in the sidebar. |
| **Time Machine** | Deep-space background + **random stars**; 6 snapshots linked **in both directions with the bottom timeline slider**; the file list uses the original folder icons; **clicking a file shows it as selected at the bottom**; "Back Up Now" has an in-progress state |
| **System Information** | A **MacBook product-image banner** at the top; four categories — Hardware / Software / Network / Storage — each with 8–10 real fields (model, chip, core count, serial number, UUID, GPU, display, macOS version, IP, DNS, capacity breakdown…); "About This Mac → System Information…" jumps straight here |
| **Console** | Dark log stream (monospaced, process names in blue, numbers in yellow); the 5 log sources on the left + device info **each have their own log template**; switching refills the stream and updates the title; afterwards a new line is appended **every 1.4 seconds** with auto-follow scrolling (up to 260 lines); pause / resume / clear; the timer stops automatically when the window closes |
| **Keychain Access** | 3 keychains (login 6 / iCloud 3 / System 6) + 3 categories (Passwords 9 / Certificates 2 / Keys 2) with **cross-filtering**; above the table it shows "N items · current scope", with a hint for empty categories; selected rows in the three-column table are highlighted |
| **Automator** | The left action library has 4 categories and 15 actions — **click one and it really gets added to the workflow**; **clicking a step card selects it and expands its parameter panel** (position / sort / rename rules and so on are editable; "Apply" commits them), hovering a step card reveals **✕ to remove it**, and the numbering reflows automatically; "Run" highlights each step in turn and ends with "Completed · N actions" based on the actual number of steps |

---

## What this browser remembers

- **Finder and desktop** save the simulated folder tree, names, modification times, Trash and desktop icon positions. Finder works with simulated metadata. It cannot browse the files on your device.
- **Notes, Reminders and Stickies** save edits, checklists, completion, priority, colours and the current selection. **TextEdit** saves one independent draft. To reset this data, open **系统设置 → 通用 → 本地编辑数据 → 清除数据…** and confirm. This removes saved edits and keeps your desktop preferences.
- **Reminder alerts** appear inside the page while it is visible and the desktop is unlocked, even if the Reminders window is closed. Pending alerts survive reloads. Overdue reminders appear when you return and unlock. No system notification permission is needed.
- **Wallpaper, dark mode and Dock preferences** are stored locally. Data stays in this browser for this site. Moving to a different URL origin, using private browsing or clearing site data may give you a fresh desktop. If storage is unavailable, edits last only on the current page.

## Icons and Assets

App icons load from local PNG files and fall back to embedded SVGs. The default mountain lake wallpaper is an original illustration in `assets/alpenglow.webp`.

| Purpose | Source | Implementation |
|------|--------|------|
| **33 app icons** | The original `Icons.zip` / `Icons1–4`: the script parses the `.icns` containers directly (`ic10`/`ic14`/`ic09`… taking the largest bitmap, including the JPEG-2000-encoded Keynote/Pages/Numbers), source images 1024px | `assets/icons/<key>.png`, loaded uniformly through `iconEl()`; when a file is missing it falls back to built-in SVG automatically, so there are never broken images |
| **Calendar icon** | `calendar.png` from the same icon set | The original's fixed "JUL 17" has been erased and **the live system month and day number are overlaid** (`calendar-blank.png` + SVG text) — original texture, yet driven by the system date |
| **Folder icon** | Apple's original `GenericFolderIcon.BigSur` (512px, from the folderify project) | Replaces the icons across the desktop and in both Finder views (icon and list) |
| **MacBook in About This Mac** | Apple's official product image (front-facing MacBook Pro, colourful wallpaper, transparent PNG, cropped to the content bounds) | `assets/macbook.png`, centred with `max-width/height:100%`, sized 246×164 |
| **Trash** | Built-in SVG | The `SVG_ONLY` entry for `trash` skips image requests. To use a custom bitmap, add `assets/icons/trash.png` and remove `trash` from `SVG_ONLY` in `index.html`. |
| **Document icons** (PDF / image / text / ZIP…) | System-generated per file type; no standalone bitmaps | Built-in SVG: white sheet + folded corner + type label, with a soft shadow at the bottom |
| **Menu bar / sidebar symbols** | macOS itself uses SF Symbols vectors | Built-in line-art SVG, the same visual logic as the real machine |
| **Mouse pointers** | Original `macos_pointers.zip`: 13 `.cur` files (each with five sizes — 32/48/64/96/128 — plus hotspots) + 30-frame `beachball.ani` | Hotspot coordinates are read straight from the `.cur` directory entries; the 64px bitmap is wrapped in SVG inside a 32×32 viewport and inlined as a `data:` URI; display size is always 32 CSS px, sampled at 2× on Retina so it stays crisp. Each also carries a 32px PNG as a second fallback layer |

### About This Mac Window (product image)

![About This Mac: MacBook Pro product image, macOS Sonoma version number, chip / memory / serial number in two aligned columns](about-window.png)

The window is 320px wide, matching the real proportions; the product image at the top comes from `assets/macbook.png` (official product image, not hand-drawn); below it are the version number and the "Chip / Memory / Serial Number" two-column alignment, and "More Info…" expands the disk, display, storage, and graphics card in place.

### Mouse Pointers

The whole pointer set has been replaced with the macOS originals (hotspots read from the `.cur` files, not guessed), and mapped to the right places by system semantics:

![Overview of the original macOS mouse pointers: 13 static pointers (arrow / hand / I-beam / eight-way resize / crosshair / pen / not-allowed / question mark) + 30 frames of colourful spinning](cursors.png)

| Pointer | Where it appears |
|------|----------|
| Black arrow `default` | Global default (`html,body`), menu bar, window title bars, desktop |
| White hand `hand` | All clickable elements: Dock icons, buttons, menu items, sidebar entries |
| I-beam `text` | Input fields, search boxes, `textarea`, and the editable bodies in Notes / TextEdit |
| Four-way arrow `move` | While dragging a desktop icon |
| Four double-headed arrows | The eight-way window resize handles (`n/s` `e/w` `ne/sw` `nw/se`); the entire page locks to that pointer while resizing, so it does not change even if the mouse leaves the handle |
| Context-menu arrow `alternate` | While the right button is held down (native macOS behaviour); restores on release |
| Colourful spinner `beachball` | System busy: Time Machine "Back Up Now", Automator "Run" workflow; 30 frames cycling at 55ms |

Implementation detail: a `cursor` image's dimensions are interpreted in **CSS pixels**, so dropping in a 64px bitmap directly would make the pointer noticeably oversized. Each image is therefore wrapped in an `<svg width="32" height="32">` around the 64px bitmap before being inlined — the display size stays correct, and Retina screens get 2× pixels. The variables are all in `:root` (`--c-def` / `--c-ptr` / `--c-text` …); change one and it applies globally.


## Directory Structure

```
Mac-desktop-web/
├── index.html                  # all desktops + apps + interactions (single file)
├── LICENSE
├── README.md                   # English
├── README_Simplified_Chinese.md
├── README_Classical_Chinese.md
├── preview.png                 # Finder and the desktop
├── project_screenshot.png
├── login-screen.png            # login screen screenshot
├── about-window.png            # About This Mac window screenshot
├── context-menu.png            # right-click menu screenshot (Finder · file)
├── cursors.png                 # mouse pointer overview (13 static pointers + spinner frames)
└── assets/
    ├── alpenglow.webp          # default wallpaper
    ├── extract-macos-icons.sh  # (optional) export original icons from a Mac
    ├── macbook.png             # MacBook product image used by About This Mac / System Information
    └── icons/
        ├── README.md           # icon status and key mapping
        ├── finder.png             # Finder
        ├── launchpad.png          # Launchpad
        ├── safari.png             # Safari
        ├── mail.png               # Mail
        ├── messages.png           # Messages
        ├── maps.png               # Maps
        ├── photos.png             # Photos
        ├── facetime.png           # FaceTime
        ├── calendar.png           # Calendar (original base image)
        ├── calendar-blank.png     # Calendar base (dates erased)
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

---

## Customisation

**Wallpaper** — Choose a preset in System Settings → Desktop & Dock. For a custom image, put `wallpaper.jpg` in `assets/` and open `index.html?wall=1`. To edit the presets, change `WALLS` in `index.html`.

**Change icons**: put a PNG into `assets/icons/` under the filename given in the table above (512×512 recommended; artwork that fills the canvas looks best), then refresh. Missing icons fall back to built-in SVG automatically — never a blank.

**Change pointers**: the whole pointer set is CSS variables in `:root` (`--c-def` / `--c-ptr` / `--c-text` / `--c-ns` / `--c-ew` / `--c-nesw` / `--c-nwse` / `--c-move` / `--c-alt` / `--c-busy`); change one line and it applies globally. For example, if you want clickable elements to use the arrow as on the real machine (in macOS, buttons really are arrows; only links are hands), change
`--c-ptr: …` to `--c-ptr: var(--c-def);`. To change the pointer size, edit `width="32" height="32"` in the SVG and the hotspot coordinates (multiply them by the same factor).

**Export the original icons (optional)**: on macOS run

```bash
bash assets/extract-macos-icons.sh
```

The script calls the system's built-in `sips` to extract `.icns` from `/System/Applications/*.app`, converts them to PNG, and writes them into `assets/icons/`.

**Add a new app**: add an entry (`name / icon / title / body`) to the `APPS` object in `index.html`, then hook up the corresponding interaction function in `WIRES`; if you want pinyin search in Launchpad / Spotlight, just add an alias in `APP_PY`.

---

## Compatibility

- The latest **Chrome / Edge / Safari** is recommended (requires `backdrop-filter` frosted-glass support)
- All resources are local. You can run the desktop offline without Node.js or a build step.
- Windows adjust to the available space when you resize the browser or rotate your device. Scroll inside wider apps on small displays.
- Shortcuts reserved by the browser (such as `⌘W` to close a tab, `⌘Q` to quit the browser, `⌘,` to open browser settings) cannot be intercepted by a web page; the labels in the menus are for reference only. The shortcuts the page supports are `⌘Space` (Spotlight), `⌘M` (minimise), `⌃⌘Q` (lock screen), `Esc` (dismiss overlays), and `F4` (Launchpad)
- Turn on reduced motion in your device settings to limit animation and Dock magnification.
- Input in search boxes, the address bar, etc. is HTML-escaped before display; typing something like `<img onerror=...>` is simply shown as literal text
- Mouse pointers use SVG data URIs carrying a 64px bitmap (supported by Chrome / Edge / Safari); if some environment doesn't recognise SVG pointers, it **falls back automatically to a 32px PNG data URI under the same name**, and only then to a system keyword — pointers never "disappear"

---

## Notes and Disclaimer

- This project is a **browser-based demo**. Its simulated files, applications and settings run inside the page. TextEdit can export a text file when you request it.
- Names and icons such as Apple, macOS, Finder, Safari, and App Store are trademarks / copyrighted assets of Apple Inc. The icons in `assets/icons/` come from publicly available macOS icon resources and are used for **study and personal demo** purposes only; do not use them for commercial distribution.
- If you want to use this in a formal product, please replace the icons and assets with ones you are licensed to use.

---
## License
[MIT](LICENSE)
