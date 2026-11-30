# Spec changelog

Tags are `spec-v<N>`. Each app repo pins its `spec/` submodule to one.

## spec-v26

- **Where a border sits** (`windows.border.place`): `below`, the
  default and the only choice in spec v25, or `above` its window. Above
  draws over the window's shadow, so the ring is one even color; the
  window no longer hides a corner radius that doesn't match. The ring
  stops at the window's edge either way.
- New rule `bad-border-value`: a `place` that isn't `below` or `above`.
  `version` stays `1`.
- `config.schema.json` adds `place`. The title says spec v26.
- 190 fixtures (33 valid, 157 invalid). `valid/window-border-place.json`
  and `invalid/windows-border-place.json` are new.
- Modifiers on step keys, proposed as spec v26, is now proposed as spec
  v27.
- Not yet supported by either app.

## spec-v25

- **Pin Window** (`window.pin`): pins the focused window to its Space or
  desktop, its place, or both, the default, with `pin`. Pressed again,
  it unpins. A window pinned to its Space makes Send to Space and Follow
  to Space fail. A window pinned in place makes Fill, Place, Move,
  Resize and Swap Window fail, and Tidy Windows, Arrange Windows and
  Undo Layout leave it alone. Pins aren't in the config: they last as
  long as the window.
- **The edge strip:** a window pinned in place that covers a whole side
  of the usable area takes that strip, and Tidy Windows and Arrange
  Windows lay out the rest. Strips are taken one at a time, in the order
  the windows were pinned. Any other pinned window floats.
- **Borders** (`windows.border`): rings around the focused window and
  pinned ones, each kept directly below its window, with `width`,
  `radius`, `focused` and `pinned`. Colors are hex, `"#RRGGBB"` or
  `"#RRGGBBAA"`. Off by default: `width` is `0`. A `border` rule in
  `windows.apps` turns them off for an app.
- **Dimming** (`windows.dim`): a translucent layer behind the focused
  window, from `0`, off and the default, to `1`.
- Built-in names `window-pin`, `window-pin-space`,
  `window-pin-position` and `window-pin-both`.
- New rules `bad-color` and `bad-dim`. `negative-window-distance` also
  covers the border's `width` and `radius`, and `bad-window-value`
  covers `pin`. `version` stays `1`.
- `config.schema.json` adds the action and the new settings. The title
  says spec v25.
- 188 fixtures (32 valid, 156 invalid). `valid/window-pin.json`,
  `valid/window-border-defaults.json`,
  `invalid/windows-border-color.json`,
  `invalid/windows-border-color-short.json`,
  `invalid/windows-border-width.json`,
  `invalid/windows-border-field.json`, `invalid/windows-dim-range.json`,
  `invalid/windows-app-border-type.json`,
  `invalid/window-pin-value.json` and
  `invalid/builtin-window-pin-all.json` are new.
- Modifiers on step keys, proposed as spec v25, is now proposed as spec
  v26.
- Not yet supported by either app.

## spec-v24

- **Tidy Windows** (`window.tidy`): you put windows roughly where you
  want them, and it snaps them into the columns and rows their places
  suggest, on the focused window's display. It finds the straight cuts
  that split the windows, with a little overlap allowed, places each on
  a step, joins neighbors at each cut, and snaps every other edge to a
  step. Windows in front of both sides of a cut, and windows that would
  end under half or over twice their size, float and don't move. It has
  no fields.
- **Undo Layout** (`window.undo`): puts back what the last Tidy Windows
  or Arrange Windows moved on that display, and pressed again puts the
  layout back. One level for each display, kept while the app runs.
  Windows changed since are left alone. It has no fields.
- **Steps** cut each display's usable area into equal parts: 12 on the
  short side, and 12 on the long side for each whole time the short side
  fits into it, so 12 by 12 on 16:9, 24 by 12 on 21:9 and 36 by 12 on
  32:9.
- **`windows.displays`**: settings for each display, keyed by its size
  in points, such as `"3840x1080"`, with `steps` and `minCell`.
- **`windows.minCell`** (default 6 by 6 steps) takes the place of
  `windows.maxColumns` and `windows.maxRows`. Those still load, with the
  new `retired-setting` warning, and do nothing. An app drops them when
  it saves. `version` stays `1`.
- **Arrange Windows** takes its limits from `minCell`, so
  `"count": "all"` can go past 8, and its cells land on steps.
- **`minWidth` and `minHeight`** in `windows.apps`: the smallest size, in
  points, Arrange Windows and Tidy Windows give an app's windows.
- Built-in names `window-tidy` and `window-undo`.
- New rule `bad-display-key`. `bad-window-limit` also covers `across`
  and `down`, from 1 to 96, and `negative-window-distance` covers
  `minWidth` and `minHeight`.
- `config.schema.json` adds the two actions and the new settings. The
  title says spec v24.
- 178 fixtures (30 valid, 148 invalid). `valid/window-arrange.json` uses
  `minCell` in place of `maxColumns` and `maxRows`.
  `valid/window-tidy.json`, `valid/window-retired-limits.json`,
  `invalid/windows-display-key.json`,
  `invalid/windows-display-steps-zero.json`,
  `invalid/windows-display-unknown-field.json`,
  `invalid/windows-min-cell-too-big.json`,
  `invalid/windows-min-cell-type.json`,
  `invalid/windows-min-cell-no-down.json`,
  `invalid/windows-app-min-width.json`, `invalid/window-tidy-field.json`
  and `invalid/builtin-window-tidy-2.json` are new.
- Modifiers on step keys, proposed as spec v24, is now proposed as spec
  v25.
- Not yet supported by either app.

## spec-v23

- **Follow to Space** (`space.follow`, Windows: Follow to Desktop): puts
  the focused window on another Space or virtual desktop, as Send to
  Space does, and goes there with it. Its only field is `target`, as for
  `space.send`.
- **Send to Space loses `follow`.** It always stays. A `space.send` with
  `follow` is `unknown-field`: use `space.follow` for `"follow": true`,
  and leave it out for `false`. The format is still young, so `version`
  stays `1`, as when spec v15 dropped `windows.exclude`.
- Built-in names `space-follow-left`, `space-follow-right`, and
  `space-follow-` and a number from 1, such as `space-follow-2`. The
  naming rule doesn't change: each type's other fields have their
  defaults, and now neither type has another field.
- `config.schema.json` adds `space.follow` and drops `follow` from
  `space.send`. The title says spec v23.
- 167 fixtures (28 valid, 139 invalid). `valid/space-send.json` drops
  `follow`. `invalid/space-send-follow-string.json` is now
  `invalid/space-send-follow.json`, `unknown-field`. `valid/space-follow.json`,
  `invalid/space-follow-no-target.json`,
  `invalid/space-follow-target-zero.json`,
  `invalid/space-follow-target-string.json`,
  `invalid/space-follow-send.json` and
  `invalid/builtin-space-follow-0.json` are new.
- Modifiers on step keys, proposed as spec v23, is now proposed as spec
  v24.
- Supported by the Mac app from 0.6.0, which pins spec-v23. Not yet
  supported by the Windows app.

## spec-v22

- **Switch Space by number** (`space.switch`, Windows: Switch Desktop):
  `"target": 1` goes to the first Space or virtual desktop, as
  `space.send` already could with `follow`.
  - Numbers count desktops only, from 1. On the Mac, full-screen apps
    aren't counted, as with Send to Space and the Mac's own Switch to
    Desktop shortcuts. `left` and `right` still count them.
  - A number works with no focused window, on the display with the
    pointer, so you can leave an empty desktop. `left` and `right` still
    do nothing there.
  - A number past the last desktop fails with the alert sound. The one
    you're on does nothing, with no sound.
  - An app may reach a number one Space at a time, as the Mac app does
    when Send to Space follows a window.
- Built-in names `space-switch-` and a number from 1, such as
  `space-switch-1`.
- A `target` that isn't `left`, `right` or an integer from 1 is
  `bad-window-value`, as before for anything but the two words.
- `version` stays `1`. A config with a number is `bad-window-value` in
  an app on spec v21 or older.
- `config.schema.json` takes a number for `space.switch`. The title says
  spec v22.
- 161 fixtures (27 valid, 134 invalid). `valid/space-switch.json` adds a
  number and `space-switch-3`. `invalid/space-switch-target-number.json`
  is now `invalid/space-switch-target-zero.json`, and
  `invalid/space-switch-target-string.json` and
  `invalid/builtin-space-switch-0.json` are new.
- Modifiers on step keys, proposed as spec v22, is now proposed as spec
  v23. Switch Space to the window used before stays under Planned.
- Supported by the Windows app from 0.6.0, which pins spec-v22, and by
  the Mac app from 0.5.4.

## spec-v21

- **Dialogs are candidates** for Focus Window and Recent Windows, the
  window Use Application returns to, and in the focus history. Before,
  only standard windows were.
- They are never candidates for Swap Window, a list that swaps, or
  Arrange Windows. With one focused, the first two fail with the alert
  sound and Arrange Windows leaves it out.
- On Windows a dialog is an owned, visible, enabled window with a caption
  that isn't a tool window. A window that one disabled stands aside for
  it in Focus Window, Recent Windows and Use Application.
- No field, rule or fixture changes. Modifiers on step keys, proposed as
  spec v21, is now proposed as spec v22.

Support: the Mac app has taken dialogs this way since 0.5.2, and runs
its fixture tests against spec-v22 from 0.5.4.
The Windows app from 0.6.0, which pins spec-v22.

## spec-v20

- **Send to Space** (`space.send`, Windows: Send to Desktop): puts the
  focused window on the Space or virtual desktop to the left or right
  of its own, or on one by number with `"target": 2`.
  - `"follow": true` goes there with the window; `false`, the default,
    stays, and focus goes to the window used before on this Space.
  - Numbers count desktops only, from 1, on the window's display. On the
    Mac, full-screen apps aren't counted and can't take a window.
  - Fails with the alert sound with no focused window, a number past the
    last desktop, a full-screen window or one on every Space, or when the
    platform refuses the move. Already there, or `left` or `right` at the
    end, does nothing, with no sound.
  - How an app moves the window is its own, since the Mac has no public
    way; it may slide.
- Built-in names `space-send-left`, `space-send-right`, and
  `space-send-` and a number from 1, all with `follow` off.
- A `target` that isn't `left`, `right` or an integer from 1 is
  `bad-window-value`; none is `missing-field`. A `follow` that isn't a
  boolean is `wrong-type`.
- `version` stays `1`.
- `config.schema.json` has `space.send`. The title says spec v20.
- 159 fixtures (27 valid, 132 invalid). `valid/space-send.json`,
  `invalid/space-send-no-target.json`,
  `invalid/space-send-target-zero.json`,
  `invalid/space-send-target-up.json`,
  `invalid/space-send-target-string.json`,
  `invalid/space-send-follow-string.json` and
  `invalid/builtin-space-send-0.json` are new.
- Supported by the Mac app, and by the Windows app from 0.5.0, which
  pins spec-v20.

## spec-v19

- **`choose` on a list:** what choosing an item does. `focus`, the
  default, goes to its window as in spec v18. `swap` trades places with
  it as Swap Window does, and the focused window keeps focus.
  - A swap list holds the windows on the current Space or desktop that
    aren't minimized or hidden, without those of apps with
    `"swap": false`.
  - The focus history doesn't change, so choosing again right away swaps
    the same two windows back.
  - `minimized`, `hidden` and `spaces` with `"choose": "swap"` are
    `conflicting-fields`; another `choose` value is `bad-list-value`.

## spec-v18

- **Held menus:** `"hold": true` on a leader makes its menu, and every
  menu under it, work while the leader's modifiers are held, as ⌘Tab and
  Alt+Tab do.
  - The highlight starts on the first item.
  - The repeat key (the key that opened the menu) moves it on. Shift
    with the repeat key moves it back, unless Shift is in the leader.
  - Down and Up move it too, unless an item uses that key.
  - A binding's key moves the highlight there; a menu's key opens that
    menu at once.
  - Letting go of the first modifier chooses the highlighted item. A
    menu chosen that way goes on as an ordinary menu.
  - Every held menu starts with Cancel, which has no key.
  - Key repeats don't move the highlight.
  - No `timeoutMs` while held. `hudDelayMs` still applies, and letting
    go before the Guide appears chooses with no Guide.
  - An app must notice a missed key-up within 200 ms.
- **Lists:** `list` on a menu makes the app fill it when it opens. The
  first type is `windows.recent`, Recent Windows.
  - It holds the windows used last, most recent first, with
    `count` (9 by default, up to 99), `minimized`, `hidden` (Mac only),
    `spaces` (`all` or `current`) and `scope` (`all` or `display`).
  - Items have keys 1 to 9 on pages of 9, and `0` is More.
  - In a held list, Cancel is the focused window.
  - Choosing a window brings it back from minimized, hidden or another
    Space, and puts it first in the focus history at once.
- On Windows, a held leader can be `Alt+Tab`, and replaces the Windows
  switcher while the app runs, except over apps running as administrator
  and on the secure desktop.
- New errors:
  - `step-is-repeat-key`: a key under a held leader equals its menu's
    repeat key, such as `CAG+D D` with `hold`, or a held list's key is a
    digit.
  - `hold-not-leader`
  - `hold-no-modifiers`
  - `list-has-children`
  - `unknown-list-type`
  - `bad-list-value`
- An entry with both `action` and `list` is `conflicting-fields`. A
  list with no `type` is `missing-field`. `hidden` on Windows is
  `other-platform-field`.
- Planned: ⌘Tab as a held leader on the Mac, keys for the highlighted
  item, search in a held list, more list types.
- `version` stays `1`.
- `config.schema.json` has `hold` and `list`. The title says spec v18.
- 148 fixtures (25 valid, 123 invalid). `valid/held-menus.json` and 16
  invalid fixtures are new: `hold-on-child`, `hold-on-direct-binding`,
  `hold-no-modifiers`, `hold-wrong-type`, `step-is-repeat-key`,
  `step-is-repeat-key-nested`, `list-repeat-key-digit`,
  `list-has-children`, `list-with-action`, `list-type-unknown`,
  `list-type-missing`, `list-count-zero`, `list-count-too-big`,
  `list-spaces`, `list-unknown-field` and `win-list-hidden` (Windows
  only). The manifest says `v18`.
- Supported by the Mac app, and by the Windows app from 0.5.0, which
  pins spec-v20.

## spec-v17

- **Switch Space** (`space.switch`, Windows: Switch Desktop): goes to
  the Space or virtual desktop to the left or right of the current one,
  with `"target": "left"` or `"right"`, as quickly as the platform
  allows, on the focused window's display. With no focused window, or
  at the first or last Space, nothing happens, and that isn't a failure.
  Full-screen apps count as Spaces on the Mac.
- Built-in names `space-switch-left` and `space-switch-right`.
- A `target` that isn't `left` or `right` is `bad-window-value`; none is
  `missing-field`.
- `version` stays `1`.
- `config.schema.json` has `space.switch`. The title says spec v17.
- 131 fixtures (24 valid, 107 invalid). `valid/space-switch.json`,
  `invalid/space-switch-no-target.json`,
  `invalid/space-switch-target.json`,
  `invalid/space-switch-target-number.json` and
  `invalid/builtin-space-switch-up.json` are new.
- Supported by the Mac app, and by the Windows app from 0.5.0, which
  pins spec-v20.

## spec-v16

- **Quit on close** (Mac only): `windows.quitOnClose`, `false` by
  default, quits an app when its last window closes. It never quits
  Finder or the Mac app itself, an app that hasn't shown a window, a menu
  bar or background app, or an app with a minimized window, one on
  another Space, or one that's hidden.
- **`windows.quitOnCloseDelayMs`** (Mac only), `500` by default: how long
  after a window closes the app's windows are counted. Negative is
  `negative-delay`.
- **`quit`**, a fourth rule in `windows.apps`, `true` by default.
  `false` keeps the app open with Quit on close on. It also keeps apps
  inside that app's bundle. The Mac app writes all four rules for each
  listed app.
- On Windows, `quitOnClose`, `quitOnCloseDelayMs` and `quit` are
  `other-platform-field`.
- `version` stays `1`.
- `config.schema.json` has `windows.quitOnClose`,
  `windows.quitOnCloseDelayMs` and the `quit` rule. The
  title says spec v16.
- 126 fixtures (23 valid, 103 invalid). `valid/quit-on-close.json`,
  `invalid/quit-on-close-type.json`,
  `invalid/quit-on-close-negative-delay.json` and
  `invalid/windows-app-quit-type.json` (Mac only),
  `invalid/win-quit-on-close.json`, `invalid/win-quit-on-close-delay.json`
  and `invalid/win-app-quit.json` (Windows only) are new.
- Supported by the Windows app from 0.5.0, which pins spec-v20. Its
  fields are Mac only: the Windows app reports them as
  `other-platform-field`.

## spec-v15

- **`windows.apps`**, rules for each app's windows, keyed by app id:
  `focus`, `swap` and `arrange`, each `true` by default. `false` leaves
  the app's windows out of Focus Window, Swap Window or Arrange Windows.
  The rules are separate, so Calculator can take part in Focus Window
  and stay out of Arrange Windows.
- **Swap Window** reads `swap`, not `focus`, and never moves a window of
  an app with `"swap": false`, as the window swapped with or as the
  focused one. From such a window it fails ("Calculator is left out of
  Swap Window.").
- **`windows.exclude` is gone.** No released app read it, so nothing
  loads it in its place: a file with it is `unknown-field`.
- A rule that isn't one of the three is `unknown-field`, one that isn't
  a boolean is `wrong-type`, and on Windows a blank app id is
  `bad-app-id`.
- `version` stays `1`.
- `config.schema.json` has `windows.apps` in place of `windows.exclude`.
  The title says spec v15.
- 119 fixtures (22 valid, 97 invalid). `valid/window-apps.json`,
  `invalid/windows-apps-type.json`, `invalid/windows-app-rule-type.json`
  and `invalid/windows-app-unknown-rule.json` replace the
  `windows-exclude` ones. `invalid/windows-exclude.json` and
  `invalid/win-blank-window-app.json` (Windows only) are new.
- Supported by the Windows app from 0.4.0, which pins spec-v15.

## spec-v14

- **`windows.exclude` is an object with two lists.** `focus` holds the
  apps Focus Window and Swap Window never pick, as the v13 list did.
  `arrange`, new, holds the apps whose windows Arrange Windows never
  counts or moves, so an app such as Calculator can still be focused
  without being arranged. The lists are separate. An array, the v13
  form, still loads as `focus`, and an app writes it back that way.
  `exclude` with another field is `unknown-field`.
- **Arrange Windows** leaves out only `exclude.arrange`. Under v13 its
  windows were Focus Window's candidates, which left out `exclude`. When
  the focused window's app is left out, its display is still the one
  arranged, and the window in front there counts as focused.
- **Clearer wording, same behavior:** `recent` falls back to the window
  in front whenever the history has no window that counts, not only when
  it's empty. With focus on an excluded app's window, `next` and
  `previous` go to the first and the last candidate.
- No field changed meaning for a file that loads under v13, so `version`
  stays `1`.
- `config.schema.json` takes either form for `exclude`. The title says
  spec v14.
- 117 fixtures (22 valid, 95 invalid): `valid/window-exclude.json`,
  `invalid/windows-exclude-arrange-type.json` and
  `invalid/windows-exclude-unknown-field.json` are new.
- Supported by the Windows app from 0.4.0, which pins spec-v15.

## spec-v13

- **`recent`**, a new `target` for Focus Window and Swap Window: the
  window used before the focused one, so two presses go back and forth
  between two windows. It reads a focus history the app keeps while it
  runs, so when the window used before was closed or minimized, it's the
  one before that. Unlike the other targets, it can pick a window you
  can't see. `scope` still applies. With none, the action fails ("No
  window used before.").
- **Across Spaces:** on the Mac, Focus Window's `recent` can go to a
  window on another Space, and the screen moves there. On Windows, to a
  window on another virtual desktop when the app can bring it forward.
  Swap Window's `recent` stays on the current Space or desktop.
- **Built-in actions** `window-focus-recent` and `window-swap-recent`,
  from the naming rule, with no new rule.
- **`windows.exclude`:** app ids whose windows Focus Window and Swap
  Window never pick, for any `target`. Empty by default, so nothing
  changes for a config without it. A value that isn't an array of
  strings is `wrong-type`; on Windows, a blank one is `bad-app-id`.
- No field changed meaning, so `version` stays `1`.
- `config.schema.json` lists `recent` for `target` and `direction`, and
  the setting. The title says spec v13.
- 114 fixtures (21 valid, 93 invalid): `valid/window-recent.json` and
  `invalid/windows-exclude-type.json` are new.
- Supported by the Windows app from 0.4.0, which pins spec-v15.

## spec-v12

- **Only windows you can see:** Focus Window and Swap Window skip a
  window whose visible part, its frame minus the windows in front of it,
  doesn't hold a square `windows.minVisible` points on a side. That goes
  for every `target`: directions, `next`, `previous`, `first`, `last`
  and numbers.
- **Directions use edges:** a direction looks at the visible part past
  the focused window's center. Windows in line with the focused window
  come first, nearest edge first, with gaps within
  `windows.tieTolerance` points counting as the same. The 45° rule on
  centers is now the fallback for windows not in line. A window inside a
  larger one goes to the larger one in every direction.
- **Order changed:** by display, then in rows as text reads, by the top
  left of each visible part, with tops within `windows.rowTolerance`
  points in one row. Before, by center, left to right and then top to
  bottom, so in a grid `2` was the window below the first one and is now
  the one beside it.
- **Three settings** in `windows`: `minVisible` (default 20),
  `rowTolerance` (default 20) and `tieTolerance` (default 2), each a
  number from 0. A negative one is `negative-window-distance`.
- No field changed meaning, so `version` stays `1`.
- `config.schema.json` lists the three settings. The title says spec v12.
- 112 fixtures (20 valid, 92 invalid): `valid/window-focus-distances.json`
  and `invalid/negative-window-distance.json` are new.

Support: the Mac app from the commit that pins `spec/` to `spec-v12`. The
Windows app from 0.4.0, which moves its `spec/` to `spec-v15`.

## spec-v11

- **Built-in actions:** a binding can name an action that isn't in
  `actions`, such as `window-place-left-half`, `window-focus-left`,
  `window-swap-2`, `window-fill` or `help`. The names follow one rule:
  the type with hyphens for its dots, then a value of its main field in
  lowercase words joined by hyphens, with every other field at its
  default.
- **Overrides:** an action in `actions` with a built-in name replaces the
  built-in everywhere the config names it, with any type, such as a
  window manager's own command. It isn't a warning.
- **Focus Window's `direction` is now `target`,** which also takes a
  number from 1, as Swap Window's does. `direction` still loads, and an
  app keeps the name the file uses when it saves. Both is
  `conflicting-fields`.
- `undefined-action` now means neither an id in `actions` nor a built-in
  name. `bad-window-value` also covers Focus Window's `target`.
- **Planned:** inline actions in a binding, and built-in names for Move
  Window once its spots have names.
- `config.schema.json`: Focus Window has `target`, with `direction` as its
  old name, and an entry's `action` mentions built-in actions. The title
  says spec v11.
- 110 fixtures (19 valid, 91 invalid): `valid/builtin-actions.json`,
  `valid/builtin-override.json`, `valid/window-focus-target.json`, seven
  `invalid/builtin-*.json` and two `invalid/window-focus-target-*.json`
  are new. `valid/window-focus-ends.json` uses `target`, and
  `valid/window-actions.json` keeps `direction`, the old name.

Support: the Mac app from the commit that pins `spec/` to `spec-v11`. The
Windows app from 0.4.0, which moves its `spec/` to `spec-v15`.

## spec-v10

- **Swap Window:** a new action, `window.swap`, trades place and size
  with another window. The focused window keeps focus. Its `target` is
  `left`, `right`, `up`, `down`, `next`, `previous`, `first`, `last`, or a
  number from 1 in Focus Window's order.
- **`scope` for Focus Window and Swap Window:** `all` (the default, as
  before) or `display`, which keeps them to the focused window's display.
- **The alert sound:** when Focus Window or Swap Window finds no window,
  the app plays the platform's alert sound, when `ui.errorBell` is on.
  Before, `errorBell` was only for a key that isn't bound.
- `bad-window-value` now also covers `scope` and `target`. A `target`
  that's neither a string nor an integer is `wrong-type`.
- `config.schema.json` lists the action and the field, and says spec v10
  in its title.
- 98 fixtures (16 valid, 82 invalid): `valid/window-swap.json`, six
  `invalid/window-swap-*.json` and `invalid/window-focus-scope.json` are
  new.

Support: the Mac app from the commit that pins `spec/` to `spec-v10`. The
Windows app from 0.4.0, which moves its `spec/` to `spec-v15`.

## spec-v9

- **Arrange Windows keeps the focused window where it is.** When the
  cells don't divide evenly over the groups, the focused window stays in
  the column or row its center is in and takes the spare room there, up
  to the whole group. Before, it moved to a roomier cell on the right or
  at the top. With five windows in three columns, it now fills its own
  column.
- **The other windows** keep their order in the rest of the grid. With
  more spare room than the focused window's group has, other groups
  with a single window are on the right or at the top.
- **A group with the focused window** may hold cells of two sizes: with
  eight windows in three columns, the focused window has two thirds of
  its column.
- No change to the file format: the fields, the schema's rules and the
  90 fixtures are the same. `config.schema.json` says spec v9 in its
  title.

Support: the Mac app from the commit that pins `spec/` to `spec-v9`. The
Windows app from 0.4.0, which moves its `spec/` to `spec-v15`.

## spec-v8

- **Arrange Windows:** a new action, `window.arrange`, lays out the
  windows used last, on the focused window's display, in a grid of
  columns or rows, with the gap. Its fields are `count` (2 to 8, or
  `"all"`), `groups` and `layout` (`auto`, `columns`, `rows`).
- **Two settings:** `windows.maxColumns` and `windows.maxRows`, from 1 to
  8, both 2 by default. They limit the grid the action picks by itself.
- **A new rule,** `bad-window-limit`, for a setting out of that range.
  `bad-window-value` now also covers `layout`, `count` and `groups`.
- `config.schema.json` lists the action and the settings.
- 90 fixtures (15 valid, 75 invalid): `valid/window-arrange.json`, five
  `invalid/window-arrange-*.json` and `invalid/window-limit.json` are new.

Support: the Mac app from the commit that pins `spec/` to `spec-v8`. The
Windows app from 0.4.0, which moves its `spec/` to `spec-v15`.

## spec-v7

- **Fill:** `window.maximize` is now `window.fill`, with the UI name
  Fill. Its `toggle` field is the same.
- **Fill leaves the gap:** the window ends one `windows.gap` in from
  every edge of the usable area, as with Place Window. Before, it went
  edge to edge. With a gap of `0` it still does.
- **The old name still loads:** `window.maximize` is read as
  `window.fill`, gap included. An app keeps the name a file uses when it
  saves, and writes `window.fill` for a new action.
- `config.schema.json` lists `window.fill`, and `window.maximize` as its
  old name.
- 83 fixtures (14 valid, 69 invalid): `valid/window-fill.json` and
  `invalid/window-fill-toggle-type.json` are new.

Support: the Mac app from the commit that pins `spec/` to `spec-v7`. The
Windows app from 0.4.0, which moves its `spec/` to `spec-v15`.

## spec-v6

- **First and Last:** `window.focus` takes two new values for
  `direction`, `first` and `last`: the leftmost and the rightmost window.
  They don't need a focused window, and on a window that's already there
  nothing happens.
- **Order changed:** the order `next`, `previous`, `first` and `last`
  share is now by display, left to right, then by window center, left to
  right and then top to bottom. Before, top to bottom came before left to
  right, so stacked windows now come in a different order.
- `config.schema.json` lists `first` and `last`.
- 81 fixtures (13 valid, 68 invalid): `valid/window-focus-ends.json` is
  new.

Support: the Mac app from the commit that pins `spec/` to `spec-v6`. The
Windows app from 0.4.0, which moves its `spec/` to `spec-v15`.

## spec-v5

- **Focus Window with no focused window:** `window.focus` no longer fails
  when the app in front has no focused window, or no app is in front.
  Every `direction` then focuses the candidate window in front of the
  others. With no candidate it fails with "No window to focus."
- No change to the format, the schema or the fixtures.

Support: the Mac app from the commit that pins `spec/` to `spec-v5`. The
Windows app from 0.4.0, which moves its `spec/` to `spec-v15`.

## spec-v4

- **Windows app names:** Use Application and contexts name an app on
  Windows by `exe` (a file name such as `Code.exe`, or a full path) or
  `appId` (an AppUserModelID), exactly one per action.
- **Windows reserved chords:** `Cmd+L` (Win+L), and `Delete` with Ctrl
  and Alt held. The Office shortcuts (Hyper with W, X, P, O, T, D, N, Y,
  L) are a warning, not reserved.
- **Windows icons:** a Segoe Fluent Icons code point (`U+E756`) or a
  file path.
- **New rules, Windows only:** `other-platform-field` (`bundleId` on
  Windows), `bad-app-id`, `bad-icon`, and the warning `office-shortcut`.
  `conflicting-fields` and `missing-field` now cover `exe` and `appId`.
- `config.schema.json` has an `exe` and an `appId` variant of
  `application`.
- **Shared fixtures are now platform-neutral:** the fixtures that used
  `bundleId` only to have an action (35 of them) use `exec` instead, and
  break the same rule as before. `minimal.json` and `warnings.json` bind
  `Meh+T` and `Meh+W` instead of `Hyper+T` and `Hyper+W`, which are Office
  shortcuts on Windows. `valid/spec-example.json`,
  `valid/all-actions.json` and `invalid/bad-app-mode.json` are Mac only;
  `invalid/win-bad-app-mode.json` covers `bad-app-mode` on Windows.
- 80 fixtures (12 valid, 68 invalid), 11 new and Windows only
  (`win-*` and `reserved-chord-win-*`).

Support: the Windows app from the commit that pins `spec/` to `spec-v4`,
and the Mac app from 25a0017, which moves its `spec/` to `spec-v4`. Its
generated schema has the `exe` and `appId` variants (the Mac still reads
only `bundleId`), and its rule-id and writer tests skip the Windows-only
rules and fixtures. Its `swift test` run on a Mac is still to do.

## spec-v3

- **Gap:** a new optional top-level object, `windows`, with `gap` (points,
  default 8). Place Window leaves it between a window and the usable
  area's edges, and between windows placed side by side. Move, Resize and
  Maximize don't use it.
- **New rule:** `negative-gap`.
- `config.schema.json` has the `windows` object.
- 69 fixtures (10 valid, 59 invalid): two valid ones with a gap of 12 and
  of 0, and invalid ones for a negative gap, an unknown field in
  `windows` and a gap that isn't a number.

Support: the Mac app from the commit that moves its `spec/` to
`spec-v3`. The Windows app doesn't exist yet.

## spec-v2

- **Window actions:** `window.maximize`, `window.minimize`, `window.place`,
  `window.move`, `window.resize` and `window.focus`, with every field, its
  range and its default, and the geometry both apps share (coordinates,
  the usable area, fractions, rounding edges, windows that won't resize).
- **New rules:** `conflicting-fields`, `bad-fraction`, `bad-window-value`
  and `unsupported-action`.
- **Decided:** one config file per platform; `version` stays `1`, since v2
  only adds; an action a platform can't do is `unsupported-action`.
- **Location:** `~/.config/unnamed-manager/config.json`, moved up from the
  proposals.
- `config.schema.json` has a variant per window action.
- 64 fixtures (8 valid, 56 invalid): `valid/window-actions.json` uses
  every window action and field, and 18 invalid ones cover the new rules
  and the window fields' missing, unknown and wrong-type cases.
  `unsupported-action` has no fixture until a type exists on one platform
  only.

Support: the Mac app marks the window fixtures pending until S-062 to
S-069 build the actions. The Windows app doesn't exist yet.

## spec-v1

- The Unnamed Launcher 0.2.0 config format, written down for both
  platforms: fields, key syntax, the modifier table for Mac and Windows,
  actions, contexts.
- Every validation rule has an id. Windows reserved chords are still open.
- `config.schema.json` generated from the launcher's `ConfigSchema.swift`.
- 45 fixtures (7 valid, 38 invalid) with `fixtures/manifest.json`.
- Window actions and the other v2 changes are proposals in
  `CONFIG-SPEC.md`, Planned for v2.
