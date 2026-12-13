# **AI DISCLOSURE**
AI was used to code the plugin in its entirety. Yes, vibecoding bad, yes I hate it. I'm learning Luau while the AI makes this, and I'm going to be slowly replacing the code it wrote with likely worse amateur human code. This project was originally for my own use, but a few people showed interest in it.
Everything it does is checked by two other AIs, a friend who can read Luau, then me. Things slip through, things will break. I'll fix shit as I go.

## What isn't AI, then?

The icon and any art used inside of it - I can make that, I do make it. The current thumbnail uses Noctalia's generator.

ok apparently the ai has decided to EDIT THE README AND REPLACE MY OWN NOTES TO IT WITH ITS OWN SPELLING FIXES AND EM DASHES AND SHIT ;-;
i asked it to make sure it didnt include my weird spelling msitakes inside the code, because i had a stroke and if im not paying attention closely, i will have my hand lag and make typos alot. 
# Metro Launcher

A hybrid Windows 7 / Windows 8.1 style launcher for Noctalia Shell. It provides a searchable app list on the left and a fixed-slot tile grid on the right.

## Plugin

| Field | Value |
| --- | --- |
| ID | `dae/metro-launcher` |
| Entries | Bar widget: `metro`; panel: `mlauncher` |
| Launcher Prefix | `/m` |

## Requirements

- `python3` is used to scan desktop entries and AppImage files in the background.
- `gtk-launch` is used to launch desktop applications.
- `xdg-open` is used to launch Steam/Lutris games (protocol URLs) imported from alexander/game-launcher's cache. Heroic games are launched through Heroic itself (its AppImage, flatpak, or `heroic` on PATH) because AppImage installs register no `heroic://` handler, so `xdg-open` would fall back to the browser.
- `cc` is used only by the **Scan games** button to build alexander/game-launcher's scanner binary on first use, if it has not been built yet.

## Usage

Add the bar widget `dae/metro-launcher:metro` to your bar to toggle the launcher.

Open the panel from a command/keybind:

```sh
noctalia msg panel-toggle dae/metro-launcher:mlauncher
```

Example Umbriel bind:

```toml
"Mod+D" = { action = "spawn noctalia msg panel-toggle dae/metro-launcher:mlauncher", repeat = false }
```

### App list (left)

- Type to filter apps.
- The footer **Places** button opens an upward dropdown menu with Home, Documents, Pictures, Music, and Downloads (from your XDG user dirs); clicking one opens it in your file manager. The menu's **Edit** button lets you add your own folder shortcuts (name + path; blank names use the folder name) and remove them with the **X** on each custom row — custom shortcuts persist in `places.json`, while the built-in XDG places stay fixed.
- Apps installed or updated in the last 14 days (by desktop-file/AppImage mtime from the scan) also appear under **Recently added** at the top of the list (newest first, up to the `recent_added_max` setting, default 4). Games are excluded (their cache carries no install date).
- In the unfiltered list, the letter rail on the right edge jumps to the first app starting with that letter.
- Click an app to launch it.
- Drag an app to the tile grid to place it.
- Organize the list with user-made groups: use **+ Group** to create one, drag apps onto a group header to move them in (drag onto **Ungrouped** to move them back out, or use **Add to group** in the app's edit panel), and drag a group header onto another group to swap their positions (dropping on **Ungrouped** sends it last), and use the header's chevron to collapse it or its `…` menu to rename/delete it. Groups are a browsing aid only — they disappear entirely while a search is typed (results show their group name as a subtitle), and they are independent of tile folders on the right. Click a group header to select it, then press `Delete` to delete it, the same as tiles.
- Use `Edit` to open app details (path, name/icon/args overrides, add to tiles, open location, copy path, hide/unhide).
- Use `H` to hide/unhide an app from the list.
- Use the footer **Scan** foldout's `Rescan` button to rebuild the app cache. It has a 4-second cooldown: after a scan the button is disabled and shows a countdown (`Rescan (Ns)`) until it can be used again. If alexander/game-launcher is installed and enabled, a **Scan games** button also appears inside that foldout with the same 4-second cooldown/disabled countdown: it builds Game Launcher's scanner with `cc` on first use, runs it, then rescans Metro. A failed game scan still rescans apps.
- Use `Remove duplicates` to hide entries that duplicate another visible entry under the same normalized name, preferring Steam game entries over Lutris/Heroic games, desktop apps, and AppImages. The count in the button label shows how many would be removed. Removed entries are hidden (not deleted) and can be restored with `Show hidden` + `Unhide`.

### Tiles (right)

- Tiles use a fixed-slot grid.
- Click a tile to select it (this does not open editing); double-click to launch. Each tile also has a small `…` menu button in its bottom-right corner that opens its edit controls (click it again to close them).
- Drag tiles to move them to a specific slot. Dragging a tile onto another tile of the same size swaps their places. Pressing `Delete` while a tile is selected removes it (a folder unpacks its tiles into the grid instead of deleting them).
- Folders: use **+ Folder** in the tiles toolbar to create one, drag apps/tiles onto it to file them inside (dragging the folder itself onto a same-size app tile swaps their places, like app-to-app drags), and double-click it to expand its apps in place in the grid, wrapping within the grid rows (click again to collapse; drag expanded items onto the grid to pull them out, or use **Open** in its edit controls for the full folder view, where dragging items onto Back moves them out; removing a folder unpacks its tiles into the grid). Folder tiles preview their first contained apps' icons. Dragging an app or tile onto a separator places it in that separator's section (first fitting free slot, or appended at the section end); dragging it onto the thin zone at the left edge of the section's first row instead inserts it at the first slot, pushing the rest forward. A separator's edit controls also have **Add row**, which inserts a blank row at the end of its section. Below-the-fold sections stay reachable without scrolling.
- Use `Arrange` to show empty grid slots.
- Selected tile controls: rename, resize (`S` small 1x1, `W` wide 2x1, `L` large 2x2; neighbours reflow when resizing), remove, icon path, launch args, open location.
- `+ Sep row` adds a separator row.

## Settings

| Setting | Type | Default | Description |
| --- | --- | --- | --- |
| `pinned` | string list | `["firefox", "org.kde.dolphin", "kitty", "code", "discord"]` | Legacy/default pinned app IDs used for initial migration when no grid layout exists. |
| `tile_columns` | int | `4` | Initial tile columns used when creating a new layout. Existing saved layouts keep their saved column count; changing this does not rearrange a saved layout. |
| `max_results` | int | `10` | Maximum number of apps shown in the left list while filtering. |
| `recent_added_max` | int | `4` | Maximum apps shown in Recently added at the top of the list. `0` hides the section. |
| `list_action_size` | int | `24` | Size (px) of the small Hide/Edit buttons in the app list and the tile menu (`…`) buttons. |
| `compact_tiles` | bool | `false` | 80%-size tiles (96×88) in 5 columns so more fit on screen. Toggling this repacks your existing layout into the matching column count (5 on, 4 off). |

## Notes

- App discovery scans common desktop entry locations (`/usr/share/applications`, `/usr/local/share/applications`, `~/.local/share/applications`, Flatpak/Snap export dirs, and XDG data dirs) and AppImages in `~/Applications`, `~/AppImages`, and `~/.local/bin`.
- Games from [alexander/game-launcher](https://noctalia.dev/plugins/community/game-launcher) also appear in the list and tiles when its scanner cache (`$XDG_CACHE_HOME/gamelauncher/games.json`, written after you first open Game Launcher or search `/g` in the built-in launcher) is present. There is no API for a panel to query other plugins' launcher providers directly, so Metro reads that cache file and launches the validated `steam://` / `lutris:` / `heroic://` URLs it contains. To refresh that cache itself, use **Scan games** (or open Game Launcher once, since its panel scans on open), then **Rescan** re-imports it. Custom tile launch args do not apply to game protocol launches.
- The plugin writes cache/layout state in its plugin data directory (`apps-cache.json`, `grid.json`, `hidden.json`).
- No network calls are made by the plugin.
- The panel uses `noctalia msg settings-open` for the settings button and toggles the built-in `session` panel for the power button.
- Tile launch args are split into an argv vector (single/double quotes group words) and passed as arguments to the app — for desktop apps the `.desktop` file's `Exec=` line is resolved and run directly, because `gtk-launch` treats extra words as URIs. Args are never run through a shell, so characters like `$`, `;` and `|` are literal. They are not applied to `Terminal=true` apps.
