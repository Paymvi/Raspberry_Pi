# Edit the Taskbar

So by default the taskbar is at the top of the screen.  
This gets confusing fast because that is really close to where the browser tabs are.  

To fix this, and further customize the task bar...
- Right click an empty space in the taskbar
- Click "Taskbar preferences" (the exact name can be slightly different depending on your OS version, e.g. "Panel Preferences")

Then you can click "bottom" and also change the color as well! I made mine dark blue.

You can also add/remove things from the taskbar (like the CPU or temperature monitor) from the same right-click menu → **Add / Remove Plugins**.

---

## Make it look like Windows 11 (my current taskbar)

The right-click menu only goes so far. If you want the taskbar to look like mine (dark see-through bar, rounded hover tiles, small app icons, a blue line under open apps, and a two-line clock), you can do it with two small config files.

> This is for the newer Raspberry Pi OS desktop (Bookworm / Trixie) that uses **labwc** + **wf-panel-pi**. To check, run `echo $XDG_CURRENT_DESKTOP` in a terminal. If it says `labwc:wlroots` (or has `wayfire` in it), you're good.

What you end up with:
- Taskbar at the bottom, 24px icons
- Open apps shown as **icons only** (no window titles)
- Dark, slightly transparent background with a thin top border
- Buttons get a soft rounded highlight when you hover over them
- A short light-blue line under every open app, and a longer, brighter one under the app you're using
- Tray icons on the right packed a bit closer together
- Clock shows the time over the date (e.g. `9:41 PM` / `04/12/2026`)

### Step 1: Back up what you have now

So you can always go back:

```bash
mkdir -p ~/.config/taskbar-backup ~/.config/wf-panel-pi ~/.config/gtk-3.0
cp ~/.config/wf-panel-pi/wf-panel-pi.ini ~/.config/taskbar-backup/ 2>/dev/null
cp ~/.config/gtk-3.0/gtk.css ~/.config/taskbar-backup/ 2>/dev/null
```

### Step 2: Panel layout and settings

This sets the position, icon size, what's on the left side, icons-only app buttons, and the two-line clock.

```bash
cat > ~/.config/wf-panel-pi/wf-panel-pi.ini <<'EOF'
[panel]
position=bottom
icon_size=24
widgets_left=smenu spacing4 launchers spacing4 window-list
window-list_icons_only=true
clock_time_format=%-I:%M %p\n%d/%m/%Y
EOF
```

> Older OS versions keep this file at `~/.config/wf-panel-pi.ini` (no folder). If that file exists on your Pi, put the settings there instead.

Clock tips:
- Want 24-hour time? Use `clock_time_format=%H:%M\n%d/%m/%Y`
- Want month first (US style)? Swap it to `%m/%d/%Y`

### Step 3: The styling (colors, rounded buttons, blue lines)

The look comes from a GTK stylesheet. Everything is under `#PanelToplevel`, which is the taskbar, so **other apps are not affected**. This *adds* to your `gtk.css` instead of replacing it:

```bash
cat >> ~/.config/gtk-3.0/gtk.css <<'EOF'
/* taskbar-win11 start (only affects the wf-panel-pi taskbar: #PanelToplevel) */
#PanelToplevel {
  background-color: rgba(32, 32, 32, 0.85);
  border-top: 1px solid rgba(255, 255, 255, 0.08);
  color: #ffffff;
}
#PanelToplevel button,
#PanelToplevel button:checked,
#PanelToplevel:backdrop button {
  border: none;
  border-radius: 6px;
  box-shadow: none;
  outline: none;
  background-image: none;
  background-color: transparent;
  padding: 6px 8px;
  margin: 6px 1px;
  min-height: 0;
  min-width: 0;
  -gtk-icon-shadow: none;
  transition: background-color 120ms ease;
}
#PanelToplevel button:hover,
#PanelToplevel button:checked:hover {
  background-color: rgba(255, 255, 255, 0.07);
}
#PanelToplevel button:active {
  background-color: rgba(255, 255, 255, 0.04);
}
/* open apps: short, dimmer accent line */
#PanelToplevel #window-list button {
  /* 3 px line with 2 px gap below it */
  background-image: linear-gradient(to bottom, rgba(96, 205, 255, 0.6) 60%, transparent 60%);
  background-size: 6px 5px;
  background-repeat: no-repeat;
  background-position: 50% 100%;
}
/* focused app: lighter tile, longer and brighter accent line */
#PanelToplevel #window-list button:checked {
  background-color: rgba(255, 255, 255, 0.06);
  background-image: linear-gradient(to bottom, #60cdff 60%, transparent 60%);
  background-size: 16px 5px;
}
#PanelToplevel #window-list button:checked:hover {
  background-color: rgba(255, 255, 255, 0.09);
}
/* right side: tray icons closer together (each widget name is on the button itself) */
#PanelToplevel #updater, #PanelToplevel #connect,
#PanelToplevel #bluetooth, #PanelToplevel #netman,
#PanelToplevel #volumepulse, #PanelToplevel #batt,
#PanelToplevel #power, #PanelToplevel #ejecter,
#PanelToplevel #squeek {
  padding: 6px 5px;
  margin: 6px 0;
}
/* clock: two small lines (time over date), like Windows 11 */
#PanelToplevel #clock {
  padding: 0 10px;
  margin: 4px 6px 4px 4px;
}
#PanelToplevel #clock label {
  font-size: 9pt;
  color: #ffffff;
}
/* taskbar-win11 end */
EOF
```

> Only run this once! Running it again adds a second copy. If you want to change something, edit `~/.config/gtk-3.0/gtk.css` directly (e.g. `nano ~/.config/gtk-3.0/gtk.css`).

Easy things to tweak in there:
- **Accent color**: change `#60cdff` (and the `96, 205, 255` in the dimmer line) to any color you like
- **Transparency**: the `0.85` in the first `background-color` (lower = more see-through)
- **Roundness**: `border-radius: 6px`

### Step 4: Reload the taskbar

```bash
pkill -x wf-panel-pi
```

The taskbar disappears for a second and comes right back with the new look (labwc restarts it automatically). If it doesn't come back, just log out and back in.

### Undo

To go back to what you had before:

```bash
sed -i '/taskbar-win11 start/,/taskbar-win11 end/d' ~/.config/gtk-3.0/gtk.css
cp ~/.config/taskbar-backup/wf-panel-pi.ini ~/.config/wf-panel-pi/ 2>/dev/null || rm ~/.config/wf-panel-pi/wf-panel-pi.ini
pkill -x wf-panel-pi
```
