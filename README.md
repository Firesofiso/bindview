# bindview

A keybind overlay for [Ashita v4](https://ashitaxi.com/). It shows the `/bind`
keybinds you already have as a grid of action icons laid out like a keyboard,
with the key drawn on each slot and recast timers on cooldown.

It never blocks a bind and never uses a spell, ability or item: every action
still comes from you pressing a key. Your keybinds can keep living wherever they
live today, for example in a LuAshitacast job file. The only time bindview
issues `/bind` itself is when you load a saved profile (see
[Profiles](#profiles)).

![Keyboard layout overlay showing bound keys as spell and ability icons](docs/overlay-keyboard.png)

## How it works

Every command in Ashita, including the ones other addons queue, passes through
a command pipeline that addons can observe. bindview watches for `/bind` and
`/unbind`, records the key and the command text, and lets them continue
untouched. Because of that it only sees binds issued after it loaded, so it
must be loaded before whatever sets your binds.

## Install

1. Copy the `bindview` folder into `Game/addons`.
2. In `Game/scripts/default.txt`, add the load line **before** luashitacast:

   ```
   /addon load bindview
   /addon load luashitacast
   ```

3. To pick it up without restarting:

   ```
   /addon load bindview
   /addon reload luashitacast
   ```

## Commands

| Command | Effect |
|---|---|
| `/bindview` | Open or close the settings window |
| `/bindview toggle` | Show or hide the overlay |
| `/bindview save <name>` | Save the current binds as a profile |
| `/bindview load <name>` | Apply a saved profile |
| `/bindview auto on` / `off` | Auto-apply a job profile on job change |
| `/bindview reload` | Reload the addon |

`/bv` is a shortcut for `/bindview` and works with every command. Listing,
switching and deleting profiles, and locking the overlay, are in the settings
window.

Bind the toggle to a key from your profile if you want it on demand:

```
/bind ^b /bindview toggle
```

## Profiles

A profile is a snapshot of the binds bindview can currently see, saved per
job under `config/addons/bindview/profiles/<JOB>/<name>.lua`. Loading a
profile unbinds the previous profile's keys and issues `/bind` for each saved
entry. Hidden system binds are never touched. This is the one place the
addon issues binds itself; everything else stays read-only.

Each job can have a `default` profile plus any number of named ones. With
auto-apply on (the default), changing job applies that job's last-used
profile, or its `default` if it has one, about two seconds after the change.

bindview only ever releases binds it issued itself. Loading a profile unbinds
the previous profile's keys and binds the new ones; binds set by anything
else, such as a LuAshitacast job profile or a manual `/bind`, are left alone.
On a job change the previous job's profile binds are released after the same
delay, so anything that rebinds on job change goes first and keeps its keys.

Profile loading is bindable, so you can flip layouts from the keyboard:

```
/bind ^p /bindview load songs
```

The active profile name is drawn above the slots.

### If binds go missing

bindview keeps a log at `config/addons/bindview/bindview.log` of every bind and
unbind it sees, job and zone changes, profile loads, and addon loads and
unloads. Every few seconds it also asks Ashita whether each tracked key is
still bound. If one was unbound without an `/unbind` going through Ashita's
command pipeline, it writes a `LOST:` line to the log with the key, the job,
the zone and the active profile. The log rolls over
to `bindview.log.1` once it passes 1 MB.

### Moving your binds out of LuAshitacast

1. Change to the job while its LuAshitacast binds are still in place.
2. Run `/bindview save default` (or press Save as default in the settings
   window). The current binds are captured as that job's default.
3. Remove the `/bind` and `/unbind` commands from that job's LuAshitacast
   file. They are usually queued from `profile.OnLoad` and `profile.OnUnload`,
   sometimes through helper functions such as `SetBindings()`.
4. Repeat per job. From then on bindview applies the right default on every
   job change, and you can add named variants alongside it.

## Settings window

![Settings window with layout, display, and icon picker sections](docs/settings.png)

- **Mode**: Keyboard places each slot where its key sits on a US QWERTY board,
  one board per modifier layer (plain, Shift, Ctrl, Alt), cropped to the keys
  in use. Grid is a plain wrapped list in bind order.
- **Layout**: columns, icon size, padding, key text scale, badge, key color,
  background alpha.
- **Display**: visibility, lock, action names under icons, target hints,
  recast timers, empty keys.
- **Icons**: pick any bind and choose its icon from a list of spells,
  abilities, items, or generic icons. Automatic is the default and can be
  restored per bind.

## What resolves automatically

| Bind command | Icon | Timer |
|---|---|---|
| `/ma "Cure IV" <me>` | spell icon | spell recast |
| `/ja Sentinel <me>` | ability icon | ability recast |
| `/pet "Punch" <t>` | ability icon | blood pact timer |
| `/item "Poison Potion" <me>` | game item bitmap | none |
| `/ws "..." <t>` | generic weaponskill icon | none |
| anything else (aliases, macros) | generic command icon | none |

Shorthand names work: `protect2`, `protect 2`, `cureiv`, and `utsusemi1` all
resolve to the proper game name.

## Credits

Spell and ability icons in `resources/` are from
[tHotBar](https://github.com/ThornyFFXI/tHotBar) by Thorny, MIT licensed. Its
license notice is in [`resources/LICENSE-tHotBar.txt`](resources/LICENSE-tHotBar.txt).

## License

bindview is MIT licensed. See [LICENSE](LICENSE).
