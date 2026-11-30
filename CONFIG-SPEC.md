# Unnamed Manager config spec

**Status:** spec v23, tagged `spec-v23`. [CHANGELOG.md](CHANGELOG.md) lists what changed in each version.

This is the contract the Mac and Windows apps share: the config file's
format, what each field means, and the rules that make a file valid. Each
app implements it in its own language. The fixtures in `fixtures/` are the
test: both apps must accept every valid fixture and reject every invalid
one, for the rule the manifest names.

Spec v1 was the config format of Unnamed Launcher 0.2.0, written down for
both platforms. Spec v2 adds window actions, the new file location, and
what happens to an action a platform can't do. Spec v3 adds the gap that
Place Window leaves around windows. Spec v4 settles the Windows app: how it names apps, which chords Windows reserves, and what `icon` names. Spec v5 lets Focus Window start with no focused window. Spec v6 adds its `first` and `last`, and orders windows left to right. Spec v7 renames Maximize to Fill (`window.fill`), which now leaves the gap; `window.maximize` still loads. Spec v8 adds Arrange Windows (`window.arrange`) and the two settings that limit its grid. Spec v9 lets its focused window stay where it is and take the spare cells there. Spec v10 adds Swap Window (`window.swap`), a `scope` for Focus Window, and the alert sound when either finds no window. Spec v11 adds built-in actions, which a binding names without defining them, and renames Focus Window's `direction` to `target`, which also takes a number. Spec v12 makes Focus Window and Swap Window skip windows you can't see, find directions by edges, and order windows in rows, with three settings for the distances. Spec v13 adds the `recent` target, the window used before, from a history of focused windows the app keeps. Spec v15 adds `windows.apps`, rules for each app that leave its windows out of Focus Window, Swap Window or Arrange Windows, in place of `windows.exclude` from spec v13 and v14, which no released app read. Spec v16 adds Quit on close, for the Mac only: `windows.quitOnClose`, its wait, and a `quit` rule in `windows.apps`. Spec v17 adds Switch Space (`space.switch`), which goes to the Space or virtual desktop to the left or right, as quickly as the platform allows. Spec v18 adds held menus (`hold`), which work while the leader's modifiers are held and choose when you let go, as the platforms' app switchers do, and lists (`list`), menus the app fills when they open, starting with Recent Windows. Spec v19 lets a list swap with the chosen window instead of focusing it (`choose`). Spec v20 adds Send to Space (`space.send`), which puts the focused window on another Space or virtual desktop, and can go with it (`follow`). Spec v21 makes dialogs candidates for Focus Window and Recent Windows, and never for Swap Window or Arrange Windows. Spec v22 lets Switch Space go to a Space or desktop by number. Spec v23 makes going with a sent window its own action, Follow to Space (`space.follow`), in place of Send to Space's `follow`. Spec v24 adds Tidy Windows (`window.tidy`), which snaps the windows into the layout their places suggest, and Undo Layout (`window.undo`); steps, which cut each display into equal parts; settings for each display (`windows.displays`); the smallest cell (`windows.minCell`) in place of `maxColumns` and `maxRows`; and a smallest size for each app. Spec v25 adds Pin Window (`window.pin`), which keeps a window on its Space or in its place; borders around the focused window and pinned ones (`windows.border`); and a faint dimming behind the focused window (`windows.dim`). Spec v26 lets a border sit just above its window instead of below it (`place`), so the window's shadow doesn't darken it. What's still open
is in [Planned](#planned) until it's settled and moved
up into the spec.

## The file

- **Format:** JSON, UTF-8. Keys are case-sensitive. An unknown field is an
  error, so a typo never silently does nothing.
- **Location:** `~/.config/unnamed-manager/config.json` on the Mac, and
  `%USERPROFILE%\.config\unnamed-manager\config.json` on Windows. On
  first run, the Mac app offers to copy an Unnamed Launcher config from
  `~/.config/unnamed-launcher/config.json`.
- **One file per platform.** Both apps share the format and the rules,
  not the file: actions and contexts name apps each platform's own way.
- **Test override:** the `APP_STORE` environment variable names a config
  file to use instead. Tests, snapshots and self-tests always set it and
  never touch the real file. (BAMA and BAWA both use `APP_STORE`.)
- **Reload:** the app watches the file and reloads it when it changes. A
  reload with errors keeps the last valid config and reports the errors.
- **Writing:** when the app saves, it writes keys in a stable order, so
  diffs stay small and a dotfiles tool can manage the file.
- **Schema:** [config.schema.json](config.schema.json) gives editors
  validation and autocomplete. A config points to it with
  `"$schema": "./config.schema.json"`. The schema can't express every rule,
  so passing it doesn't make a config valid. [Validation](#validation) does.

```json
{
  "$schema": "./config.schema.json",
  "version": 1,
  "runtime": { "cancelKey": "Escape", "backKey": "Backspace", "showHud": true, "hudDelayMs": 500, "timeoutMs": 5000 },
  "ui": { "theme": "system", "position": "center", "errorFlash": true, "errorBell": true },
  "entries": [
    { "keys": "Hyper+Space", "title": "Commands" },
    { "keys": "Hyper+Space E", "title": "Editor", "action": "open-editor" },
    { "keys": "Hyper+Space F", "title": "Find", "action": "search" },
    { "keys": "Hyper+T", "title": "Terminal", "action": "open-terminal" }
  ],
  "actions": {
    "open-editor":   { "type": "application", "bundleId": "dev.zed.Zed" },
    "open-terminal": { "type": "application", "bundleId": "com.mitchellh.ghostty" },
    "search": {
      "type": "contextual",
      "variants": { "browser": { "type": "send", "keys": "Primary+L" } },
      "fallback": { "type": "send", "keys": "Primary+F" }
    }
  },
  "contexts": [
    { "id": "browser", "apps": ["com.google.Chrome", "org.mozilla.firefox"] }
  ]
}
```

## Top-level fields

| Field | Type | Required | Default | Meaning |
| --- | --- | --- | --- | --- |
| `$schema` | string | no | none | Path to the schema, for editors. Kept as written. |
| `version` | integer | yes | | Format version. Only `1`, in every spec so far: see [Versions](#versions). |
| `runtime` | object | no | see below | Sequence keys and timing. |
| `ui` | object | no | see below | How the Guide looks. |
| `windows` | object | no | see below | Settings the window actions share (spec v3). |
| `entries` | array | yes | | Menus and bindings, in order. At least one. |
| `actions` | object | no | `{}` | Action id to action. |
| `contexts` | array | no | `[]` | Named sets of apps for Context Aware actions. |

### `runtime`

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `cancelKey` | key name | `Escape` | Ends a sequence and runs nothing. |
| `backKey` | key name or `""` | `Backspace` | Goes up one menu. `""` turns Back off. |
| `showHud` | boolean | `true` | Whether the Guide appears at all. |
| `hudDelayMs` | integer ≥ 0 | `0` | Idle time in a sequence before the Guide appears. Each key press restarts it. |
| `timeoutMs` | integer ≥ 0 | `0` (off) | Idle time with the Guide up before the sequence ends. |

### `ui`

| Field | Values | Default | Meaning |
| --- | --- | --- | --- |
| `theme` | `system`, `light`, `dark` | `system` | The Guide's appearance. Case-insensitive. |
| `position` | `center`, `top`, `bottom` | `center` | Where the Guide sits on the display of the app in front. Case-insensitive. |
| `errorFlash` | boolean | `true` | Flash the Guide on a key that isn't bound. |
| `errorBell` | boolean | `true` | Play the alert sound on a key that isn't bound, and when Focus Window or Swap Window finds no window (spec v10). |

### `windows`

Spec v3.

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `gap` | number ≥ 0 | `8` | Points that [Place Window](#windowplace) and [Fill](#windowfill) leave between a window and the usable area's edges, and between windows placed side by side. `0` places windows edge to edge. |
| `minCell` | object | `{ "across": 6, "down": 6 }` | Spec v24. The smallest cell [Arrange Windows](#windowarrange) makes, in [steps](#steps): `across` and `down`, each an integer from 1 to 96. It sets the most columns and rows it picks. |
| `displays` | object | `{}` | Spec v24. Settings for each display, keyed by its size in points: see [Steps](#steps). |
| `border` | object | `{}` | Spec v25. Rings around the focused window and pinned ones: see [Borders and dimming](#borders-and-dimming). Off unless its `width` is above `0`. |
| `dim` | number from 0 to 1 | `0` | Spec v25. How dark the layer behind the focused window is: see [Borders and dimming](#borders-and-dimming). `0` turns it off. |
| `maxColumns`, `maxRows` | integer from 1 to 8 | | Spec v8 to v23: the most columns and rows Arrange Windows picked. From spec v24 they still load, with the `retired-setting` warning, and do nothing: `minCell` takes their place. An app drops them when it saves the file. |
| `minVisible` | number ≥ 0 | `20` | Spec v12. Points on a side of the square a window's visible part must hold for [Focus Window](#windowfocus) and [Swap Window](#windowswap) to count it, and points it must share with the focused window to be in line. `0` counts any window with some part showing. |
| `rowTolerance` | number ≥ 0 | `20` | Spec v12. Windows whose tops are within this many points share a row in Focus Window's order. |
| `tieTolerance` | number ≥ 0 | `2` | Spec v12. Gaps within this many points count as the same when Focus Window picks a window in a direction. |
| `quitOnClose` | boolean | `false` | Spec v16, Mac only. [Quit on close](#quit-on-close): closing an app's last window also quits the app. |
| `quitOnCloseDelayMs` | integer ≥ 0 | `500` | Spec v16, Mac only. How long after a window closes Quit on close counts the app's windows, so an app that opens a window in place of the one it closed isn't quit. |
| `apps` | object | `{}` | Spec v15. Rules for each app's windows, keyed by app id: a bundle id on the Mac, an `exe` or an `appId` on Windows, as in a context's [`apps`](#contexts). Each value is an object of the rules below. An app that isn't listed takes part in every window action. |

Each app in `windows.apps` takes these rules, all optional:

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `focus` | boolean | `true` | `false`: [Focus Window](#windowfocus) never picks the app's windows, for any `target`. |
| `swap` | boolean | `true` | `false`: [Swap Window](#windowswap) never moves the app's windows, as the window swapped with or as the focused one. |
| `arrange` | boolean | `true` | `false`: [Arrange Windows](#windowarrange) never counts or moves the app's windows. |
| `quit` | boolean | `true` | Spec v16, Mac only. `false`: [Quit on close](#quit-on-close) never quits the app. |
| `border` | boolean | `true` | Spec v25. `false`: the app's windows never get a [border](#borders-and-dimming), focused or pinned. |
| `minWidth`, `minHeight` | number ≥ 0 | `0` | Spec v24. The smallest width and height, in points, that [Arrange Windows](#windowarrange) and [Tidy Windows](#windowtidy) give the app's windows, rounded up to whole steps. For an app that needs room, such as a video editor. `0` sets none. |

- The rules are separate: an app left out of one still takes part in
  the others.
- A window that an action leaves out still covers the windows behind it.
- A rule that isn't one of these is `unknown-field`, and a rule that
  isn't `true` or `false` is `wrong-type`.
- When an app saves the file, it writes every rule its platform has for
  each app listed (four on the Mac, three on Windows), so an app with
  every rule `true` stays listed. It writes `minWidth` and `minHeight`
  only when they aren't `0`, and `border` (spec v25) only when it's
  `false`.

```json
"windows": {
  "apps": {
    "com.apple.calculator": { "focus": true, "swap": true, "arrange": false },
    "com.apple.finder": { "focus": false, "swap": false, "arrange": true }
  }
}
```

#### Quit on close

Spec v16, Mac only. With `windows.quitOnClose` on, the Mac app quits an
app when its last window closes, as Windows apps do. It never quits:

- Finder, or the Mac app itself, whatever `windows.apps` says.
- An app with `"quit": false` in `windows.apps`.
- An app that hasn't shown a window since the Mac app started watching it.
- A menu bar app or a background app (`LSUIElement` or `LSBackgroundOnly`
  in its `Info.plist`).
- An app with a window left: a minimized one, one on another Space, or one
  of a hidden app.

An app inside an app that has `"quit": false`, such as a helper app in
its bundle, is kept too. The app's windows are counted
`quitOnCloseDelayMs` after a window closes. On Windows,
`quitOnClose`, `quitOnCloseDelayMs` and the `quit` rule are
`other-platform-field`.

```json
"windows": {
  "quitOnClose": true,
  "quitOnCloseDelayMs": 800,
  "apps": {
    "com.apple.Preview": { "focus": true, "swap": true, "arrange": true, "quit": false }
  }
}
```

#### Borders and dimming

Spec v25. Two ways to see which window has focus, both off by default.

**Borders** are rings around the focused window and around each
[pinned window](#windowpin). They're set in `windows.border`, an object
with these fields, all optional:

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `width` | number ≥ 0 | `0` | Points the ring reaches past the window's edges. `0` turns borders off; `4` is a good start. |
| `radius` | number ≥ 0 | `16` | The corner radius the ring assumes windows have. |
| `focused` | color | the platform's accent color | The focused window's ring. |
| `pinned` | color | `"#FF9500"` | A pinned window's ring, also when it has focus. |
| `place` | string | `"below"` | Spec v26. Where each ring sits: `below` or `above` its window. See below. |

```json
"windows": {
  "border": { "width": 4, "radius": 16, "focused": "#0A84FF", "pinned": "#FF9500" },
  "dim": 0.1
}
```

- **A color** is a string: `#`, then six hex digits for red, green and
  blue, or eight with two more for opacity, from `00` clear to `FF`
  solid, such as `"#FF950080"`. Upper or lower case. A `focused` color
  that's left out follows the platform's accent color, and changes when
  it does.
- **Each ring is kept right next to its window** in the stack of
  windows, and a little bigger, so only a ring sticks out. Anything in
  front of the window covers its ring too, so a pinned window's ring
  shows only where the window does. Both platforms can do this with
  public calls: `order(_:relativeTo:)` on the Mac, `SetWindowPos` on
  Windows. `place` picks the side:
  - `below`, the default: the ring is directly below its window. A
    radius that doesn't quite match the window's makes the ring's
    corners look thicker, never a gap. The window's own shadow and edge
    line draw over the ring, so the shadow makes its bottom edge a
    little darker.
  - `above` (spec v26): the ring is directly above its window, so it
    draws over the window's shadow and is one even color all round. A
    radius smaller than the window's leaves a thin gap at each corner,
    and a larger one covers a sliver of the window's corners, so a
    radius a little larger than the window's looks best.
- **The ring stops at the window's edge,** either way. It doesn't reach
  under the window, since a window's edge pixels can be translucent,
  or over it, which would cover what the window shows there.
- **A ring hides while its window moves or resizes,** and shows again
  once the window stops.
- **Clicks pass through** a ring, and it never takes focus or shows in
  the platform's window switchers.
- **No ring** for an app with `"border": false` in `windows.apps`, a
  window in full screen, or a minimized one.

**Dimming** makes everything behind the focused window, other windows
and the desktop, a little darker, so the focused window stands out.
`windows.dim` is how dark, from `0`, off, to `1`; `0.1` is a good start.
One amount serves light and dark mode.

- It's one translucent dark layer on each display, kept directly below
  the focused window's ring, or below the window when it has none.
  Clicks pass through it.
- The menu bar, the Dock, the taskbar and floating panels stay above
  it. A pinned window behind the focused one is dimmed too; its ring
  still shows that it's pinned.
- With no focused window, nothing is dimmed.

A `width` or `radius` below `0` is `negative-window-distance`. A color
that isn't `#` and six or eight hex digits is `bad-color`, such as
`"orange"` or `"#F90"`. A `place` that isn't `below` or `above` is
`bad-border-value` (spec v26). A `dim` below 0 or above 1 is `bad-dim`.
A field in `windows.border` that isn't one of these is `unknown-field`.

## Keys

### Syntax

An entry's `keys` is a **key path**: a chord, then zero or more step keys,
separated by spaces. `Hyper+Space A T` is the chord `Hyper+Space`, then
`A`, then `T`.

A chord is modifiers and one key joined by `+`: `Ctrl+Alt+L`. Names are
case-insensitive. On the Mac, the symbols `⌃⌥⇧⌘` also work, joined with
`+` or written straight before the key (`⌃⌥⇧T`, `⌘+F`, `Opt+⌘K`). Apps
always write names, never symbols.

### Modifiers

| Name in the file | Mac | Windows |
| --- | --- | --- |
| `Ctrl`, `Control` | ⌃ Control | Ctrl |
| `Alt`, `Opt`, `Option` | ⌥ Option | Alt |
| `Shift` | ⇧ Shift | Shift |
| `Cmd`, `Command` | ⌘ Command | Win (the key in the same place) |
| `Primary` | ⌘ Command | Ctrl |
| `Hyper` | ⌃⌥⇧⌘ | Ctrl+Alt+Shift+Win |
| `Meh` | ⌃⌥⇧ | Ctrl+Alt+Shift |
| `CAG` | ⌃⌥⌘ | Ctrl+Alt+Win |

- `Primary` is the platform's main shortcut modifier. Use it in Send
  Shortcut so one config works on both: `Primary+L` focuses a browser's
  address bar on either platform.
- Groups can combine with other modifiers: `Meh+Cmd` is `Hyper`.
- When an app writes a chord, a set of modifiers that exactly equals a
  group is written as the group's name: `Ctrl+Alt+Shift+T` becomes `Meh+T`.
- The Windows column is how the Windows app reads each name. `Win` and
  `Super` as names are a proposal (see [Planned](#planned)).

### Key names

`A`–`Z`, `0`–`9`, `F1`–`F24`, `Space`, `Tab`, `Enter`, `Backspace`,
`Delete`, `Escape`, `Left`, `Right`, `Up`, `Down`, `Home`, `End`,
`PageUp`, `PageDown`, `Grave`, `Minus`, `Equal`, `LeftBracket`,
`RightBracket`, `Backslash`, `Semicolon`, `Quote`, `Comma`, `Period`,
`Slash`.

- **Names mean physical positions on the US ANSI layout.** A different
  keyboard layout doesn't change which key a name means. On Windows this
  means matching on scan codes, not virtual keys.
- **A key the platform's keyboard doesn't have** (F21–F24 on a Mac) is a
  warning, not an error, so one config can serve both platforms.

### Reserved chords

The OS takes some chords before any app can see them. A leader or direct
binding on one is an error **on that platform only**:

| Platform | Reserved |
| --- | --- |
| Mac | `Hyper+Comma`, `Hyper+Period`, `Hyper+Slash` (sysdiagnose) |
| Windows | `Cmd+L` (Win+L locks the PC), and `Delete` with both Ctrl and Alt held, whatever else is held (`Ctrl+Alt+Delete`, `Meh+Delete`, `CAG+Delete`, `Hyper+Delete`). Spec v4. |

**Office shortcuts on Windows** (spec v4). Windows gives some chords to
Microsoft 365: Hyper alone opens the Microsoft 365 app, and Hyper with
`W`, `X`, `P`, `O`, `T`, `D`, `N`, `Y` or `L` opens an Office app or
site. These aren't reserved. The app's keyboard hook sees them first, so
a leader or direct binding on one works while the app runs. It's an
`office-shortcut` warning, because Windows still opens Office on that
chord while the app is off, and the app offers to turn the Office
shortcuts off for the user (it sets the `ms-officeapp` handler to do
nothing). Hyper alone is never a chord in a config; the app makes sure
letting go of Hyper after a sequence opens neither Start nor Office.

## Entries

Every entry is a **menu** (no `action`) or a **binding** (an `action`).

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `keys` | key path | yes | Where it sits in the tree. |
| `title` | string, not blank | yes | What the Guide and the Bindings window show. |
| `action` | action id | no | Makes it a binding. An id in `actions`, or the name of a [built-in action](#built-in-actions) (spec v11). |
| `icon` | string | no | Its icon. Mac: an SF Symbol name, or a path starting with `/` or `~` for that file's icon. Windows (spec v4): a Segoe Fluent Icons code point written `U+E756` (4 to 6 hex digits, any case), or a path for that file's icon (an `.exe`, `.ico`, `.png` or any file), starting with a drive (`C:\`), `\\` or `~`. Anything else is `bad-icon` on Windows. `""` is the same as leaving it out. |
| `hold` | boolean | no | Spec v18. Leaders only. `true` makes the leader's menu, and every menu under it, a [held menu](#held-menus). Default `false`. |
| `list` | object | no | Spec v18. Menus only. Makes the menu a [list](#lists): the app fills it with items when it opens, and it has no entries under it. |

- **Entries are a flat, ordered list keyed by their full path.** The tree
  is built from the paths, and children keep file order.
- **A top-level entry is a leader** when it's a menu, and a **direct
  binding** when it has an action. A config can mix both, or have only
  direct bindings.
- **Only the first chord has modifiers.** Step keys are bare keys.
- **A list is a menu** (spec v18): it has no `action`, and with both
  `action` and `list` an entry is `conflicting-fields`.

## Behavior both apps share

The full rules are in the Mac app's `docs/SPEC.md`. These are the ones a
user would notice if the two apps differed:

- **Each key is decided as soon as it's pressed.** No timers decide which
  entry a key picks, so there are no ambiguous prefixes. In a [held
  menu](#held-menus) (spec v18), letting go of the modifiers decides
  instead, and still no timer does.
- **In a sequence, every key is consumed** until the sequence ends,
  including repeats and key-ups. Outside one, only leader and direct
  binding chords are consumed.
- **Held leader modifiers are ignored on step keys**, and never leak into
  Send Shortcut.
- **A child menu's key** opens it. **A binding's key** runs its action and
  ends the sequence. **Back** goes up, **Cancel** ends. **Any other key**
  is an error flash or sound, and the sequence stays where it is.
- **Home** is the menu above the leaders. Back from a leader's menu opens
  it when the config has two or more top-level entries.
- **A direct binding** runs at once with no Guide. If its Context Aware
  action has nothing for the app in front, the chord passes through to
  that app untouched.
- **The Guide never takes focus.** The app that was in front when the
  leader was pressed stays in front, and actions go to it.

## Held menus

Spec v18. A held menu works the way ⌘Tab and Alt+Tab do. Hold the
leader's modifiers, move a highlight with keys, and let go to choose
the highlighted item. A quick press and release chooses the first item,
with no Guide.

```json
{ "keys": "CAG+A", "title": "Apps", "hold": true },
{ "keys": "CAG+A T", "title": "Terminal", "action": "terminal" },
{ "keys": "CAG+A B", "title": "Browser", "action": "browser" }
```

Here CAG+A, let go, opens Terminal. Holding CAG and pressing A, then B,
then letting go opens Browser. Holding CAG and pressing A twice, then
letting go, opens Browser too.

**Which menus are held.** `"hold": true` goes on a leader. Its menu
and every menu under it are held menus, while the leader's modifiers
stay held. Every other menu works as before, so you can press its leader,
let go, and then press its keys.

**The words.**

- **The highlight** is on one item of the menu at a time. The Guide
  shows which.
- **The repeat key** of a menu is the key that opened it: the leader
  chord's key for the leader's menu (`A` in `CAG+A`), and a menu's own
  step key for a menu under it (`B` in `CAG+A B`).
- **Cancel** is the first item of every held menu. It has no key and
  runs nothing.

**While the modifiers are held:**

- **Opening a held menu** puts the highlight on its first item after
  Cancel. In a menu with no items but Cancel, the highlight is on Cancel.
- **The repeat key** moves the highlight to the next item. After the
  last item it goes to Cancel, then to the first again.
- **Shift with the repeat key** moves the highlight back, when Shift
  isn't one of the leader's modifiers. With a leader that has Shift,
  such as `Hyper`, only the repeat key and Up and Down move the
  highlight.
- **Down and Up** move the highlight forward and back, as the repeat key
  and Shift do, unless the menu has an item on that key. Then the item
  wins. Left and Right do nothing.
- **A key held down** moves the highlight once. Its repeats do nothing,
  so the highlight never runs past where you stopped.
- **A binding's key** moves the highlight to that binding. It doesn't
  run yet.
- **A menu's key** opens that menu at once, as a held menu with the
  highlight on its first item. Its key becomes the repeat key.
- **Cancel** (`runtime.cancelKey`) ends the sequence at once, and runs
  nothing.
- **Back** (`runtime.backKey`) goes up one menu, with the highlight on
  the menu you came from. From the leader's menu, Back opens Home, as in
  any sequence. Home and what follows from it aren't held.
- **Any other key** is an error flash or sound, as in any sequence, and
  the highlight stays where it is.
- **No `timeoutMs`** while the modifiers are held. The Guide appears
  after `hudDelayMs`, as in any sequence. Each key restarts that wait.

**Letting go:** the first of the leader's modifiers to come up chooses.
An app compares which modifiers are held, not the order they come up
in, so a key remapper that lets go of several at once and a hand that
lets go of one at a time choose the same item. Then the app does what
the highlighted item does:

- **A binding** runs its action, and the sequence ends.
- **A menu** opens as an ordinary menu. The sequence goes on in it with
  no modifiers held, as after any leader, and `timeoutMs` applies.
- **Cancel** ends the sequence, and runs nothing. That isn't a failure.
- **A Context Aware binding with nothing to run for the app in front**
  stays in its menu, now an ordinary menu, and shows that, as in any
  sequence.

Letting go before the Guide appears chooses as well, and the Guide never
appears. A sequence is never left waiting because a key-up was missed:
when an app finds that the leader's modifiers are no longer held, it
chooses then. It checks at least every 200 ms while a held menu is open.

**A held menu's keys can't be its repeat key.** A step key under a held
leader that's the same as its menu's repeat key is `step-is-repeat-key`.
So `CAG+D D` is fine unless `CAG+D` has `hold`. Up and Down are
fine as step keys: the item wins. A held list's own key can't be `0` to
`9` either, since its items have those keys.

**`hold` needs modifiers.** A leader with `hold` must have at least one
modifier, since letting go of it chooses. Without one it's
`hold-no-modifiers`. `hold` on a direct binding or on a menu that isn't
a leader is `hold-not-leader`. A held leader's menu under Home works as a
held menu only when its leader was pressed. From Home it's an ordinary
menu.

**On Windows**, a held leader can be `Alt+Tab`. The app's keyboard hook
sees it before Windows does, so the app's menu replaces the Windows
switcher while the app runs. Where the hook sees nothing (over a window
of an app running as administrator, when the app isn't, and on the
secure desktop of UAC and Ctrl+Alt+Delete), Windows' own switcher still
works. Letting go of Alt after a held menu opens neither the window's
menu bar nor Start. On the Mac, the Dock takes ⌘Tab: see
[Planned](#planned).

## Lists

Spec v18. A list is a menu the app fills when it opens, from what's
on screen, instead of from entries. Its `list` object says what it holds.

```json
{ "keys": "CAG+H", "title": "Recent Windows", "hold": true, "list": { "type": "windows.recent" } }
```

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `type` | `windows.recent` | required | What the list holds. |
| `count` | integer from 1 to 99 | `9` | The most items it holds. |

- **No entries under a list.** An entry whose parent is a list is
  `list-has-children`. A list is never `empty-menu`.
- **Items are fixed when the list opens.** A window that opens while the
  list is up isn't added, and the order doesn't change.
- **Keys:** items get the keys `1` to `9`, in order. With more than 9,
  the list has pages of 9, and `0` is **More**, which goes to the next
  page, where the keys are `1` to `9` again. The last page has no More.
  Back goes to the page before. From the first page, Back works as in any
  menu.
- **In a held list**, the repeat key and Down go from item 9 onto the
  next page, so the highlight reaches every item. After the last item it
  goes to Cancel, on the first page. The Guide shows the page the
  highlight is on. More is a key, not an item: the highlight never rests
  on it.
- **When an item goes away while the list is up** (its window closes),
  it leaves the list, and the keys after it move up. If it had the
  highlight, the highlight goes to the next item, else the one before,
  else Cancel.
- **In the Guide,** an item shows its own title and icon.
- **In a menu that isn't held**, a list works as any menu: press an
  item's key and it runs. It has no Cancel item and no highlight.

### `windows.recent`

Recent Windows: the windows used last, most recent first, from the
[focus history](#window-actions).

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `minimized` | boolean | `true` | Include minimized windows. |
| `hidden` | boolean | `true` | Include the windows of hidden apps. Mac only: on Windows it's `other-platform-field`. |
| `spaces` | `all`, `current` | `all` | `all`: windows on every Space or virtual desktop the app can bring forward. `current`: only the current Space or desktop of each display. |
| `scope` | `all`, `display` | `all` | As for Focus Window: windows on every display, or only on the focused window's display. |
| `choose` | `focus`, `swap` | `focus` | Spec v19. What choosing an item does: `focus` goes to its window, `swap` trades places with it, as [Swap Window](#windowswap) does. |

- **Cancel is the focused window.** In a held list, Cancel shows the
  focused window's title and icon, so choosing it changes nothing. With
  no focused window, it's Cancel.
- **The items** are the windows Focus Window could pick, for `minimized`,
  `hidden`, `spaces` and `scope`, without the focused window, in the
  order of the focus history. Whether you can see them doesn't matter.
  After the windows in the history come the windows the app can find
  that the history doesn't hold yet, the one in front first. Windows of
  an app with `"focus": false` in [`windows.apps`](#windows) are never
  items.
- **An item's title** is its window's title, or its app's name when the
  window has none. Its icon is its app's. The Guide marks a window
  that's minimized, hidden, on another Space or desktop, or on another
  display.
- **Choosing an item** focuses its window as Focus Window's `recent`
  does: it brings back a minimized window, shows a hidden app, and goes
  to the window's Space or desktop. The window goes first in the focus
  history as soon as it's chosen, so pressing the leader again right
  away goes back.
- **Nothing to list:** a held list with no items has only Cancel, and
  choosing it does nothing. A list that isn't held with no items shows
  that it's empty, and every key but Back and Cancel is an error flash
  or sound.
- **On the Mac**, a window on another Space is only found once it has
  had focus since the app started. It's in the focus history then.

#### `"choose": "swap"`

Spec v19. Choosing an item trades places with its window: each takes the
other's frame, as Swap Window does, and the focused window keeps focus.

```json
{ "keys": "CAG+Tab", "title": "Swap With", "hold": true, "list": { "type": "windows.recent", "choose": "swap" } }
```

- **The items** are the windows on the current Space or desktop of each
  display that aren't minimized and whose app isn't hidden, for `scope`,
  without the focused window, in the same order as for `focus`. Whether
  you can see them doesn't matter. Windows of an app with
  `"swap": false` in [`windows.apps`](#windows) are never items; an
  app's `focus` rule doesn't apply. [Dialogs](#dialogs) are never items
  (spec v21).
- **`minimized`, `hidden` and `spaces` don't go with it:** with
  `"choose": "swap"`, any of them is `conflicting-fields`. `count` and
  `scope` work as for `focus`.
- **The focus history doesn't change**, so pressing the leader again
  right away swaps the same two windows back.
- **With no focused window** there's nothing to swap: a held list has
  only Cancel. When the focused window's app has `"swap": false`,
  choosing an item fails as Swap Window does ("Calculator is left out of
  Swap Window.").

## Actions

`actions` maps an id to an action. Every action has a `type`; the other
fields depend on it. Unknown fields are errors.

| `type` | UI name | Fields | Behavior |
| --- | --- | --- | --- |
| `application` | Use Application | Mac: `bundleId` (required). Windows: `exe` or `appId`, exactly one. `mode` | `focusOrStart` (default): bring the app forward, starting it if needed. `focus`: only if it's running. `start`: start a new copy even if one is running. Focusing returns to the app's last focused window, which can be a dialog (spec v21). |
| `open` | Open | `target` (required) | Opens a file, folder or URL with its default app. A leading `~` is the home folder. |
| `exec` | Run Command | `command` (required, array, at least one item), `cwd`, `env` | Starts a process directly: no shell, no expansion except a leading `~`. `cwd` defaults to the home folder. Doesn't wait, but reports a failure to start. |
| `send` | Send Shortcut | `keys` (required, key path) | Presses one or more chords in the app that was in front. |
| `contextual` | Context Aware | `variants` (context id to action), `fallback` | Runs the variant for the first context, in `contexts` order, that matches the app in front. Otherwise runs `fallback`. With no fallback, the action is unavailable for that app. Variants and the fallback can't be `contextual`. |
| `noop` | Do Nothing | none | Does nothing. |
| `help` | Show Help | none | Opens the Help page of the Bindings window. |

- **How each platform names an app.** Mac: `bundleId`, a bundle
  identifier such as `dev.zed.Zed`. Windows (spec v4), exactly one of:
  - `exe`: the program's file name, such as `Code.exe`, or its full
    path. It must end in `.exe`, compared case-insensitively. A file name
    matches a running program with that file name in any folder; a path
    matches only that file. To start it, a file name is looked up in App
    Paths and then `PATH`.
  - `appId`: an AppUserModelID, such as
    `Microsoft.WindowsTerminal_8wekyb3d8bbwe!App`, for Store and packaged
    apps, which have no plain exe to start. Not blank. It starts through
    `shell:AppsFolder\<appId>`.
- `bundleId` on Windows is `other-platform-field`: each platform has its
  own config file, so a Mac field there is a mistake, not a fallback.
- When an action fails (app not installed, command can't start), the
  sequence ends and the failure shows in the Guide and the log.

### Built-in actions

Spec v11. A binding can name a **built-in action** instead of an id in
`actions`, so common actions need no definition:

```json
{ "keys": "Hyper+Space W H", "title": "Left Half", "action": "window-place-left-half" }
```

**The names** follow one rule, so a new value gets its built-in name
with no list to update. A name is the action's `type` with its dots as
hyphens, then, for a type with a main field, a hyphen and one of that
field's values. A value in camel case is written in lowercase words
joined by hyphens (`leftTwoThirds` is `left-two-thirds`), and a number
is written in digits with no leading zero. Every other field has its
default. Names are case-sensitive, like ids.

| `type` | Main field | Built-in names | Example |
| --- | --- | --- | --- |
| `window.fill` | none | `window-fill` | Fill, with Press Again to Restore on |
| `window.minimize` | none | `window-minimize` | |
| `window.place` | `preset` | `window-place-` and a preset | `window-place-left-half`, `window-place-top-right` |
| `window.resize` | `step` | `window-resize-grow`, `window-resize-shrink` | the default widths, as `step` uses them |
| `window.arrange` | `count` | `window-arrange`, and `window-arrange-` and a count from 2 to 8 or `all` | `window-arrange-3`, `window-arrange-all` |
| `window.tidy` | none | `window-tidy` (spec v24) | Tidy Windows |
| `window.undo` | none | `window-undo` (spec v24) | Undo Layout |
| `window.pin` | `pin` | `window-pin`, and `window-pin-` and a value (spec v25) | `window-pin` pins both, `window-pin-space`, `window-pin-position` |
| `window.focus` | `target` | `window-focus-` and a target: a word, or a number from 1 | `window-focus-left`, `window-focus-next`, `window-focus-recent`, `window-focus-2` |
| `window.swap` | `target` | `window-swap-` and a target | `window-swap-left`, `window-swap-first`, `window-swap-recent`, `window-swap-3` |
| `space.switch` | `target` | `space-switch-left`, `space-switch-right` (spec v17), and `space-switch-` and a number from 1 (spec v22) | `space-switch-1` |
| `space.send` | `target` | `space-send-left`, `space-send-right`, and `space-send-` and a number from 1 (spec v20) | `space-send-2`, which stays where you are |
| `space.follow` | `target` | `space-follow-left`, `space-follow-right`, and `space-follow-` and a number from 1 (spec v23) | `space-follow-2`, which goes with the window |
| `help` | none | `help` | Show Help |
| `noop` | none | `noop` | Do Nothing |

- `window-arrange` is `{ "type": "window.arrange" }`, and
  `window-place-left-half` is `{ "type": "window.place", "preset":
  "leftHalf" }`. `window-focus-2` is `{ "type": "window.focus",
  "target": 2 }`, on every display.
- Other types have no built-in names: Use Application, Open, Run Command
  and Send Shortcut have no defaults to use, Move Window's spots have no
  names in this spec, and Context Aware needs its variants.
  `window.maximize` is an old name, and has no built-in name of its own.
- **An action in `actions` with a built-in name overrides it** for the
  whole config. It can be any action, of any type, so a config can hand
  a built-in to another tool: an `exec` action called `window-focus-left`
  that runs a window manager's own command replaces Focus Window
  everywhere the config names it. An override isn't a warning. Like any
  action, it's `unused-action` when no binding uses it.
- **Which action a binding names:** the id in `actions`, when there is
  one, and otherwise the built-in action of that name. Neither is
  `undefined-action`, as for `window-place-left-hlf` or `window-swap-0`.
- An app never writes a built-in action into `actions` unless the user
  asks to change it, and then the change is an override.
- In the Bindings window, a built-in action shows its UI name and its
  value, such as "Place Window: Left Half".

### Window actions

Spec v2. Every window action works on the **focused window of the app in
front**, the same app the Guide leaves in front. With no focused window,
the action fails, and the failure shows as for any other action. Focus
Window is the exception (spec v5): see [`window.focus`](#windowfocus).

**No window there** (spec v10): when Focus Window or Swap Window finds no
window to go to or swap with, nothing moves and the action fails, as
any action does. The app also plays the platform's alert sound, when
`ui.errorBell` is on: the system alert on the Mac, which also flashes
the screen when that's turned on in Accessibility settings, and
`MessageBeep(MB_OK)` on Windows. Other failures, such as no focused
window, don't play it.

**A pinned window** (spec v25, see [Pin Window](#windowpin)): an
action that would move the window to another Space or desktop, or move
or resize it on its own, fails when the window is pinned for that, with
the alert sound when `ui.errorBell` is on, and a message that the window
is pinned. Nothing moves. Minimize Window still works.

**The focus history** (spec v13): while it runs, the app keeps the
windows that had focus, the most recent first, each window once. A
window goes first each time it gets focus, however it got it: a click,
the platform's app switcher, or an action. The history isn't in the
config, and it starts empty when the app starts. An app may keep only
the last few windows, but at least 10. Focus Window's and Swap Window's
`recent` target reads it.

| `type` | UI name | Fields | Does |
| --- | --- | --- | --- |
| `window.fill` | Fill | `toggle` (default `true`) | Fills the usable area, less the gap. Not full screen. With `toggle`, a window that already fills it goes back to the frame it had before. |
| `window.maximize` | Fill | `toggle` (default `true`) | The old name of `window.fill`, from before spec v7. The same action. |
| `window.minimize` | Minimize | none | Minimizes the window, as the platform's own shortcut does (⌘M, Win+Down). Focus moves the same way. |
| `window.place` | Place Window | `preset` or `frame` | Moves and resizes the window to a part of the usable area. |
| `window.move` | Move Window | `to` or `by` | Moves the window. Its size stays the same. |
| `window.resize` | Resize Window | `to`, `by` or `step`; `anchor`; `widths` | Resizes the window. |
| `window.arrange` | Arrange Windows | `count`, `groups`, `layout` | Lays out the windows used last, on the focused window's display, in a grid (spec v8). |
| `window.tidy` | Tidy Windows | none | Snaps the windows on the focused window's display into the columns and rows their places suggest (spec v24). |
| `window.pin` | Pin Window | `pin` (default `both`) | Pins the focused window to its Space or desktop, its place, or both, or unpins it (spec v25). |
| `window.undo` | Undo Layout | none | Puts back the windows the last Tidy Windows or Arrange Windows moved on the focused window's display, and puts the layout back when pressed again (spec v24). |
| `window.focus` | Focus Window | `target` (required; `direction` before spec v11), `scope` | Focuses the nearest window in a direction, the next or previous one, the first or last one, one by number, or the window used before (spec v13). |
| `window.swap` | Swap Window | `target` (required), `scope` | Trades place and size with the window in a direction, the next or previous one, the first or last one, one by number (spec v10), or the window used before (spec v13). |

Window families use a dotted `type`, one family per module. Later
families follow the same shape, such as `space.switch` (spec v17),
`audio.volume` and `display.resolution`.

**Geometry both apps share:**

- **Coordinates** start at the top left of the main display. Positive `x`
  is right and positive `y` is down. Sizes are points on the Mac and
  effective pixels on Windows, which match in practice.
- **The usable area** is the screen without the menu bar, Dock or taskbar
  (`visibleFrame` on the Mac, the work area on Windows). An action uses the
  screen that holds the largest part of the window, or the main screen
  when the window is on none.
- **A fraction** is a part of the usable area's width (for `x` and
  `width`) or height (for `y` and `height`), from 0 to 1. Fractions make
  one config work on any screen.
- **Edges round, sizes follow.** An app turns a frame's edges, not its
  size, into whole points: left is `round(x × W)` and right is
  `round((x + width) × W)`. So the left half and the right half share an
  edge, with no gap and no overlap.
- **The gap** (spec v3, `windows.gap`, rounded to whole points) applies
  to Place Window and, from spec v7, to Fill, to each cell of Arrange
  Windows (spec v8), and to each window Tidy Windows moves (spec v24). Fill's frame is the whole usable area. After rounding a frame's edges, each edge on
  the usable area's edge moves in by the whole gap, and each edge inside
  it moves in by half: a left or top edge by the larger half, a right or
  bottom edge by the smaller, so neighbours end exactly one gap apart.
  With a gap of 8, the left half's right edge and the right half's left
  edge are 8 points apart, and each half is 8 points from the screen's
  edges. A window always keeps at least 1 point of width and height.
- **A window that won't take a size** (a minimum, a maximum, a fixed
  size) ends as close as it allows, and the action doesn't fail. It keeps
  the edge that's on the usable area's edge (with Place Window and Fill,
  one gap in from it), or its center for a centered frame.
- **A window never ends off screen.** After a move or a resize, at least
  40 points of its title bar stay on the screen it's on.

#### Steps

Spec v24. **Steps** cut a display's usable area into equal parts, some
across and some down. Arrange Windows' cells and every edge Tidy Windows
sets land on them. Step `i` across is at `round(i × W / across)` from
the usable area's left, and step `j` down at `round(j × H / down)` from
its top, as for fractions.

- **The guess:** the short side of the display gets 12 steps. The long
  side gets 12 for each whole time the short side fits into it. So 3:2,
  16:10 and 16:9 displays get 12 across and 12 down, a 21:9 display 24
  by 12, a 32:9 display 36 by 12, and a display turned on its side 12
  across and 12 down. Every count is a multiple of 12, so halves, thirds
  and quarters land on steps. The shape is the display's whole frame,
  not its usable area.
- **`windows.displays`** gives a display its own settings. A key is the
  display's size in points, its width, a lowercase `x` and its height,
  such as `"3840x1080"`: the size after scaling, as the Mac's "looks
  like" size, and the size Windows scales to. A 7680 by 2160 pixel
  display at 2x is `"3840x1080"`. Two displays of the same size share an
  entry. A display whose scaling changes no longer matches, and goes
  back to the guess and the defaults. Each value is an object with these
  fields, both optional:

| Field | Type | Meaning |
| --- | --- | --- |
| `steps` | object | `across` and `down`, each an integer from 1 to 96, both required. In place of the guess. |
| `minCell` | object | `across` and `down`, each an integer from 1 to 96, both required. In place of `windows.minCell` on this display. |

```json
"windows": {
  "minCell": { "across": 6, "down": 6 },
  "displays": {
    "3840x1080": {
      "steps": { "across": 36, "down": 12 },
      "minCell": { "across": 4, "down": 6 }
    }
  }
}
```

- A key that isn't a width, an `x` and a height, each a whole number
  from 1, is `bad-display-key`, such as `"3840×1080"` or `"wide"`. An
  `across` or `down` that isn't from 1 to 96 is `bad-window-limit`. A
  `minCell` larger than the steps counts as all of them.

#### `window.fill`

Spec v7. Before, this type was `window.maximize`, with the UI name
Maximize, and it left no gap.

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `toggle` | boolean | `true` | When the window fills the usable area already (within 2 points of the frame Fill gives it, on every edge), put it back where it was before Fill. |

Fill leaves the gap from [`windows`](#windows) on every side of the
window, as Place Window does for a frame that covers the whole usable
area. With a gap of `0`, the window goes edge to edge.

The frame before Fill is kept per window, in memory only. A window
moved or resized since then forgets it, and Fill leaves it as it is.

**`window.maximize`** is the old name of this type and still loads. An
app reads it as `window.fill`: the same field, the same rules, the same
gap. When an app saves a file, it keeps the name the file uses, so an app
on an older spec can still read the file. A new action gets
`window.fill`. The old name stays until a later spec says otherwise.

#### `window.place`

Exactly one of:

| Field | Type | Meaning |
| --- | --- | --- |
| `preset` | string | One of the presets below. |
| `frame` | object `{ "x", "y", "width", "height" }`, every field required | Fractions. `x` and `y` from 0 to 1, `width` and `height` above 0 up to 1, and `x + width` and `y + height` at most 1. |

| `preset` | `x` | `y` | `width` | `height` |
| --- | --- | --- | --- | --- |
| `leftHalf` | 0 | 0 | 1/2 | 1 |
| `rightHalf` | 1/2 | 0 | 1/2 | 1 |
| `topHalf` | 0 | 0 | 1 | 1/2 |
| `bottomHalf` | 0 | 1/2 | 1 | 1/2 |
| `leftThird` | 0 | 0 | 1/3 | 1 |
| `centerThird` | 1/3 | 0 | 1/3 | 1 |
| `rightThird` | 2/3 | 0 | 1/3 | 1 |
| `leftTwoThirds` | 0 | 0 | 2/3 | 1 |
| `rightTwoThirds` | 1/3 | 0 | 2/3 | 1 |
| `topLeft` | 0 | 0 | 1/2 | 1/2 |
| `topRight` | 1/2 | 0 | 1/2 | 1/2 |
| `bottomLeft` | 0 | 1/2 | 1/2 | 1/2 |
| `bottomRight` | 1/2 | 1/2 | 1/2 | 1/2 |
| `center` | 1/6 | 1/6 | 2/3 | 2/3 |

Presets are exact fractions, so thirds line up. A `frame` that adds up to
1 within 0.001 counts as 1. Every placement leaves the gap from
[`windows`](#windows) around the window (spec v3).

#### `window.move`

Exactly one of:

| Field | Type | Meaning |
| --- | --- | --- |
| `to` | object `{ "x", "y" }`, both required | Where the window goes, as fractions of the **free space**: the usable area's width minus the window's width, and the same for height. `{ "x": 0, "y": 0 }` is the top left corner, `{ "x": 0.5, "y": 0.5 }` is centered, and `{ "x": 1, "y": 1 }` is the bottom right corner. A window wider than the usable area has no free space and goes to its left edge. |
| `by` | object `{ "dx", "dy" }`, both default 0 | Points to move by. |

#### `window.resize`

Exactly one of `to`, `by` and `step`:

| Field | Type | Meaning |
| --- | --- | --- |
| `to` | object `{ "width", "height" }`, both required | The new size, as fractions above 0 up to 1. |
| `by` | object `{ "dw", "dh" }`, both default 0 | Points to grow by. Negative shrinks. |
| `step` | `grow` or `shrink` | Steps the width through `widths`. The height stays the same. |

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `anchor` | `topLeft`, `top`, `topRight`, `left`, `center`, `right`, `bottomLeft`, `bottom`, `bottomRight` | `topLeft` | The point of the window that stays where it is, with `to` and `by`. |
| `widths` | array of fractions, at least one, above 0 up to 1 | `[1/4, 1/3, 1/2, 2/3, 3/4]` | The widths `step` goes through. Order and duplicates don't matter. |

- `to` and `by` never make the window bigger than the usable area.
- `grow` picks the smallest width more than 2 points wider than the window
  now, and `shrink` the largest one more than 2 points narrower. Past the
  last one, the window stays as it is; it doesn't wrap. The window keeps
  its left edge, unless the new width would push it past the usable
  area's right edge, when it keeps its right edge.
- `anchor` goes only with `to` and `by`, and `widths` only with `step`.

#### `window.arrange`

Spec v8, with the focused window's cell from spec v9. Arrange Windows
lays out the windows used last, on one display, in a grid of **cells**. It has no toggle and keeps no memory. Focus
doesn't change.

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `count` | integer from 2 to 8, or `"all"` | `2` | How many cells the grid has: one for the focused window and one for each window used before it. `"all"` makes a cell for every window on the display, up to the limit below. |
| `groups` | integer from 1 to 8 | the app picks | How many columns, or rows, the grid has. With a number for `count`, at most that number. |
| `layout` | `auto`, `columns`, `rows` | `auto` | Whether the groups are columns or rows. `auto` is `columns` on a usable area at least as wide as it is tall, and `rows` on a taller one. |

- **The windows** are Focus Window's candidates on the display of the
  focused window: the display that holds the largest part of it. Windows
  on other displays are never counted or moved. They're taken from the
  front: the focused window, then the others, front to back, which is
  the order they were used in. With no focused window, the candidate in
  front of the others counts as the focused one. With no candidate, the
  action fails ("No window to arrange.").
- **Dialogs** (spec v21) are never counted or moved: see
  [Dialogs](#dialogs).
- **Left out** (spec v15): the windows of an app with `"arrange": false`
  in [`windows.apps`](#windows) are never counted or moved, but still
  cover the windows behind them. An app's `focus` and `swap` rules don't
  change what Arrange Windows does. When the focused window's app is
  left out, its display is still the one arranged, and the candidate in
  front of the others there counts as the focused one.
- **Pinned in place** (spec v25): a window pinned in place is never
  counted or moved, and may take a strip of the usable area: see [the
  edge strip](#windowpin). When the focused window is pinned, the
  candidate in front of the others counts as the focused one.
- **The limits** (spec v24): the most columns is the display's steps
  across divided by its `minCell.across`, rounded down, and the most rows
  its steps down divided by `minCell.down`, at least 1 each. With the
  defaults, a 16:9 display gets at most 2 by 2, a 21:9 display 4 by 2,
  and a 32:9 display 6 by 2. Before spec v24, `windows.maxColumns` and
  `windows.maxRows` set them.
- **How many cells:** `count`. With `"all"`, the number of windows on the
  display, at most the most columns times the most rows (before spec
  v24, never more than 8). Windows past that stay as they are.
- **How many groups:** `groups`. Without it, as many groups as cells, at
  most the most columns, or rows. There are never more groups than
  cells. A `groups` in the action may be more than the limit, which only
  limits what the app picks.
- **The grid:** the groups split the usable area equally, by width for
  columns and by height for rows. Every group splits into the same
  number of equal parts: the cells divided by the groups, rounded up. A
  cell is one part, or several in a row for the focused window. Edges
  round as for every frame, and each cell gets the gap, as with Place
  Window.
- **On steps** (spec v24): each split counts in steps. The groups share
  the steps across, for columns, or down, for rows: each gets the steps
  divided by the groups, rounded down, and the steps left over go one
  each to the groups from the left, or from the top. A group's parts
  share its steps the other way in the same way. When there are fewer
  steps than groups or parts, they split equally instead, as before
  spec v24. So Tidy Windows right after Arrange Windows moves nothing.
- **A smallest size for an app** (spec v24): a window of an app with
  `minWidth` or `minHeight` in `windows.apps` gets a cell at least that
  big, rounded up to whole steps. The room comes from the other cells in
  its group, and from the other groups, which stay equal to each other
  and keep at least `minCell`. When they no longer fit, there are fewer
  groups. On a display smaller than the size, the window gets the whole
  width or height.
- **Spare parts:** when the cells don't divide evenly, the grid has more
  parts than cells. The parts left over are the spare parts, and the
  focused window's cell gets them (spec v9; before, the focused window
  moved to a roomier cell on the right or at the top).
- **Order:** windows keep the order they're in. For columns, they sort
  by center from left to right and fill the columns in that order, and
  each column's windows sort from top to bottom. For rows, the same with
  top to bottom first. Two centers within 2 points on an axis count as
  the same there, and the other axis decides. Windows still tied go by
  when they were used: the one used more recently goes further right, or
  further up.
- **With no spare parts,** every window goes by that order, so with
  windows in the same spot the focused one ends on the right or at the
  top.
- **With spare parts,** the focused window stays in the group its center
  is in: the column that holds its center, or the row. A center on the
  line between two groups counts for the one further right, or further
  down, and a center outside the usable area for the nearest group. The
  focused window's cell there is one part and the spare parts, up to
  the whole group. The other windows fill the other parts in order, and
  the windows of the focused window's group sort across it with the
  focused one, so each stays on its side of it.
- **More spare parts than the focused window's group has:** the focused
  window takes its whole group. The other windows go in the other
  groups, in order, and each of those groups splits equally between its
  cells. When they don't divide evenly, the extra cells go one each to
  the leftmost of those columns, or to the bottom rows, so the groups
  with fewer cells are on the right and at the top.
- **Fewer windows than cells:** a missing window counts as furthest left
  and furthest down, so the empty cells end on the left or at the
  bottom.
- Windows that are in their cells already don't move, so the action can
  be repeated. A window that won't take its cell's size ends as with
  Place Window.

With the default settings, on a wide display: `{ "type": "window.arrange" }`
puts the two windows used last in halves. `"count": 3` gives the
focused window the half it's in, and the two others stack in the other
half. With `windows.minCell.across` at 4 on a 16:9 display, so at most
three columns, `"count": 5` makes three columns:
the focused window fills the column it's in, and the others stand two
to a column. `"count": 8, "groups": 3` gives the focused window two
thirds of its column, with one window in the other third.
`"count": 3, "groups": 3` gives three equal columns. `"layout": "rows"`
stacks the two. `"count": "all"` arranges up to four windows on a 16:9
display, and up to 12 on a 32:9 one.

#### `window.tidy`

Spec v24. Tidy Windows has no fields. You put windows roughly where you
want them, and it works out the columns and rows you meant and snaps
them into place, on the [steps](#steps) of the focused window's
display. It does once what you could do by hand, and keeps nothing but
an [undo](#windowundo). Focus doesn't change.

- **The windows** are Arrange Windows' candidates on that display: every
  one, not only the ones used last. Dialogs and the windows of an app
  with `"arrange": false` are never counted or moved. Nor are windows
  pinned in place (spec v25): see [the edge strip](#windowpin). With no candidate,
  the action fails ("No window to tidy."). Only the part of a window on
  the usable area counts.
- **Find the cuts.** Look for a vertical line that splits the windows
  into a left group and a right group, and a horizontal line that splits
  them into a group above and a group below. Take the line that crosses
  the least, then do the same inside each side, until no line splits a
  group. This finds columns of stacked windows, rows of windows side by
  side, and mixes such as a tall column on the left with two windows
  stacked on the right. A line may go anywhere, not only along a
  window's edge.
  - **How far a line may cross a window:** a quarter of its width (or
    height, for a horizontal line), at least half a step and at most one
    step. A sliver over a neighbor, from rough placing, still splits. A
    window put on top of another doesn't, so the two share an area.
  - **The line that crosses the least** wins: the points of windows it
    crosses, added up, in steps of its own axis. A vertical and a
    horizontal line that tie: the vertical one on a usable area at least
    as wide as it is tall, the horizontal one on a taller one. Of lines
    that split the windows the same way, the one that crosses the least
    counts.
  - **Windows in front float out of a cut.** A window a line crosses
    further than that doesn't stop it when it's in front of a window on
    each side of the line that it overlaps. The cuts are found without
    it. A window behind others on either side still stops the line. Of
    the lines that work, the one that sets aside the fewest windows
    wins, then the one that crosses the least.
- **Place the cuts.** A line goes halfway between the facing edges of
  the two groups, then to the nearest step inside the area, never on
  its border.
- **Join neighbors, snap the rest.** Windows on the two sides of a cut
  meet at it. Once the layout has a cut, the windows that reach furthest
  toward an edge of the display go to that edge too, so no column or row
  keeps an empty strip. A window reaches furthest when its edge is within
  half a step of the furthest one in its area. Every other edge moves to
  the nearest step, and the window fills the region its edges make, at
  least one step each way, with the gap. With no cut, nothing goes to the
  edges: a lone window in the left half stays there, and keeps a margin
  of more than half a step.
- **Overlapping windows.** Windows that no line splits share an area.
  Each snaps its own edges as above, so a window that nearly fills the
  area fills it, and a small one stays small, lined up on the steps.
  They keep their order front to back. A window can end hidden behind a
  bigger one.
- **Windows that don't fit their area float.** A window whose area would
  make it less than half, or more than twice, its own width or height
  floats, and the cuts are found again without it, until no more float.
  A small window wedged between two others doesn't take a thin strip,
  and one left in empty space isn't blown up to fill it. When every
  window would float, none does.
- **A floating window** doesn't move, and stays in front, as a left-out
  app's window does.
- **A smallest size for an app:** a cut that would make the window of an
  app with `minWidth` or `minHeight` smaller than that, rounded up to
  whole steps, moves away from it, as long as the window on the other
  side keeps at least `minCell`. Otherwise the cut stays where it fell.
- **Repeatable.** A layout that's already tidy doesn't move: a window
  already at its frame, with the gap, is left untouched. A window that
  won't take its frame ends as with Place Window.

Cutting an area into parts with straight lines works the same on every
platform. Examples on a 32:9 display, 3840 by 1080 points, with 36 steps
of about 107 points across:

- A terminal from 0 to 1300 points and a browser from 1200 to 2600:
  the line crosses each by 50 points, so they split, and meet at the
  step nearest 1250, at 1280.
- A 700 point notes window with 400 points over a browser: the line
  would cross it by more than a step, and it's in front of the browser
  only, so the two share an area. The browser fills it, and the notes
  window snaps its own edges and stays on top.
- Three windows roughly in thirds, the left one 300 points from the
  display's left edge: they meet at two cuts, and the left one goes to
  the edge.

#### `window.undo`

Spec v24. Undo Layout has no fields. It puts back the frames the
windows had before the last Tidy Windows or Arrange Windows on the
focused window's display. Focus doesn't change.

- **One level, as a toggle.** Pressed again, it puts back the frames
  the tidy or arranged layout gave them, as Fill does.
- **One for each display.** A new Tidy Windows or Arrange Windows there
  replaces that display's undo. It isn't kept for each Space or
  desktop, and it only moves windows on the current one.
- **Windows that changed since** stay where they are: a window moved or
  resized since the layout, or since the last undo. A closed window is
  skipped, and a new one isn't touched. With nothing to put back, the
  action fails with the alert sound ("Nothing to undo."), as Focus
  Window does.
- **Not kept when the app quits.** The app keeps no state but the
  config file.
- **A window pinned in place** since the layout stays where it is
  (spec v25).
- Only Tidy Windows and Arrange Windows set it. Fill restores on its
  own.

#### `window.pin`

Spec v25. Pin Window turns a pin on or off for the focused window. A pin
has two parts:

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `pin` | `space`, `position`, `both` | `both` | What to pin: the window's Space or desktop, its place, or both. |

- **Pinned to its Space** (Windows: its desktop): [Send to
  Space](#spacesend) and [Follow to Space](#spacefollow) fail for the
  window, as [A pinned window](#window-actions) says. The pin only stops
  this app's actions. Mission Control and Task View can still move the
  window; the app doesn't fight the platform.
- **Pinned in place:** Fill, Place Window, Move Window, Resize Window,
  and Swap Window, as the focused window or the one swapped with, fail
  for the window. [Tidy Windows](#windowtidy) and [Arrange
  Windows](#windowarrange) never move it, and [Undo Layout](#windowundo)
  leaves it alone. Dragging it with the mouse still works, and it stays
  pinned where you leave it.
- **A toggle:** when the window already has every part `pin` names,
  Pin Window takes those parts off. Otherwise it adds them. So
  `window-pin` on a window pinned in place only pins its Space too, and
  pressed again unpins both.
- **Pins aren't in the config.** A window has no name that lasts after
  it closes, so a pin lasts until the window closes, its app quits, or
  this app quits.
- With no focused window, the action fails, as any window action does.
- A [border](#borders-and-dimming) shows which windows are pinned, when
  borders are on.

**The edge strip.** How Tidy Windows and Arrange Windows treat a window
pinned in place on their display:

- **A pinned window that covers a side** of the usable area, to within
  one step, takes a strip from its far edge to that edge, rounded out to
  a step. It covers a side when it reaches that edge, within one step,
  and runs its whole length, within one step at each end. Tidy Windows
  and Arrange Windows lay out the rest of the usable area, which is
  still a rectangle, as they already leave out the menu bar, the Dock
  and the taskbar.
- **Strips are taken one at a time,** in the order the windows were
  pinned. Each window is tested against the area left after the strips
  before it. So a pin down each side leaves the middle, and a pin down
  the left with one along the bottom leaves the top right.
- **Any other pinned window floats:** it doesn't move, and the others
  are laid out as if it weren't there, so some can end up behind it.
- A window pinned only to its Space takes part in both as any window
  does.

```
┌────────┬───────────────────────────────┐
│        │                               │
│ pinned │   Tidy and Arrange lay out    │
│  chat  │   the other windows here      │
│        │                               │
└────────┴───────────────────────────────┘
```

#### `window.focus`

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `target` | `left`, `right`, `up`, `down`, `next`, `previous`, `first`, `last` (the last two from spec v6), `recent` (spec v13), or an integer from 1 (spec v11) | required | Which window to focus. |
| `scope` | `all`, `display` | `all` | Spec v10. `all`: windows on every display. `display`: only the windows on the focused window's display. |

- **`direction`** is the old name of `target`, from before spec v11. It
  still loads and takes the same values. An action with both is
  `conflicting-fields`. When an app saves a file, it keeps the name the
  file uses, as with `window.maximize`, and a new action gets `target`.
- **Candidates** are the standard windows and, from spec v21, the
  [dialogs](#dialogs), that are visible and aren't minimized,
  on the current Space or desktop of every display. Panels, the Guide and
  the app's own windows are skipped, and so are the windows of an app
  with `"focus": false` in [`windows.apps`](#windows) (spec v15). The
  focused window is still where a direction starts when its app is left
  out, but it isn't in the order,
  so `next` and `previous` from it go to the first and the last
  candidate.
- **Only windows you can see count** (spec v12). A candidate's visible
  part is its frame minus every candidate in front of it, on any display.
  A candidate counts only when its visible part holds a square
  `windows.minVisible` points on a side (20 by default). A window hidden
  behind others, or showing only a thin strip, is skipped by every
  `target` but `recent`. The focused window always counts.
- **With `"scope": "display"`** (spec v10), the candidates are only those
  on the focused window's display: the display that holds the largest
  part of it. With no focused window, the display of the candidate in
  front of the others. Every `target` then stays on that display, and
  the order below is that display's. Windows on other displays still
  hide the ones behind them.
- **A direction** (spec v12) looks at the part of each candidate's
  visible part that lies past the focused window's center in that
  direction. A candidate with no such part isn't there. Of the rest:
  - A candidate is **in line** when that part shares at least
    `windows.minVisible` points with the focused window across the
    direction: some of the same height for `left` and `right`, some of
    the same width for `up` and `down`. Candidates in line come first.
  - Of those in line, the nearest wins: the smallest gap from the
    focused window's edge on that side to the near edge of that part, or
    no gap when they overlap. Gaps within `windows.tieTolerance` points
    (2 by default) count as the same. Then the one that shares more,
    then the one whose center is nearest the focused window's center
    across the direction, then the one in front.
  - With none in line, the window whose center is nearest the focused
    window's center wins, among those within 45° of that direction,
    measured to the center of that part. A tie goes to the one in front.
  - With none, the action fails ("No window to the left.").
  - So a window inside a larger one goes to the larger one in every
    direction, and a window directly below a wide one is found even when
    its center is far to the side.
- **The order** of the candidates is fixed (spec v12; before, by center,
  left to right first): by display, left to right, then in rows, as text
  reads. Each window's place is the top left corner of the box around
  its visible part. The highest window starts a row, and every window
  whose top is within `windows.rowTolerance` points of that one's (20 by
  default) joins it. Rows go top to bottom, and each row goes left to
  right. The same windows in the same places always give the same
  order, whatever was focused last. A window that becomes hidden leaves
  the order, and the ones after it move up.
- **`next` and `previous`** go through the candidates in that order. They
  wrap at the ends.
- **`first` and `last`** (spec v6) focus the first and the last candidate
  in that order: the top left and the bottom right window. On a window
  that is already there, nothing happens, and that isn't a failure.
- **A number** (spec v11) focuses the candidate at that place in the
  order, counting from 1, so `1` is `first`. In a grid of three columns
  and two rows, `2` is the top middle window. It works as `first` and
  `last` do. Past the last candidate, the action fails ("No window 5.
  There are 3.").
- **`recent`** (spec v13) focuses the window used before: the first
  window in the [focus history](#window-actions) that is a candidate and
  isn't the focused window. Whether you can see it doesn't matter, so it
  can be behind other windows; `scope` still applies. The window that
  had focus becomes the one used before, so pressing again goes back.
  When the window used before was closed or minimized, it's the one used
  before that. When the history has no window that counts, as right
  after the app starts, it's the candidate in front of the others, after
  the focused window. With none, the action fails ("No window used
  before.").
- **On another Space** (spec v13): on the Mac, the window used before
  can also be on another Space. Focusing it moves to that Space, as the
  app switcher does. On Windows, a window on another virtual desktop
  counts when the app can bring it forward. Every other `target` only
  sees the current Space or desktop.
- **With no focused window** (spec v5), or no app in front, `first`,
  `last` and numbers work as always, `recent` focuses the first
  candidate in the history, and every other `target` focuses the
  candidate in front of the others. With no candidate, the action fails
  ("No window to focus.").

#### Dialogs

Spec v21. Many apps' Settings windows are dialogs, so they can be
reached as windows can, but never change places or size with them.

- **What a dialog is.** On the Mac: a window whose accessibility subrole
  is dialog. On Windows: a top-level window with an owner that is
  visible, enabled, has a caption and isn't a tool window. Tooltips,
  menus, palettes and owned windows with no caption aren't dialogs, and
  are never candidates.
- **Where a dialog counts:** as a candidate for every `target` of Focus
  Window, as an item of Recent Windows, as a window Use Application
  returns to, and in the focus history when it takes focus.
- **Where it doesn't:** a dialog is never a candidate for Swap Window, an
  item of a list that swaps, or a window Arrange Windows counts or
  moves. It still covers the windows behind it.
- **With a dialog focused,** Swap Window and choosing in a list that
  swaps move nothing and fail with the alert sound ("A dialog is left out
  of Swap Window."). Arrange Windows treats it as a left-out app's
  window: its display is still the one arranged, and the candidate in
  front of the others there counts as the focused one. Fill, Minimize,
  Place, Move and Resize Window work on it as on any window.
- **A window a dialog blocks** (Windows): a window that a modal dialog of
  its own disabled stands aside for that dialog in Focus Window, Recent
  Windows and Use Application, since it can't take input. It's still
  swapped and arranged.

#### `window.swap`

Spec v10. Swap Window trades places with another window: each takes the
other's frame. The focused window keeps focus, so pressed again it goes
on in the same direction.

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `target` | `left`, `right`, `up`, `down`, `next`, `previous`, `first`, `last`, `recent` (spec v13), or an integer from 1 | required | Which window to swap with. |
| `scope` | `all`, `display` | `all` | As for Focus Window: windows on every display, or only on the focused window's display. |

- **Candidates and their order** are Focus Window's, for the same
  `scope`, so a window you can't see is never swapped with (spec v12),
  except by `recent`. An app's `focus` rule doesn't apply here: its
  `swap` rule does (spec v15). A window of an app with `"swap": false`
  is never a candidate, and when the focused window is one, the action
  fails ("Calculator is left out of Swap Window."), with the app's name.
  A [dialog](#dialogs) is never a candidate either (spec v21).
  Its `target` takes the same values, and from spec v11 so does
  Focus Window's.
- **A direction** picks the window Focus Window would focus. With none,
  the action fails ("No window to the left.").
- **`next` and `previous`** are the windows after and before the focused
  one in the order. They wrap at the ends. With no other window, the
  action fails ("No other window to swap with.").
- **`first`, `last` and a number** count in the order. Numbers start at 1
  and count the focused window, so `1` is `first`, and after a swap with
  `2` the focused window is the second. Past the last window, the action
  fails ("No window 5. There are 3."). A target that is the focused
  window does nothing, and that isn't a failure.
- **`recent`** (spec v13) is the window Focus Window's `recent` would
  focus, which can be behind other windows, but only on the current
  Space or desktop, since trading frames doesn't bring a window over
  from another one. Since the focused window
  keeps focus, pressing again swaps them back. With none, the action
  fails ("No window used before.").
- **The swap:** each window takes the other's frame as it is, with no
  gap added, across displays too. A window that won't take the size ends
  as close as it allows, as with Place Window, and the action doesn't
  fail. Focus, and which window is in front, don't change.
- **With no focused window**, the action fails, as every window action
  does.
- A `left` swap and then a `right` one put two windows side by side back
  where they were.

### Space actions

Spec v17. A Space on the Mac, a virtual desktop on Windows. Each
platform's UI uses its own word, as the glossary says.

| `type` | UI name | Fields | Does |
| --- | --- | --- | --- |
| `space.switch` | Switch Space (Windows: Switch Desktop) | `target` (required) | Goes to the Space or desktop to the left or right of the current one, or to one by number (spec v22). |
| `space.send` | Send to Space (Windows: Send to Desktop) | `target` (required) | Puts the focused window on the Space or desktop to the left or right, or on one by number, and you stay (spec v20). |
| `space.follow` | Follow to Space (Windows: Follow to Desktop) | `target` (required) | Puts the focused window there as Send to Space does, and you go with it (spec v23). |

#### `space.switch`

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `target` | `left`, `right`, or an integer from 1 | required | Where to go: the Space or desktop to the left or the right of the current one, or the one with that number (spec v22), counting from 1 in the order Mission Control or Task View shows them. |

```json
"desktop-one": { "type": "space.switch", "target": 1 }
```

- **Which display:** the focused window's, the display that holds the
  largest part of it, since you're working from the keyboard there,
  wherever the pointer is. On Windows, and on the Mac with Displays have
  separate Spaces off, every display switches together.
- **With no focused window**, or no app in front, `left` and `right` do
  nothing. That isn't a failure, and no sound plays. A number still
  switches, on the display with the pointer, since an empty desktop is
  where you most often want to leave from (spec v22).
- **Full-screen apps** count as Spaces on the Mac for `left` and
  `right`, each in its place in the order, as they do for the
  platform's own shortcut. **Numbers count desktops only,** as for
  [Send to Space](#spacesend) and the Mac's own Switch to Desktop
  shortcuts: full-screen apps aren't counted.
- **At the first or last Space**, or with only one, `left` and `right`
  move nothing and don't wrap. That isn't a failure, and no sound plays,
  since the platform shows its own bounce, or nothing.
- **A number you're already on** does nothing, with no sound. **A number
  past the last desktop** fails, with the alert sound.
- **Quickly:** an app switches as quickly as the platform allows, and
  skips the sliding animation where it can. How it does that is each
  app's own. When an app can only switch with the animation, it still
  switches: the action never fails for that. To reach a number, an app
  may go one Space at a time, as the Mac app already does when Send to
  Space follows a window.
- **Focus** goes where the platform puts it after a switch, usually the
  window in front on that Space. It counts as a focus change for the
  [focus history](#window-actions).

#### `space.send`

Spec v20.

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `target` | `left`, `right`, or an integer from 1 | required | Where the window goes: the Space or desktop to the left or right of its own, or the one with that number, counting from 1 in the order Mission Control or Task View shows them. |

```json
"to-two": { "type": "space.send", "target": 2 }
```

- **Which window:** the focused one. **Which display:** the one the
  window is on, the display that holds the largest part of it. On
  Windows, and on the Mac with Displays have separate Spaces off,
  desktops span every display.
- **Numbers count desktops only.** On the Mac, full-screen apps aren't
  counted and can't take a window, as with the Mac's own Switch to
  Desktop shortcuts. `left` and `right` skip them too.
- **You stay:** the Space or desktop on screen stays, and focus goes to
  the [window used before](#window-actions) there, or to none. Typing
  never goes to a window you can't see. To go with the window, use
  [Follow to Space](#spacefollow).
- **The focus history** keeps the sent window, so Focus Window's
  `recent` target can go back to it on its new Space.
- **These fail, with the alert sound:** no focused window; a number past
  the last desktop; a window in full screen, or set to show on every
  Space or desktop; a window pinned to its Space (spec v25); or the
  platform refusing the move.
- **Nothing happens, with no sound,** when the window is already there,
  or at the first or last Space for `left` or `right`. It doesn't wrap.
- **However the platform allows:** the platform has no public way to do
  this on the Mac, so how an app moves the window is its own. It may
  slide, or show the other Space for a moment; the action never fails
  for that.
- **`follow`** (spec v20 to v22) is gone. A `space.send` with it is
  `unknown-field`; use `space.follow` for `"follow": true`, and leave it
  out for `false`.

#### `space.follow`

Spec v23. Follow to Space does what Send to Space does, then goes to
that Space or desktop with the window. It has the same field, and the
same rules for which window, which display, numbers, failures and
nothing happening.

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `target` | `left`, `right`, or an integer from 1 | required | Where the window goes, and you with it, as for [Send to Space](#spacesend). |

```json
"with-two": { "type": "space.follow", "target": 2 }
```

- **You go with it:** the app goes to that Space or desktop too, and the
  sent window keeps focus. It counts as a focus change for the
  [focus history](#window-actions).
- **Quickly:** as for [Switch Space](#spaceswitch), an app goes there as
  quickly as the platform allows. It may go one Space at a time.
- **When nothing moves,** because the window is already there or at the
  first or last Space, you stay too, with no sound.

## Contexts

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `id` | string | yes | Name used as a key in a Context Aware action's `variants`. Unique. |
| `apps` | array of strings | yes | App identifiers. Mac: bundle ids. Windows (spec v4): a string ending in `.exe` is an `exe` (file name or full path), and any other is an `appId`, matched as Use Application matches them. A blank string is `bad-app-id` on Windows. |

## Validation

Each rule has an id. Apps should attach the id to each issue they report,
so the fixtures can check that the right rule fired. Messages are each
app's own, in plain sentences.

A config that breaks any **error** rule doesn't load. **Warnings** never
stop a config from loading.

### Errors

| Rule id | The config is rejected when |
| --- | --- |
| `invalid-json` | The file isn't valid JSON. |
| `version` | `version` isn't `1`. |
| `unknown-field` | An object has a field the format doesn't have. |
| `missing-field` | A required field is missing (`version`, `entries`, an entry's `keys` or `title`, a context's `id` or `apps`, an action's `type` or a field its type requires, a `list`'s `type` (spec v18), both fields of a pair where a window action needs one, or both `exe` and `appId` on Windows). |
| `wrong-type` | A field has the wrong kind of value, such as `"version": "1"`. |
| `no-entries` | `entries` is empty. |
| `empty-title` | An entry's title is blank. |
| `bad-keys` | A key path can't be parsed: unknown key or modifier name, or bad syntax. |
| `duplicate-path` | Two entries have the same path, compared case-insensitively. |
| `no-parent` | An entry's parent path has no entry. |
| `parent-is-binding` | An entry's parent is a binding, not a menu. |
| `empty-menu` | A menu (a leader included) has no children. |
| `step-modifiers` | A step key has modifiers. |
| `step-is-runtime-key` | A step key is the cancel or back key. |
| `step-is-repeat-key` | Spec v18. Under a leader with `hold`, a step key is the same as its menu's [repeat key](#held-menus): the leader chord's key for the leader's own keys, such as `CAG+D D`, or its menu's step key below that, such as `CAG+A B B`. Or a held [list](#lists)'s own key is `0` to `9`, such as `CAG+1`, since its items have those keys. |
| `hold-not-leader` | Spec v18. An entry with `"hold": true` isn't a leader: it's a direct binding, or a menu or binding under another menu. |
| `hold-no-modifiers` | Spec v18. A leader with `"hold": true` has a chord with no modifiers, such as `F13`. |
| `list-has-children` | Spec v18. An entry's parent is a [list](#lists). |
| `unknown-list-type` | Spec v18. A `list`'s `type` isn't one of the types in [Lists](#lists). |
| `bad-list-value` | Spec v18. A `list`'s `count` isn't from 1 to 99, or its `spaces`, `scope` or `choose` (spec v19) isn't one of its values. |
| `bad-runtime-key` | `cancelKey` or `backKey` isn't a key name. |
| `same-cancel-back` | The cancel and back keys are the same. |
| `negative-delay` | `hudDelayMs`, `timeoutMs` or `windows.quitOnCloseDelayMs` (spec v16) is negative. |
| `negative-gap` | `windows.gap` is negative. |
| `bad-window-limit` | `windows.maxColumns` or `windows.maxRows` isn't from 1 to 8. Or, from spec v24, an `across` or `down` in `windows.minCell` or in a display's `steps` or `minCell` isn't from 1 to 96. |
| `bad-display-key` | Spec v24. A key in `windows.displays` isn't a width, a lowercase `x` and a height, each a whole number from 1, such as `"3840x1080"`. |
| `negative-window-distance` | `windows.minVisible`, `windows.rowTolerance` or `windows.tieTolerance` is negative (spec v12), or an app's `minWidth` or `minHeight` in `windows.apps` is (spec v24), or `windows.border`'s `width` or `radius` is (spec v25). |
| `bad-color` | Spec v25. A color in `windows.border` isn't `#` and six or eight hex digits, such as `"orange"` or `"#F90"`. |
| `bad-dim` | Spec v25. `windows.dim` is below 0 or above 1. |
| `bad-border-value` | Spec v26. `windows.border`'s `place` isn't `below` or `above`, such as `"under"`. |
| `bad-ui-value` | `theme` or `position` isn't one of its values. |
| `reserved-chord` | A leader or direct binding uses a chord this platform reserves. |
| `undefined-action` | A binding names an action that isn't in `actions` and isn't a [built-in action](#built-in-actions). |
| `unknown-action-type` | An action's `type` isn't one of the types above. |
| `bad-app-mode` | An `application` action's `mode` isn't one of its values. |
| `undefined-context` | A Context Aware variant names a context that isn't in `contexts`. |
| `nested-contextual` | A Context Aware variant or fallback is itself `contextual`. |
| `duplicate-context` | Two contexts share an `id`. |
| `conflicting-fields` | An action has fields that don't go together: both `preset` and `frame`; two of `to`, `by` and `step`; `anchor` with `step`; `widths` without `step`; both `target` and `direction` (spec v11); an entry with both `action` and `list` (spec v18); a `list` with `"choose": "swap"` and `minimized`, `hidden` or `spaces` (spec v19); or, on Windows, both `exe` and `appId`. (Neither of a required pair is `missing-field`.) |
| `other-platform-field` | Windows only: an `application` action has `bundleId`, which only the Mac uses, or `windows` has `quitOnClose` or `quitOnCloseDelayMs`, or an app in `windows.apps` has `quit` (spec v16), or a `windows.recent` list has `hidden` (spec v18). (On the Mac, `exe` and `appId` are `unknown-field`.) |
| `bad-app-id` | Windows only: an `exe` doesn't end in `.exe`, an `appId` is blank, or a context's `apps` has a blank string, or a key in `windows.apps` (spec v15) is blank. |
| `bad-icon` | Windows only: an entry's `icon` is neither a `U+` code point nor a path. |
| `bad-fraction` | A fraction is out of its range, a `frame` runs past the usable area, or `widths` is empty. |
| `bad-window-value` | A window action's `preset`, `direction`, `step`, `anchor`, `layout` or `scope` isn't one of its values, or a `target` (or `direction`) is neither one of its words nor an integer from 1, such as `0` or the string `"2"`. Or Arrange Windows' `count` isn't `"all"` or from 2 to 8, or its `groups` isn't from 1 to 8, or is more than a `count` that's a number. Or Switch Space's `target` is neither `left`, `right` (spec v17) nor an integer from 1 (spec v22), such as `0`, `"up"` or `"2"`. Or Send to Space's or Follow to Space's `target` is neither `left`, `right` nor an integer from 1 (spec v20, v23), such as `0`, `"up"` or `"2"`. Or Pin Window's `pin` isn't `space`, `position` or `both` (spec v25). |
| `unsupported-action` | An action's `type` is in the spec, but this platform's app can't do it yet. |

### Warnings

| Rule id | Reported when |
| --- | --- |
| `unused-action` | No binding uses an action. |
| `unused-context` | No action uses a context. |
| `key-not-on-platform` | An entry uses a key this platform's keyboards don't have. |
| `office-shortcut` | Windows only: a leader or direct binding uses one of the [Office shortcuts](#reserved-chords), such as `Hyper+W`. |
| `retired-setting` | Spec v24. `windows` has `maxColumns` or `maxRows`, which do nothing from spec v24. The subject is the setting's name. |

## Fixtures

`fixtures/manifest.json` lists every fixture and what an app must do with
it:

```json
{
  "file": "invalid/duplicate-path.json",
  "valid": false,
  "errors": [{ "rule": "duplicate-path", "subject": "Hyper+Space A" }],
  "platforms": ["mac", "windows"]
}
```

- `valid`: whether the config must load.
- `errors` (invalid fixtures): the rule that must be reported, and its
  `subject` (the entry path, action id or context id) when it has one.
  Each invalid fixture breaks exactly one rule, because a file that fails
  to decode stops at its first problem.
- `warnings` (valid fixtures): the warnings that must be reported. A
  fixture with no `warnings` must load with none.
- `platforms`: which apps the fixture applies to. Leave it out for both.
- Subjects are written as the app writes key paths (`Meh+T`, not
  `ctrl+alt+shift+t`).

Each app's unit tests read the manifest from the `spec/` submodule and run
every fixture for its platform. An app that doesn't report rule ids yet
checks valid against invalid, and subjects where it can.

## Versions

`version` stays `1` in spec v2 to v25. They only add: new action types, new fields,
the optional `windows` object and its settings, new rules, new values for `direction`, what Focus Window does with no focused window, when the alert sound plays, built-in action names, a new name for a type or a field whose old name still loads, which windows Focus Window and Swap Window see and their order (spec v6 and v12), a history of focused windows that the app keeps (spec v13), a family for Spaces (spec v17), held menus and lists, two new entry fields (spec v18), a list field (spec v19), Send to Space (spec v20), numbers for Switch Space (spec v22), Follow to Space (spec v23), and Tidy Windows, Undo Layout, steps, settings for each display and a smallest size for each app (spec v24), and Pin Window, borders and dimming (spec v25). Spec v15 drops `windows.exclude`, from spec v13 and v14, which no released app read; a file with it is `unknown-field`. Spec v23 drops Send to Space's `follow` the same way, while the format is still young: a file with it is `unknown-field`. Spec v24 stops using `windows.maxColumns` and `windows.maxRows`: they still load, with a warning, and an older app that finds neither uses its defaults. Spec v24 also puts Arrange Windows' cells on steps and lets `"count": "all"` go past 8: no field changes meaning. Spec v7 also makes `window.maximize` leave the gap: no field changed meaning, and an old app still reads the file. An app that doesn't know a type rejects the config with
`unknown-action-type`, which says what's wrong. `version` changes only
when an existing field changes meaning, so an old app never reads a new
file the wrong way.

A spec version is a tag in this repo, `spec-v<N>`. Each app pins its
`spec/` submodule to one.

## Planned

Proposals, not rules yet. Each one moves up into the spec, with fixtures,
when it's decided.

- **`Win` and `Super`** as modifier names, the same as `Cmd` on both
  platforms.
- **Inline actions:** a binding's `action` could also be an action
  object, written as Context Aware's variants are, for an action only
  that binding uses: `"action": { "type": "window.swap", "target": 3,
  "scope": "display" }`. It would cover what built-in names can't, such
  as a scope or a custom frame, with no id. Not decided: it needs an
  action form inside the binding in each app's editor.
- **Switch Space to the Space of the window used before.** Spec v22 has
  numbers; this would be one more target word.
- **Built-in names for Move Window**, once its spots (Center, Top Left
  and the others) have names in this spec.
- **⌘Tab as a held leader on the Mac.** The Dock takes ⌘Tab and ⌘⇧Tab
  before other apps' shortcuts. The only known way to stop it is a
  private call whose change outlives the app, even a crash. Not decided:
  test whether the event tap sees ⌘Tab first, then decide between
  `reserved-chord` and support.
- **Keys for the highlighted item in a held menu,** as the app switchers
  have: close or minimize a window, quit or hide an app, without letting
  go.
- **More `choose` values for a list,** such as `close`, `minimize` or
  `quit`, run on the chosen window or its app (spec v19 has `focus` and
  `swap`).
- **Search in a held list,** by typing part of a title.
- **More list types,** such as the running apps, or the windows of the
  app in front.
- **A list of Spaces,** now that Switch Space can go to one by number
  (spec v22).
- **Modifiers on step keys,** so `T` and `Shift+T` can be two entries in
  one menu. See below.

### Modifiers on step keys

A proposal for spec v27. Today only the first chord has modifiers, and a
step key with modifiers is `step-modifiers`. This would let a step key
be a chord too: `CAG+Space T` focuses Terminal and `CAG+Space Shift+T`
opens a new one, with no extra level for the second.

```json
{ "keys": "CAG+Space", "title": "Leader" },
{ "keys": "CAG+Space T", "title": "Terminal", "action": "terminal" },
{ "keys": "CAG+Space Shift+T", "title": "New Terminal", "action": "terminal-new" }
```

**Matching.** A step key matches when its key is pressed and the extra
modifiers held are exactly its modifiers. The extra modifiers are the
ones held, less the leader's modifiers that have stayed down since the
leader. Once a leader modifier is let go, it counts again, as the rule
that held leader modifiers are ignored already says. With `CAG+Space`:

| You do | Matches |
| --- | --- |
| Keep CAG down, press T | `T` |
| Keep CAG down, add Shift, press T | `Shift+T` |
| Let go, press T | `T` |
| Let go, press Shift+T | `Shift+T` |
| Let go, press Ctrl+T | `Ctrl+T` |

So one entry works whether you hold the leader's modifiers or let go of
them, and no leader has to choose a style.

**What would change:**

- **Keys:** the rule "Only the first chord has modifiers" goes, and
  `step-modifiers` is removed. A step key is a key name or a chord, with
  the same names and groups as the first chord. Apps write it the same
  way: `Ctrl+Alt+Shift+T` as `Meh+T`.
- **Duplicates:** paths are compared as chords, so `T` and `Shift+T` are
  different paths, and `Shift+Alt+T` and `Alt+Shift+T` are the same one
  (`duplicate-path`).
- **A leader's own modifier:** a step key with a modifier its leader has
  can only match after you let go of it. That's a warning,
  `step-uses-leader-modifier`, not an error. Under a `Hyper` leader every
  modified step key gets it.
- **The reverse modifier** (`runtime.reverseModifier`): the modifier
  that, with the repeat key, moves a held menu's highlight back. Today
  that's always Shift. It becomes a setting, one modifier name (`Shift`,
  `Ctrl`, `Alt` or `Cmd`, or one of their other names), default
  `Shift`, so a config can use `Alt` (`Opt` on the Mac) for it. A group
  or anything else is `bad-runtime-key`. When the leader has the reverse
  modifier, it works as Shift does today in a leader that has Shift:
  only the repeat key and Up and Down move the highlight.
- **Held menus:** a step key in a held menu that is the reverse modifier
  with its menu's repeat key is an error, `step-is-reverse-key`, unless
  the leader has that modifier. Any other modified step key moves the
  highlight to its item, as a bare one does.
- **Cancel and Back** (`runtime.cancelKey`, `runtime.backKey`) work
  whatever modifiers are held, so `Shift+Escape` still cancels. A step
  key on either key, with or without modifiers, is still
  `step-is-runtime-key`.
- **Lists:** their items keep the bare keys `1` to `9` and More on `0`.
  Modified digits do nothing in a list.
- **Home:** works as any menu. Its entries are leaders and direct
  bindings, which already have modifiers.
- **Send Shortcut:** no change. Modifiers held for the step key are let
  go before the shortcut is sent, as held leader modifiers already are.
- **The Guide** shows each row's modifiers with its key, and puts `T` and
  `Shift+T` next to each other.
- **The apps' key recorders** take a chord, not a key, for a step.

**Compatibility.** Every config that's valid today stays valid and works
the same. A config that uses a modified step key is `step-modifiers` in
an app on spec v23 or older.

**Decided:**

1. ~~Should a modified step key with no match fall back to the bare
   key?~~ No. `Shift+X` with only `X` in the menu is an error flash, so
   a stray modifier never runs the wrong action.
2. ~~Should the reverse modifier be a setting?~~ Yes,
   `runtime.reverseModifier`, default `Shift`. Configs are likely to use
   `Alt` or `Opt` for it.

**Not decided:**

1. Does the Mac app's event tap see every modified step key? Option with
   a letter types a character on the Mac, but the tap consumes the key
   before any app sees it, so it should. Needs a test on the Mac.

### Decided in spec v26

Using borders from spec v25 every day, the window's shadow made the
bottom edge of each ring a little darker than the rest, since the
shadow falls downward and draws over a ring below the window.

1. ~~Lighten the bottom of the ring to make up for it?~~ No: the shadow
   differs between focused and other windows, between apps, and between
   light and dark mode, so it would never match.
2. ~~Reach over the window, as some border apps do?~~ No: the ring
   would cover the window's edge, such as scroll bars, and its corners
   would have to match each window's radius exactly, which neither
   platform reports.
3. ~~A ring above the window, still outside its frame?~~ Yes, as a
   choice: `place`, `below` or `above`. Above draws over the shadow, so
   the ring is one even color, but the window no longer hides a radius
   that doesn't match: a smaller one leaves thin gaps at the corners, a
   larger one covers a sliver of them. Below stays the default, since
   it's the one tried most.

### Decided in spec v25

Pin Window, borders and dimming started as a proposal on 2026-11-29,
out of the wish to keep a window where it is while Tidy Windows and
Send to Space move others, and to see which window has focus.

1. ~~What does a pin stop?~~ Two parts, a window's Space and its place,
   with `pin` choosing `space`, `position` or `both`, and `both` the
   default. A pin only stops this app's actions: dragging the window,
   Mission Control and Task View still work, so the app never fights the
   platform. An action aimed at a pinned window fails rather than
   moving it, so a pin means the same thing everywhere.
2. ~~Kept in the config?~~ No. A window has no identity that lasts after
   it closes, so a pin lasts as long as the window. A rule for an app
   that's always pinned could come later, in `windows.apps`.
3. ~~How do other windows treat a pinned one?~~ The edge strip. Three
   options were weighed: floating, where others ignore it and may end
   behind it, which can bury windows; a full obstacle, where the layout
   works around its rectangle, which turns a window in the middle into
   a puzzle, the complexity that paused Columns; and the edge strip,
   where a pin covering a whole side takes that strip and any other
   pin floats. The strip keeps the layout area a rectangle and covers
   the likely uses, such as a chat or terminal window down one side of
   a wide display.
4. ~~Several pinned windows?~~ Strips are taken one at a time, in the
   order the windows were pinned, each tested against the area left.
5. ~~How do you see a pin?~~ A ring in another color, as part of
   borders.
6. ~~Draw a ring above the window or below it?~~ Below, kept directly
   under the window it belongs to. A radius that doesn't match only
   thickens the corners, and windows in front cover the ring, which a
   pinned window behind others needs. Both platforms can order a window
   directly below another app's window with public calls. Windows 11's
   own colored border is only 1 pixel wide, and some apps draw their
   own frames, so the Windows app draws rings too. Windows 10 isn't
   supported.
7. ~~Settings?~~ `windows.border` with `width`, `radius`, `focused` and
   `pinned`. Colors are hex, `"#RRGGBB"` or `"#RRGGBBAA"` with
   opacity. Borders are off by default: `width` is `0`. An app can turn
   them off with a `border` rule in `windows.apps`.
8. ~~Dimming?~~ A translucent layer behind the focused window, on each
   display. `windows.dim`, off by default, `0.1` a good start, one
   amount for light and dark mode. It must stay subtle: with tiled
   windows you read the others too.

**The prototype** (Mac repo, branch `prototype/borders`,
`tools/border-preview.sh`) drew both rings and the dimming. macOS kept
every ring directly below its window with public calls, and never
refused. A radius of 16 with the ring stopping at the window's edge
looked right at every width tried. A radius of 8 left a dark smear in
each corner, from the window's shadow over the part of the ring the
window's rounder corner left showing. Reaching 1 point under the window
showed a second thin line through the window's translucent edge. With
dark windows, even dimming of `0.25` was acceptable. Not tried: hiding
while a window moves, Spaces and Mission Control, and a pinned ring
behind other windows.

### Decided in spec v24

Tidy Windows, Undo Layout, steps and the settings for each display
started as a proposal on 2026-11-27, after the Columns proposal was
paused for being too complex. Arrange Windows decides the layout
itself; Tidy Windows takes it from where you put the windows.

1. ~~Overlapping windows: does each fill the area they share, or snap
   its own edges?~~ Each snaps its own edges. Filling would make a small
   window on top, such as notes over a browser, cover the whole area.
   Snapping keeps it small, keeps the action repeatable, and needs no
   rule for which window is the main one.
   There's no special rule for edges near the area's border: plain
   snapping is simpler and easier to predict.
2. ~~Fill or snap only?~~ Neither: windows on the two sides of a cut
   meet at it, and every other edge snaps to the nearest step. Filling
   the display would make windows far bigger than you made them, which
   Fill Toggle and Arrange Windows already do. Snapping only would leave
   gaps between neighbors. This is one rule for every window, the same
   as for overlapping ones. Margins at the display's edges: see 10.
3. ~~How much overlap still counts as split?~~ A quarter of the
   window, at least half a step and at most one step. A quarter alone
   would allow too much on a large window and too little on a small
   one; one step alone would ignore the window's size. On a 57" display
   with 36 steps of about 107 pt, a terminal with 100 pt over a browser
   still splits from it, and a 700 pt notes window with 400 pt over a
   browser shares its area.
4. ~~Steps: one number or two, and how a display is named?~~ Two,
   across and down, guessed from the display's shape, with overrides
   keyed by the display's size in points. A step that suits the width
   can be far too small for the height. Names differ between the
   platforms and two monitors of a model share one, and ids change with
   the port; the size in points is known on both platforms and stays
   put.
5. ~~Undo: how many levels, windows changed since, and after quitting?~~
   One level for each display, as a toggle; windows moved by hand or
   closed since are left alone; forgotten when the app quits. An undo is
   mostly used right away, so a history would add rules for little gain.
6. ~~Arrange Windows on a cluttered screen: past 8?~~ Yes, limited by
   the steps instead: `minCell` takes the place of `maxColumns` and
   `maxRows`, so the limits follow the display's shape, and Arrange
   Windows' cells land on steps, so it and Tidy Windows agree.
7. ~~Names?~~ Tidy Windows, `window.tidy`, built-in name `window-tidy`.
   Undo Layout, `window.undo`, built-in name `window-undo`; the Guide
   and Help say "press again to redo". Snap Windows would clash with
   Snap on Windows, Clean Up is Mac wording, and Align Windows sounds
   like edges only. "Layout" covers both actions it undoes, and
   `window.undo` leaves room for Place Window and Move Window to join.
8. ~~A minimum size for each app?~~ Yes, `minWidth` and `minHeight` in
   `windows.apps`, in points, rounded up to steps. The paused Columns
   proposal used the same names.

9. ~~A window across the middle?~~ It floats out of the cut, when it's in
   front of windows on both sides. The first preview, on a 43" 16:9
   display, had Chrome in the left half, three windows in the right
   half, and Claude in front across the middle: with no way past it, no
   line split anything, and the halves under it went unseen.
10. ~~A margin at the display's edge, in a layout with cuts?~~ It
    closes. The second preview had three rough columns, and the right
    one started 161 pt below the top: the margin was more than half a
    step, so it stayed, an empty strip the other columns didn't have.
    Without a cut, a lone window still keeps its margin.
11. ~~A small window wedged between two others?~~ It floats when its
    area would be less than half its width or height. The third preview
    had Calculator between Chrome and Safari, with no rule leaving it
    out: it got a strip one step tall across the whole column. A setting
    isn't needed for it; `"arrange": false` still leaves an app out
    altogether.
12. ~~Does a floating window snap?~~ No, it stays exactly where it is.
    Snapping to steps of 320 by 177 points turned Calculator's 230 by
    408 into 312 by 347, a big change for a small window, and one an
    app may refuse. It's also what you'd expect of a window left out.
13. ~~A small window left in empty space?~~ It floats when its area
    would be more than twice its width or height, the other half of 11.
    The fourth preview had Calculator in the space between Chrome and
    Safari, and it would have grown to 952 by 524 points. Windows that
    are part of the layout changed by about 1.2 times at most.

**Preview results,** 2026-11-27, on a 43" 16:9 display (3840 by 2160
points, 12 by 12 steps), with `tools/tidy-preview.sh` on the Mac repo's
branch `prototype/tidy-preview`:

- Six real runs: a tidy layout under floating windows, three rough
  columns with stacks, the same with a small window wedged in or left in
  empty space, and two rows. After the fixes in 9 to 13, each came out
  as expected. A layout that's already tidy doesn't move.
- Applied for real, every window took the frame it was asked for:
  Ghostty, Claude, Rex and two Chrome windows.
- Not tried yet: a 32:9 display with 36 steps across, and the laptop.

### Decided in spec v2

1. ~~How does a config name an app on both platforms?~~ One config file
   per platform (see [The file](#the-file)).
2. ~~One `version` or two?~~ One. See [Versions](#versions).
3. ~~What does an app do with a type it can't do?~~ It's an error on that
   platform, `unsupported-action`. With one config per platform, a file
   never needs the other platform's actions.

### Decided in spec v4

1. ~~Windows app identity?~~ `exe` (a file name or full path) or `appId`
   (an AppUserModelID), exactly one. See [Actions](#actions).
2. ~~Windows reserved chords?~~ `Cmd+L` and Ctrl+Alt+Delete are reserved.
   The Office shortcuts are a warning, `office-shortcut`, since the app
   catches them first while it runs. See [Reserved chords](#reserved-chords).
3. ~~Windows icons?~~ A Segoe Fluent Icons code point (`U+E756`) or a file
   path. Names would need a table both apps ship; code points don't.

### Open questions

None.
