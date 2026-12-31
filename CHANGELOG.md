# 0.18.0

Fixes from the last week of December 2026, so a dashboard drawn in the panel
matches the same dashboard in the current Dashable editor.

- **WebRTC Player.** The player reports the stream's real size once the
  picture arrives, and again if it changes, so a camera set to match its
  stream keeps the camera's shape. The stream is detached when live view
  ends, so no frozen frame is left behind.
- **Status Grid.** Tiles at their largest size are set out in a block shaped
  like the box, not stacked in the fewest columns. The details panel follows
  the font size, and the map says so when nothing has a place yet.
- **Collection.** A filter row that is still being filled in filters nothing,
  instead of hiding every record. With no matching records the collection
  shows a short message in place of an empty template.
- **Conditions.** A condition on the clock's time of day reads its value as a
  time, and Entity Value conditions can change the animation.
- **Flip Widget.** New flip widgets hide their other sides by default, so
  three or more views do not show through the front.

# 0.17.0

Everything added to Dashable in December 2026, so dashboards built with the
new components and the Marketplace's ready-made cards draw in the panel.

- **New: Status Grid.** The health of many entities at a glance, filled by a
  rule rather than a list (every Uptime Kuma monitor, every UniFi device, any
  mix of integration, kind, device class, name, area or label). Drawn as a
  honeycomb, squares or circles, a list, counts, one stacked bar, a network
  tree read from the devices' uplinks, or markers on a map of the world.
- **New: Speaker Group and Music Browser.** Tap rooms in and out of a
  player's group with a volume bar per room, and browse, search or queue a
  Music Assistant library.
- **New: Radial Gauge, Chart, Breakdown and Trend.** Radial Gauge takes over
  from Gauge and Radial Progress (six shapes, up to four rings, and a
  drag-to-set dial); Chart draws area, line, bars, step and timeline and reads
  long-term statistics on long ranges; Breakdown compares several entities as
  a donut, pie, bars, heatmap or dot grid; Trend is a one-line "change since".
  Linear Gauge gains a goal marker, a range band, a second value and past-100%
  behaviour. Gauges and charts on existing dashboards keep rendering.
- **Controls.** A Raise / Lower a Value tap action; the Slider sets
  thermostats, water heaters, humidifiers, fans, covers, a light's colour
  temperature and a track's position; the Select dropdown chooses a
  thermostat's mode, preset, fan or swing, a player's source or sound mode, a
  light's effect and more.
- **Values.** A track's live position, time remaining and progress, and a
  weather entity's daily and hourly forecast, can be read by path like any
  attribute.
- **Conditions.** A colour (background, text, border, a gauge's fill) can
  follow an entity's attribute, and a rule can be switched off.

# 0.16.0

- **New: Curator widget.** One [ha-curator](https://github.com/robot-one-software/ha-curator)
  feed sensor as a finished news block, with the card's five layouts (list,
  grid, feature, rotate, headlines), sort, category filter, image position,
  aspect and fit, breaking and rank marks, relative or absolute times, and
  the card's status banners for a stale, paused or not-yet-refreshed feed.
  Dashable adds separate typography for headlines, summaries, metadata and
  the title, accent, chip and divider colours, a rotation interval with hover
  pause and dots, and conditional styling. Works inside Groups and Flip faces.

# 0.15.1

- **Fix: collection images flickered.** Every Home Assistant state change
  hands the panel a full state map, and the collection record entities
  Dashable publishes itself were dropped for one render each time, so the
  widgets bound to a record cleared and redrew. They are now kept across a
  refresh, and widgets no longer re-render on unrelated state changes.

# 0.15.0

- **New: Collection widget.** Lays out the records of a JSON array (a feed
  sensor's attribute, a REST or template sensor, a Dashable list) with any
  widgets as the template, then rotates, slides or tickers through them, or
  shows them as a grid or feed. Each record binds to the template's widgets
  like an entity. Slide and grid styles, navigation, placeholders and
  starter layouts; the next page's pictures are loaded before it slides in.
- **New: Image widget fallbacks.** A second source (a static URL or another
  entity attribute) when the first has no picture or fails to load, a choice
  of what to show when neither has one, direction, shape, start, end and
  end-opacity controls on the opacity gradient, and an image position.
- **New: your own Google Fonts.** A dashboard carries the fonts its widgets
  use from the account's font library (Settings → Fonts in the app), so the
  panel renders them with no setup here.
- **New: text style.** Italic, line height, letter spacing, case and
  decoration on Entity Value, Label, Button, Countdown, Announce, Historical
  Ticker and Entity Table, also as conditional overrides. The built-in fonts
  load their true italic faces.
- **Fix:** a condition's position override edited on the app canvas is
  honoured as stored, and containers are recognised wherever a widget's
  parent matters.

# 0.14.0

- **New: one conditional styling engine.** Rules can hold several clauses
  combined with all or any, each negatable, and a case rule applies exactly
  one branch. A clause can watch an entity's state, an attribute, its last
  changed or last updated time, or the clock (date-time, time of day,
  weekday, date, or a date in any year). New operators: between, in, within.
  Values may be typed, a date-time, relative to now ("now-10m",
  "start_of_week"), or another entity. Time-sensitive rules re-evaluate on
  their own at the moment they can flip.
- **Fix: conditions on every widget type.** Gauge, Radial Progress,
  Thermostat, Power Button, the clocks and the other widgets whose component
  never read their rules now honour hide and show and the position, size,
  opacity, background, border and animation overrides.
- **Fix: scene lighting overrides turn lighting on** even when the widget's
  own scene lighting is off, and "Replace all settings" carries a complete
  scene lighting config per condition.
- **New: Screen / TV light type on the Light Source**, with a lit face, a
  halo from all four edges, a TV flicker preset, a flicker Amount slider and
  two-colour Scene changes. A bound media player counts as lit while
  playing, paused or idle.
- **New: Last changed and Last updated in every value source**, so a widget
  can show how long since a door opened or motion was seen.

# 0.13.3

- **New: Room lights in Scene Lighting.** With any source other than Light
  entity, add the room's real lamps: while the scene is dark, a lamp that is
  on lifts it in its own colour, as strong as it is bright, and by day the
  lamps change nothing. A Lift slider sets how far they take the dark away.
- **New: several lights in the Light entity source**, blended by brightness.
- **New: Soften all edges on the Visual Box edge fade**, so one-direction
  and radial fades leave no hard side even when reaching beyond the box.
- **New: "Let widgets reach past the group"**, so grouped widgets' glows and
  edge-fade spill paint as they would ungrouped. Off by default.

# 0.13.2

- **Fix: Scene Lighting on the Image widget now works.** It used the picture
  as a CSS mask, and browsers refuse a cross-origin image there, so for
  pictures served by Home Assistant or cloud storage the lighting never
  rendered. The tint and key light are now an SVG filter on the picture's
  own pixels: any origin, chroma-keyed frames and video, with the
  transparent surround left alone.
- **New: Edge Fade on the Visual Box.** The box, its effects and its Scene
  Lighting dissolve into the dashboard instead of ending at a hard edge: one
  direction, radial with a movable centre, or each chosen edge. "Reach
  beyond the box" lets the fade run out past the widget's bounds so nothing
  square is left.

# 0.13.1

- **New: time values on Gauge, Linear Gauge and Radial Progress.** Under
  Data Source, "Interpret value as" reads the value as a length of time
  (`00:20:20`, a timer's `0:20:20`, `1200 s`, `15 min`) shown in a unit of
  your choice, or as the live time since or until a moment: a timer's
  `finishes_at`, an `input_datetime`, or the entity's last change.
- **New: a Time transform on Entity Value.** A duration, or the time since
  or until a moment, as compact text (`1h 20m`) or as a number in one unit.
- **Countdown rewritten.** Count to a fixed moment, to or from a moment an
  entity reports (plus an offset), from a remaining time the entity already
  reports, or from a triggering action; only while the entity's state
  matches; shown as units, a clock or compact text. Existing countdowns keep
  their appearance and settings.
- **Fix: "State change only" auto-hide.** The panel dropped `last_changed`,
  so the 0.13.0 trigger behaved as "Any update". It now restarts only on a
  change of the state value.

Panel bundle `v0.13.1` from the dashable-viewer repository, built from app
commit `19552b1a` (see BUILD_PROVENANCE.md).

# 0.13.0

- **New: the Light Source widget.** A glow that follows a light entity: its
  colour and brightness come from the light, it spills onto neighbouring
  widgets, reflections land on the floor beneath it, and when the light turns
  off it fades out in the last colour it showed rather than snapping to grey.
- **New: Scene Lighting.** An ambient light for dashboard backgrounds and
  Visual Boxes.
- **New: Text flow on Entity Value and Label.** Keep text on one line or let
  it wrap, and choose what happens when it does not fit: clip, ellipsis,
  bounce or marquee, at a speed and pause you set. Nothing moves while the
  text fits, and dashboards that set none of this render exactly as before.
  Built for notifications of unknown length in a fixed-size tile.
- **New: auto-hide on Groups.** A group can watch an entity, or one attribute
  of it, appear whenever that changes and hide itself after a quiet period.

- Built from viewer tag `v0.13.0`, app commit `c5055bad`. Every app commit
  since the 0.12.1 export (`4b8a7684`) is one of the features above or its
  follow-up fixes; no unrelated change rode along.

# 0.12.1

- **Fix: readouts on a foggy sky are readable again.** 0.12.0's notes named this
  as that release's one rough edge — readouts on a `foggy` sky measuring as low
  as 2.7:1 against their background. The fog was two blurred bands drawn over
  the readouts that the widget's contrast model knew nothing about, so the 4.5:1
  the model asserts for every other condition was never a claim about `foggy` at
  all. The fog is now a layer of the sky the model composites; its alpha is
  derived from a sweep instead of hand-set, and is a per-phase ceiling applied
  at every point, so the bound holds whatever the band geometry does; and the
  authored foggy sky is 10% darker to pay for it, which also puts it where it
  belongs in the overcast family instead of being the brightest sky in it.
  Measured: 2.69:1 under one band and 2.19:1 where two bands met, now 4.6:1 and
  better across dawn, day and dusk, and in a real browser the second tier on a
  foggy day goes 3.16:1 to 5.10:1, clearing 4.5:1 for the first time. A foggy
  night was never the defect (5.96:1) and keeps the look it had.

- **Custom sky colours render the way the editor measures them.** If you set
  your own colour for a condition's sky in Dashable, the panel now derives the
  text colour from that sky instead of using the palette's fixed one, so a pale
  custom sky no longer draws near-white text on near-white: a pale `#fff6c2`
  sunny sky measured 1.07:1 and now measures 7.02:1. Rain and snow also take
  their stroke and fill per kind, so a sleety sky can colour each. The pickers
  themselves live in the Dashable editor, not in the panel — what is new here is
  the rendering.

- Built from viewer tag `v0.12.1`, app commit `4b8a7684`. **Drift declaration:**
  ten files in the published closure changed since `v0.12.0`'s app commit
  `cfa68df1`, and nothing unrelated rode along. Nine are this widget — eight of
  its own modules plus one new one, the text-colour derivation. The tenth is
  `viewer/tsconfig.json`, which is build configuration and contributes no bytes:
  it enables `allowImportingTsExtensions`, without which the public source
  repository could not typecheck the new modules. No dependency changed. The
  bundle grew 8,151 bytes, from 2,404,987 to 2,413,138.

- **The rough edge to know about in this one.** In a real browser the
  *temperature* readout can still fall under the 3:1 bar for large text when a
  cloud, a rain streak or a snowflake passes behind it by day; the worst
  sampled point is 1.64:1 on a dusk storm. Thirteen of 26 sampled points now
  clear their bar, against nine in 0.12.0, and no point that cleared in 0.12.0
  fails here. The cause is the same as the fog's was — the particle layers are
  not in the contrast model either — and a fix for that is being worked on and
  is not in this bundle.

# 0.12.0

- **New widget: Animated Weather.** The sky *is* the weather — a colour set for
  each condition at each time of day, with the sun or the moon placed in it from
  your `sun.sun` entity, clouds at three depths, rain that splashes on the
  bottom edge, snow that settles there, leaves that blow and twirl in wind, and
  lightning in a storm. The temperature leads, and a second tier of readouts
  (feels-like, wind, humidity, sunrise/sunset, and optionally gusts, UV and
  pressure) sits under it. Every readout can be switched off, and every one can
  be sourced from an entity of your own instead of the weather entity.

  Built for a wall tablet rather than for a screenshot. Every particle in every
  layer is drawn by ONE canvas under ONE requestAnimationFrame loop, capped at
  140 particles and 7 animated DOM nodes whatever the weather and whatever the
  intensity setting; the animated layers touch only `transform` and `opacity`,
  so the compositor runs them and the main thread stays free. The loop is
  cancelled, not throttled, when the widget is off-screen, the tab is hidden, or
  the system asks for reduced motion.

  It also refuses to become unreadable. The text colour is derived from the sky
  rather than configured, and the palettes are swept for WCAG contrast at every
  point text can land, for every condition and phase, with the sun composited
  in. As the widget shrinks, readouts give way in a fixed order — the
  temperature never does — instead of overflowing; it stays legible down to a
  120x64 strip.

  Rain, snow and leaves fall past the bottom edge by default on a widget you add
  from now on. That means the widget paints up to 120px outside its own box, so
  anything beneath it with a lower Layer will have rain drawn over it; clicks
  still pass through. There is a per-widget checkbox to turn it off, and a
  widget you had already placed keeps whatever it had.

  The optional AI-written weather note needs a Dashable account with AI features;
  everything else in the widget works with no account at all.

- **Attribution.** Parts of this widget are ported from
  [ha-ani-weather-card](https://github.com/alexsto1an/ha-ani-weather-card) (MIT)
  — the sky palettes and phase derivation, the two-stop bloom around the light
  source, the condition classification and readable names, the cloud silhouette
  and its parallax depths, the blowing leaves, the rain splash and rebound
  geometry, and the discipline of computing the note's facts on the client. The
  NOTICE in this repository names each one against the file that carries it, and
  carries the MIT licence. Thank you to that project.

- Built from viewer tag `v0.12.0`, app commit `cfa68df1`. **Drift declaration:**
  22 files in the published viewer closure changed since `v0.11.1`'s app commit
  `27c8e667`, and nothing unrelated to this widget rode along. Nineteen are the
  widget itself plus the two one-line `switch` cases that render it; the other
  three are a type-only addition to `src/types/invites.ts`, a type-only
  addition to `src/types/dashboard.ts` for the widget's own config fields, and
  `path` to `node:path` in the viewer's Vite config, which is build
  configuration and contributes no bytes to the bundle. The bundle grew 72,679
  bytes, from 2,332,308 to 2,404,987.

  Two app pull requests are deliberately NOT in this bundle: per-colour sky
  overrides, and a fix that puts the fog band into the widget's contrast model.
  Both are open on the app repository and will ship in a later release. Until
  then, readouts on a `foggy` sky can measure as low as 2.7:1 against their
  background — below the 4.5:1 every other condition is swept for. If you run a
  dashboard that is often foggy, that is the one rough edge to know about.

# 0.11.1

- **Security fix: a web snippet can no longer run script inside your Home
  Assistant frontend.** The Web Snippet widget put its configured URL into the
  iframe without checking the scheme, and the iframe had no `sandbox`
  attribute. A `javascript:` URL in a web snippet therefore ran inside the
  Home Assistant frontend, as whoever opened the panel. Snippet URLs are now
  parsed and refused unless they are `http:` or `https:`, with the refusal
  shown in the widget, and the iframe is sandboxed as
  `allow-scripts allow-forms` — notably *without* `allow-same-origin`, so a
  snippet's scripts cannot reach the Home Assistant frontend's DOM, cookies or
  storage, and without `allow-top-navigation`, `allow-modals`, `allow-popups`
  or `allow-downloads`.

  Found and reported by [@frenck](https://github.com/frenck) while reviewing
  this integration for the HACS default catalogue
  ([hacs/default#9188](https://github.com/hacs/default/pull/9188)) — thank you.
  If you use the Web Snippet widget, update.

  Two deliberate consequences, for anyone whose dashboards rely on them:

  - A snippet URL written without a scheme (`example.com/x`), or as a
    protocol-relative URL (`//example.com/x`), is refused rather than guessed
    at. In this panel those never loaded anyway; now the widget says so.
  - A snippet that needs cookies or local storage of its own — anything behind
    a login — will not work inside the sandbox's opaque origin.

- Built from viewer tag `v0.11.1`, app commit `27c8e667`. That commit is the
  only app change since `v0.11.0`: the web-snippet widget, the new URL guard it
  calls, and the panel bundle version. No unrelated app drift rode along in
  this release. The published viewer source now also runs the ten tests
  covering this guard on every push.

# 0.11.0

- **The panel's source is public.** The compiled viewer is now built from
  [robot-one-software/dashable-viewer](https://github.com/robot-one-software/dashable-viewer)
  (tag `v0.11.0`). `viewer-source.json` records the tag and the bundle's
  SHA-256, the Verify bundle workflow rebuilds that tag on every push, and the
  release workflow refuses to publish unless the rebuilt file matches the
  shipped one byte for byte.
- **Licence change: AGPL-3.0.** From this release the repository, including
  the compiled viewer, is licensed under the GNU Affero General Public License
  v3.0 instead of Apache-2.0. Releases up to 0.10.5 remain under Apache-2.0.
- Built from app commit `8eeb4bba`. Shipped changes since 0.10.5: the
  Companion bulk-add placement fix is editor-only and not in the panel; the
  viewer's own toolbar styles are now generated from the viewer's files rather
  than inherited from the editor's, with no visible change intended; the panel
  toolbar shows bundle version 0.11.0.

# 0.10.5

- **Fix: the optional border on image-faced buttons now shows.** It was drawn
  underneath the picture. Built from app commit `6d37169c`; the button widget is
  the only shipped change since 0.10.4.

# 0.10.4

- **Optional border on image-faced buttons.** A Button widget showing a live
  picture can draw an outline in a chosen colour and width (off by default),
  so a dark Companion face still reads as a button on a dark dashboard.
  Built from app commit `4261c630`; the button widget and its Companion
  helper are the only shipped changes since 0.10.3.

# 0.10.3

- **Fix: a websocket result that happened to be a list could wipe every
  entity's attributes.** Only the initial state list may populate entities
  now; registry, to-do and history replies no longer stand in for it. In the
  panel this could leave widgets showing entity ids instead of names after a
  dialog or widget made such a request. Built from app commit `84e1bb9a`; the
  connection store is the only shipped change since 0.10.2.

# 0.10.2

- **Image-faced buttons are just the image.** A Button widget whose face is a
  live picture (for example a Bitfocus Companion button) now renders the
  picture alone, with the widget's corner radius and no button frame or
  background, matching the editor. Built from app commit `565a3b90`; the only
  shipped change since 0.10.1 is the button widget.

# 0.10.1

- **Live button faces and images.** Dashboards built with the new Button
  widget options render in the panel: a button's face can be a live picture
  from an `image.` entity (for example a Bitfocus Companion button, meters and
  all) and its label can follow an entity attribute. The Image widget, and
  such button faces, now refresh the moment an `image.` entity redraws instead
  of only when Home Assistant rotates the picture URL every few minutes, and a
  new frame of the same picture swaps in without a cross-fade. The bundle is
  built from app commit `6f9a678d`; the editor-only parts of that change (the
  properties panel and "Add buttons from entities") are not in the panel.

- **Security: mirroring is now allowlisted against your synced dashboards.** The
  panel posts the image URLs a dashboard references and Home Assistant fetches
  them server-side; previously the only constraint on that list was that each
  URL had to resolve to a public address. It now also has to actually appear in
  one of the dashboards this instance has synced, so the fetch target is no
  longer whatever the caller names. Both checks apply — the address checks are
  unchanged and still run at every redirect hop.

  A dashboard the integration cannot decode contributes nothing to the
  allowlist, so its URLs are refused rather than falling back to the address
  checks alone. If that happens, the affected images load from the internet
  instead of from the local mirror (the dashboard still renders) and the reason
  is logged as a warning naming the dashboard.
- **Correction: synced dashboards were never encrypted.** A comment in
  `url_guard.py` claimed they arrive sealed with a key the integration never
  receives, and used that as the reason the weaker check was the only one
  available. They are compressed (`DSHB<n>:` + base64 of raw-deflate JSON), no
  key involved, which is exactly what made the allowlist above possible.
  Thanks to **@frenck** for catching it in HACS review.
- **The panel is 21.8% smaller — 2.94 MB down to 2.30 MB.** The Dashable web
  app's Firebase SDK was being compiled into the panel even though the panel has
  no Dashable connectivity at runtime: every Firestore and Realtime Database
  call in the shipped file ran against an inert object and could only fail.
  Removing it takes the download from 3,079,573 to 2,407,525 bytes. Nothing the
  panel does changes — the handful of calls that could only fail still fail the
  same way — and the build now refuses to complete if a Firebase module gets
  pulled back in.
- **Fixed: a bordered widget with a transparent background no longer draws a
  drop shadow.** The shadow outlined the invisible card behind the widget, which
  showed up as dark smudges in its corners. 0.9.16 fixed this for the agenda
  widgets; it now also applies to Calendar, Connection Monitor, Energy Flow,
  Entity Table, HA History Line Chart, Historical Ticker, Keypad, Local Media,
  Notification and To-do List. Widgets with an opaque background are unchanged.

*Also in this release, with no visible effect:* the viewer is compiled from
Dashable `master` as of 12 Nov rather than the 25 Sep build 0.10.0 shipped, so
it picks up seven weeks of web-app change. Twelve changed files reach the panel
bundle; ten of them are the shadow fix above and the other two are an
equivalent-value refactor of a settings constant. See
[BUILD_PROVENANCE.md](BUILD_PROVENANCE.md).

# 0.10.0

- **Security: the offline image cache is no longer readable without logging in.**
  Mirrored images were served from a Home Assistant *static* path, which is
  served without authentication — so on an internet-exposed instance every
  cached file (including snapshots pulled from LAN cameras) was readable by
  anyone who knew or guessed the URL. They now go through an authenticated
  view, and the panel is handed signed URLs of the same kind Home Assistant's
  camera proxy uses, so `<img>`/`<video>` tags keep working. Existing installs
  need no action: the panel re-requests its URLs on the next dashboard load.
- **Security: mirroring only fetches public internet addresses.** The URL list
  comes from the dashboard and Home Assistant fetched it server-side with no
  restriction. Loopback, link-local (including cloud metadata addresses),
  private, CGNAT, multicast and reserved targets are now refused — re-checked
  at every redirect hop — and URLs carrying credentials are rejected.
- **Security: mirroring is admin-only.** It made Home Assistant fetch and store
  arbitrary URLs on behalf of any logged-in user. Dashboards still render for
  non-admin users; their images just load from the internet rather than from
  the local mirror.
- **Security: SVG is no longer mirrored.** An SVG served from Home Assistant's
  own origin can execute script. Any SVG a previous version cached is deleted
  on startup, and those images load from the internet instead.
- **The image cache is bounded.** The directory is capped at 256 MB in total
  with least-recently-used eviction, orphaned files are removed, and manifest
  entries whose files have gone are pruned. Previously only per-file limits
  existed (20 MB per image, 60 MB per video) and nothing bounded the total.

# 0.9.16

- **Agenda knows what time it is.** New Timeline options: a current-time line drawn at "now"'s position in the list (color + optional clock label), past events dimmed / struck through / hidden (your choice, with an opacity slider), and the in-progress event highlighted with a tint or outline, a pulsing dot, and an optional NOW badge. Statuses follow real event start/end times and refresh every 30 seconds. All opt-in — existing agendas look unchanged.
- **Label & Entity Value: opacity slider.** Fades the whole widget — background and text — and works on transparent backgrounds (watermark-style overlays).
- **Fixed:** agenda widgets with transparent backgrounds no longer show dark shadow smudges in the corners.

# 0.9.15

- **Fixed: show/hide didn't work on nested widgets.** A widget inside a flip face or group (or a group within a group) ignored show/hide actions, conditional "show widget" rules, and its Start Hidden default at runtime — the same widget worked fine at the top level. All container children now go through the same central visibility logic at any nesting depth.

# 0.9.14

- **Smart Group repeats whole card designs.** Build a card once — a group with a switch, an Entity Value showing the entity's name, icons, graphics — and the Smart Group (Repeater) now clones the entire composition for every matched entity. Everything inside that's bound to an entity follows the match (the switch toggles it, the name updates live); purely visual pieces repeat unchanged. Saved widget templates (including multi-widget groups) can be imported directly, and templates styled via linked Style Templates are baked in so they render right on the panel.
- **Countdown: full multi-step completion actions.** The timer's On Completion now runs the same action sequence editor as buttons and the keypad — services, toggles, show/hide, flips, navigation, in order. The old single action keeps working on existing widgets.
- **Entity Table: readable columns.** Per-column transforms — Date / Time / Date+Time / Relative for raw timestamps, UPPERCASE / lowercase / Capitalize, rounding with units kept — plus per-column font family, size, weight, and color.

# 0.9.13

- **Toolbar auto-hides again on tablets.** Tapping the toolbar (picker, menu, Sync) on a touch screen silently cancelled its hide timer — touch fires a synthetic mouse-enter but never a mouse-leave, so the bar stayed pinned open until a reload. The hide countdown is now activity-based: it restarts on every tap and pauses only for a real mouse hovering the bar.

# 0.9.12

- **Keypad reliability fix.** The lock keypad could reject a correct code: very fast taps (like a double digit) could drop a keypress on slower tablets, typing again during the red "wrong code" flash silently ate the first digits of the retry, and a stray tap left an invisible leading digit that broke every code after it. Digit entry is now race-proof, retries start a clean entry instantly, unfinished entries clear themselves after 8 seconds, and codes match even if a space snuck into the code field.

# 0.9.11

- **Mobile-friendly toolbar.** The top bar is now just two targets: the dashboard picker (long names ellipsize instead of wrapping) and a ⋮ menu holding Sync now, Auto-update, Edit in Dashable, New for this screen, and the version. No more wrapped button rows or mis-taps on phones; the middle of the bar stays clear for HA's pull-down gesture.

# 0.9.10

**Six new widgets** and the kiosk lock:

- **Energy Flow** — animated solar/grid/battery/home power distribution: glowing nodes, energy pulses whose speed tracks your real watts (relative to your system's max power), battery charge ring, adaptive layout for grid-only / solar / solar+battery homes, daily totals + cost strip.
- **Entity Table** — entities as sortable rows (filter or hand-picked), configurable columns (status dot, name, state+units, any attribute, last-changed), conditional row colors, tap-to-toggle, touch scroll buttons.
- **Keypad (Lock / Alarm)** — unlock mode runs an action sequence on the right code (auto or ✓-key submit, attempt lockout, custom prompt/error text); alarm mode drives alarm_control_panel with state line and Disarm/Home/Away.
- **To-do List** — interactive HA todo lists: tap to check (chalkboard and no-checkbox styles included), add box, clear completed; syncs with edits from the HA app or voice.
- **Select (Dropdown)** — for select/input_select entities.
- **Entity Value sparkline** — inline history trend behind (or instead of) the value.

**Kiosk Lock** — lock a dashboard's view mode for wall tablets: hide this panel's toolbar (picker/Sync/Edit) and/or block Escape-to-edit, unlockable for N minutes via a Keypad success action ("Unlock Kiosk Controls").

Plus: widget-graph recursion guards (a broken container cycle can no longer freeze the tab), keypad tap reliability, flip-face touch fix carried forward, and assorted editor stability fixes.

# 0.9.9

- **Timed returns cancel on interaction.** A rule's "return after N seconds" is for the unattended case — the moment you touch the screen, the pending timed return dissolves and normal idle-return behavior takes over. Condition-based returns (e.g. "when the garage closes") deliberately keep surviving interaction, so those flows still return no matter where you've navigated.

# 0.9.8

- **Fix: Idle Return (and timed returns / time-of-day rules) never fired in the panel.** The viewer's internal router stub produced a new object every render, so each Home Assistant entity update silently reset the idle countdown — it worked in the Dashable web app but never in the panel. Timers now run undisturbed.
- The toolbar shows the bundle version (v0.9.8) so a stale cached panel is diagnosable at a glance.

# 0.9.7

- **Fix: Idle Return to a page never fired.** Two bugs: the page selector's displayed default ("Page 1") was never stored, and the idle timer was one-shot — after firing once it never re-armed, so a rule snapping to another page without any touch left the timer dead. Page mode now defaults to page 1, skips the no-op when already there, and always re-arms.
- Pairs with today's app fix where dashboard saves now stamp updatedAt — the panel's Auto-update can finally detect new versions and hot-reload the screen.

# 0.9.6

- **Conditional Navigation v2** — a full overhaul of automatic navigation:
  - Every rule now watches its own entity/attribute (searchable by id or friendly name); the old single shared trigger entity is gone (legacy configs keep working).
  - New **time-of-day triggers**: fire a rule at HH:MM on chosen weekdays, like an alarm ("at 07:00 weekdays, go to page 5").
  - Per-rule **Automatic Return**: when the condition clears, or after a delay — returning to the dashboard/page you were on (or an explicit target). You can navigate freely in between; the return follows you. Armed returns override the idle timer.
  - **Idle Return**: with no touches/keys for N seconds, fall back to a dashboard **or a page** of the same dashboard (e.g. back to your clock page).
  - Rules collapse to one-line summaries with expand/collapse all.

Example: a clock screen springs to the security dashboard when the garage opens, lets you tap around, returns to the clock when the door closes — with an idle fallback in case it stays open.

# 0.9.5

- **Auto-update setting**: new "Auto" toggle in the panel toolbar (next to Sync) — Off / On load / every 5m / 15m / 1h. When online it silently pulls the latest dashboards and refreshes the screen only when yours actually changed; offline it keeps the stored copy. Per-device setting.
- **Latching buttons**: buttons can cycle through named states (2-way or more), each with its own text, colors and action sequence — and can mirror a Home Assistant entity/attribute via per-state match values.
- **Fix: flip widget touch dead-zones** — interactive widgets on other flip pages no longer swallow taps at mirrored positions on the visible page.
- **Conditional "Show widget" visibility**: widgets can be hidden UNLESS a condition matches (state-driven show/hide with no actions), on every widget type.
- **Countdown polish**: completion message persists (no more "Ready" flash), blank-when-finished option, blank idle state for triggered countdowns.
- **Historical ticker**: per-feed templates combining fields (e.g. "{media_title} — {media_artist}"), feed item styling (background off, radius, padding, spacing).
- Weather background effects: Rain, Drifting Clouds, Fog Layers, Lightning Storm, Sun Rays — pair with conditional effects for forecast-driven backgrounds.
- Toggle slider "flick" action sequences and display-widget actions from 0.9.4 continue to mature (shared runner under the hood).

# 0.9.4

- **visionOS-style Depth effect**: widgets can be Recessed (carved into the canvas with bezel walls) or Raised (lifted slab with real side faces). Works with 3D perspective/tilt — content and tray project together — with corner-following tilt walls and a Slab Color option.
- **Button press animation**: raised buttons (and visual boxes with actions) physically push down and spring back when tapped.
- **3D Perspective & Depth on more widgets**: buttons, sliders and toggle sliders now support perspective/rotation and depth.
- **Toggle slider actions**: direction-aware sequences — separate "when switched On" / "when switched Off" action lists with the full action menu (service calls, waits, navigation, show/hide, flip, countdowns).
- **Triggered countdowns**: new "Start a Countdown" action shows a countdown widget, counts down the action's duration, fires the widget's completion action at zero, then hides it again. Countdown also gains a "Triggered by Action" data source and paints instantly (no 1s blank).
- **Actions on display widgets**: Calendar, Digital/Analog Clock, Digital Date and the weather widgets can now run tap actions (full menu incl. multi-action) — including when placed inside groups.
- Animation speeds accept decimals (e.g. 1.5s); duplicate Animation section removed from the Image widget panel.
- Weather forecasts no longer fire before the HA connection is ready (fixes startup service-call errors).

# Changelog

## v0.9.3

- **Weather from Home Assistant** — the three weather widgets (Forecast, Current Weather Icon, Current + Forecast) can now use a Home Assistant weather entity as their data source. HA-sourced weather renders fully in the panel: current conditions from the entity, daily/hourly forecasts via HA's forecast service, in your existing icon styles. (Dashable's internet weather lookup remains app-only — pick an HA weather entity for panel dashboards.)
- **Custom weather icon sets in the panel** — choosing a custom icon set in the editor now embeds it with the widget, so your icon sets render in the panel too. Re-select a set after editing it in Settings to refresh.
- **Weather icon tap actions** — the Current Weather Icon widget supports the full action set (navigate, go to page, service call, show/hide a widget, flip a widget, and multi-action sequences).
- **Multi-Action sequences with waits** — Buttons, Images, Icons, Weather Icons and Visual Boxes can run an ordered sequence of actions with **Wait** pauses between steps (e.g. open garage → wait 10s → close garage). Waits run in the background and never freeze the dashboard; repeat taps are ignored while a sequence is running. Visual Box actions also gained reordering.
- **Virtual devices are home-wide** — pairings are now defined once and shared across all dashboards (each dashboard still bundles them for the panel; open a dashboard in the editor and Sync to refresh).

## v0.9.2

- **Toggle slider knob no longer flickers** — the knob briefly disappeared and snapped back when sliding between springboard pages or during a flip-widget transition; it now stays painted throughout.
- **Toolbar: compact "+" button** — "New for this screen" is now an icon-only "+" grouped on the right with Edit and Sync, so grabbing Home Assistant's pull-down on a phone no longer opens the create-dashboard dialog by accident.
- **Flip actions: choose the destination** — a "Flip a Widget" action can flip to the next view (wrapping back to the first after the last), the previous view, or jump straight to a specific view picked by name.
- **Flip actions honor Auto Return** — an action-triggered flip now flips back using the flip widget's own Auto Return delay when the action doesn't set its own; and a flip control inside the flip no longer double-advances on tap-to-flip widgets.
- **Media preset artwork fix** — with Show Text off and artwork in background position, the image was drawn twice (stacked, dimmed); it now renders once at full brightness, and the dark overlay only appears when text sits on the artwork.

## v0.9.1

- **Virtual devices are now first-class everywhere** — each virtual device now appears as its own entity, so it works in every widget without special support: Linear Gauge, Buttons (service calls resolve to the live player automatically), conditional styling, text transforms, and anything else that reads an entity. Previously only a handful of widgets understood virtual devices.

## v0.9.0

- **Virtual devices work everywhere** — the merged native + Music Assistant "virtual devices" can now be targeted across the Media Player, Image (album art), Volume Slider, Media Preset, Toggle Slider, and Entity Value widgets, and in the Concatenate transform. Pickers list them with a link icon, and Dashable always resolves to whichever source is actually live.
- **Music Assistant album art now loads** — artwork from Music Assistant appears in the Media Player and Image widgets. Previously it was being blocked (Music Assistant serves art from its own address, which a secure dashboard won't load); Dashable now uses Home Assistant's proxied image path.
- **Smarter auto-detect** — virtual-device auto-detect matches speakers by their hardware id instead of just their name, so it survives renaming and finds far more pairs.
- **Media Presets on a virtual device** — a preset pointed at a virtual device plays Music Assistant favorites on the correct Music Assistant side, even when the speaker is idle.
- **New actions — Show / Hide a widget, and Flip a widget** — any Button, Image, Icon, or Visual Box action can now reveal or hide another widget (with an optional auto-hide countdown, and tap-again to hide), or trigger a Flip widget (with an optional auto-flip-back). Pair with a widget's new "Hidden until revealed" option to keep it hidden until you tap to show it.
- **Stability** — fixed a Media Player widget crash ("Cannot read properties of undefined (reading 'volume_level')") that could blank the panel with some players.

## v0.8.0

- **Media Devices (virtual players)** — merge a speaker's native entity and its Music Assistant entity into one "virtual device." Dashable then shows whichever is actually playing (Siri-started shows on native, Dashable-started shows on Music Assistant) and routes controls to the live source — no more guessing which entity is real. Set them up in the Dashable editor under Widgets → Media Devices (with an auto-detect that pairs by name), then point a Media Player widget at the virtual device.

## v0.7.12

- **Slider touch tracking fixed when rotated inside a group** — a slider rotated indirectly by a rotated group (or nested groups) now registers touches in the right place instead of jumping the wrong way. It accounts for the full accumulated rotation, not just the slider's own.
- **New "Bass Pump" animation** — a rhythmic ba-ba-bum zoom pulse, available in any widget's Animation settings. Great on speaker icons/images to fake a beat.

## v0.7.11

- **Clearer Media Preset errors for Music Assistant favorites** — playing a Music Assistant favorite requires a player that Music Assistant controls. Choosing a non-MA player now shows a clear message ("select a Music Assistant player") instead of a cryptic "not implemented" service error.

## v0.7.10

- **Invisible touch-only slider** — a Slider can be made fully transparent in live view while still accepting drags, so you can lay it over a Linear Gauge (or anything) to give it a touch control area. Toggle "Invisible (touch-only overlay)" in the slider's appearance settings.
- **Group "Fit to Contents"** — a button in a group's properties shrinks the group frame to tightly wrap its widgets, accounting for rotation (a rotated slider no longer forces a wide frame). Children aren't scaled or moved.

## v0.7.9

- **Linear Gauge: "Display as Percent"** — a new toggle shows the value as a percent of the gauge's min–max range, so a 0–1 volume reading of 0.25 displays as "25%".

## v0.7.8

- **Media Preset buttons can play Music Assistant favorites** — favorites (`library://…` and provider URIs) now play through Music Assistant on any MA player. Import them from the Dashable editor's Media Preset properties (Buttons → "Import from Music Assistant favorites"), then assign to buttons. Playlists, radio, albums, tracks, and artists are all supported.

## v0.7.7

- **Conditional navigation can target springboard pages** — a dashboard's navigation rules can now snap to a page on the same dashboard (next / previous / a specific page number) in addition to jumping to another dashboard. Great for kiosks: e.g. a motion sensor snaps the wall tablet to the security page automatically. Conditional navigation now runs inside the panel, not just the web app.

## v0.7.6

- **Toggle knobs no longer vanish while a dashboard loads** — switching dashboards in the panel briefly rendered the sliders without their knobs (a WebKit layout quirk with the panel's fit-to-screen scaling); the knobs now size themselves explicitly and are visible from the first frame.
- **Percentage transform** — a new value transform turns fractions into percentages (0.62 → 62%): set what raw value equals 100% (1, 255, 1000, …), pick decimal places, and optionally append the % sign. Available on every widget with Transformations, including Entity Value.

## v0.7.5

- **Toggle sliders for media players and covers** — the toggle slider can now power TVs and speakers on/off, and open/close covers like garage doors and blinds (it knows a "playing" TV is on and an "opening" garage is open, and uses the proper open/close services for covers).
- **Reverse On/Off option** — flip the slider's direction per widget, e.g. so ON means closed for a blind. Purely visual; the toggle still switches states as expected.

## v0.7.4

- **Cameras recover after backgrounding the app (iOS)** — switching away from the Home Assistant app suspends WebRTC, and iOS often kills the streams without any error the panel could react to, leaving black squares until a manual page refresh. The panel now health-checks every camera the moment the app returns to the foreground: connections that died are reconnected immediately, streams that look connected but stopped decoding frames are detected within ~1.5s and restarted, and paused video elements are resumed.

## v0.7.3

- **Controls-only media player is now a true strip** — with artwork and track info hidden, the transport buttons float to the top with no leftover header space, and the widget can shrink to a ~50px bar (buttons scale down automatically below 70px tall).

## v0.7.2

- **Media Presets now work in the panel** — preset buttons used to need Dashable's cloud library, which doesn't exist inside Home Assistant, so the widget crashed. Each button now carries an embedded copy of its preset. **To migrate existing widgets:** open the dashboard once in the Dashable editor (the widget refreshes its embedded copies automatically), save, then press Sync in the panel.
- **Media player: controls-only mode** — new "Show Artwork" and "Show Track Info" toggles let you strip the widget down to just the transport buttons.
- **Springier page snap** — going to another page now overshoots slightly and settles back, like a real springboard.

## v0.7.1

- **"Go to Page" everywhere** — the page-snap action is now available on every widget that supports navigation: images, camera streams, WebRTC players, visual boxes (including shape/vector drawings), buttons, and icons. Tap a full-screen camera to snap to the next page, or give a visual box region a page action.

## v0.7.0

- **Dashboard pages (springboard screens)** — a fixed-size dashboard can now be several screens side by side. Viewers see one page at a time; buttons or icons with the new "Go to Page" action snap between them with a smooth slide, exactly like an iPhone home screen. All pages stay live while off-screen — camera streams keep playing, so paging back is instant. Set the page count under Dashboard properties in the editor, design across the numbered page boundaries, and sync.

## v0.6.1

Bug-fix release for three panel issues found in live debugging.

- **Images no longer cache as blank** — the offline image cache could save a truncated file when a CDN streamed slowly (the first network chunk was treated as the whole file). A truncated PNG decodes as a fully transparent image, so affected images rendered as nothing. Downloads now read to the end and verify the byte count against the server's declared length. **After updating, press Sync once** — it re-downloads cached images and heals any blank ones.
- **Connection Monitor works in the panel** — it pointed at your Dashable connection id, which doesn't exist inside HA, and showed a broken "select a connection" state. It now monitors the panel's own Home Assistant connection (green when connected).
- **Agenda widget no longer crashes** — it read the calendar-events store before the first fetch and hit an "unavailable in HA viewer" error box; the store is now seeded correctly.

## v0.6.0

- **Create dashboards straight from the panel** — "New for this screen" now asks for a name right in Home Assistant and creates the dashboard in your Dashable account through the integration's sync token. No Dashable login needed on the device: the panel measures the screen, the dashboard is created at exactly that size, appears in the picker immediately, and a confirmation tells you it's ready to design at my.dashable.app. (Requires a Home Assistant restart after updating — the integration gained a new command.)

## v0.5.1

- **"New for this screen" toolbar button** — creates a new dashboard sized exactly for the device you're viewing on. The panel measures its own usable area and opens the Dashable editor with the create dialog pre-filled to that resolution — no more relaying screen sizes by hand when your only access to a device is the Home Assistant app.

## v0.5.0

Stage widget maturity release: production-style camera switching.

- **Any widget can be a Stage member** — not just groups. Drop a WebRTC player, camera, or single widget straight onto the roster; it renders scaled into its slot.
- **Show at home when off stage** — a member can keep its normal spot on the dashboard and "snap" onto the stage only while its rules fire (e.g. a camera thumbnail that jumps to the hero slot on motion, then returns home). The home copy hides only while the member is actually occupying a stage slot.
- **Priority-zero semantics** — base priority 0 (or below) keeps a member off the stage entirely; a boost rule then stages it only while the rule matches. Clean choreography for motion-driven camera walls.
- **Custom slot layouts** — design your own numbered zones (any position/size, per-slot horizontal & vertical alignment, aspect-ratio lock). Members fill zones in priority order: slot 1 = most important.
- **Persistent WebRTC streams** — camera streams now survive moving between the stage and the dashboard, changing slots, and brief hides. No more spinner and full reconnect on every move: streams are shared, kept alive through transitions, and two widgets showing the same camera share one connection.

## v0.4.0

A large feature release bringing the panel viewer up to date with the Dashable web app.

- **Calendar & Agenda widgets now work in the panel** — events are fetched through Home Assistant's own API instead of a cross-origin request that CORS blocked.
- **Looping video backgrounds** — image widgets play `.mp4`/`.webm` URLs as muted, looping video. The offline cache now downloads referenced videos too, so they keep playing without internet.
- **New Stage widget** — a region whose occupants are chosen live by rules and priority: e.g. show the sports scoreboard while a game is on, otherwise a camera; boost a camera into the hero slot when it sees motion. Auto/hero/split/grid layouts, fit or fill scaling.
- **Event Log feed** — the Historical Ticker gains a "Feed" mode: events slide in at the top with live "5m ago" timestamps, older rows push down. Per-entity value filters ("only log 'on'") and custom event text.
- **Smart Repeater upgrades** — live sorting (numeric-aware) and value filters, so lists like battery levels re-order themselves and can show only entries below a threshold.
- **Dynamic colours** — visual box and icon colours can bind to a light's live colour (`entity:light.x`), with graceful fallbacks.
- **Tappable visual boxes** and camera streams that can fill their tile (`cover` fit) for uniform camera walls.
- **Fixes**: 3D-tilted groups losing touch response on part of the widget; circular visual boxes' borders being clipped flat when combined with the glass effect; six widget types invisible inside groups on older panels; smoother gauge/radial rendering.


## v0.3.23

- **Conditional animated effects** — dashboard backgrounds and visual boxes can now switch their animated effect based on an entity (e.g. Colour Drops while it’s raining, off otherwise). Configure under Background Effects (dashboard) or Conditional Styling (visual box) in the editor.
- Visual box animated effects are now clipped to the box’s shape (heart, star, circle…) instead of spilling into the square bounds.
- Fixed a stray "0" appearing under a visual box after clearing its border.

## v0.3.22

- Fixed several widget types rendering as nothing when placed **inside a group**: Linear Gauge, Color Light, Insight Graph, Smart Group (Viewer), Web Snippet, and Flip Widget. They appeared in the group editor but vanished on the dashboard and in the panel.

## v0.3.21

- The needle Gauge now has a **Show Value Text** toggle (hide it for a clean arc-only gauge) and a **Decimal Places** option — no more surprise decimals like 2407.38; leave it blank to keep the previous automatic behaviour.

## v0.3.20

- Animated background effects now render **inside the dashboard** — above the solid background colour and behind every widget — instead of around it. A solid colour plus an effect on top now works as expected.
- Fixed effect animations stuttering/restarting every ~half-second; they now run continuously and smoothly.

## v0.3.19

- **17 animated background effects** — the new effects system renders in the panel: Floating Dots (rebuilt with full-screen coverage and colour control), Floating Orbs, Morphing Bubbles, Gradient Flow, Aurora, Parallax Stars, Twinkling Stars, Snowfall, Ash Fall, Colour Drops, Cyber Particles, Fireflies, Bokeh, Sliding Diagonals, Floating Shapes, Ripples, and Cascading Waves. Configure per dashboard (or inside Visual Boxes) in the Dashable editor with colours, density, speed, size, and intensity.

## v0.3.18

- Fixed image widgets going blank after a page reload (a transition race, most visible with background removal or cropping enabled) — the widget showed "configure image source" until the URL was re-entered.
- Fixed the Insight Graph showing "WebSocket not connected" after a reload — the history fetch now waits for the Home Assistant connection and fires as soon as it's up.

## v0.3.17

- Fixed the Radial Progress ring not rendering in "single colour (morphs with value)" mode.
- Much smoother colour blending on the gauge's blended-spectrum arc, the radial spectrum ring, and the linear gauge's spectrum bar (finer gradient resolution, no visible colour steps or seams).

## v0.3.16

- **Gauge overhaul** — the needle now spring-animates (no more jumping), and the arc has three modes: classic colour bands, a smooth blended spectrum, or fill-to-value in a colour that morphs with the reading. Optional glow and value-follows-colour.
- **Radial Progress overhaul** — new spectrum mode (colour ranges painted around the ring), segmented-ring style with adjustable count and gap, glow, and value-follows-colour. Colour blending now matches the linear gauge exactly.
- Existing gauges keep rendering exactly as before — all new options are opt-in.

## v0.3.15

- New **Linear Gauge** widget — a display-only animated bar for live values (energy, temperature, volume…). Spring-animated so changing values morph smoothly instead of jumping; horizontal or vertical; solid / segmented / dots / retro styles; user-defined colour ranges that blend as the value moves (single-colour or spectrum modes); optional ticks and value labels.

## v0.3.14

- Image widgets can now be cropped with per-edge sliders (top/bottom/left/right, set in the Dashable editor). Cropping runs in the same one-time pass as background removal, so the two combine cleanly.

## v0.3.13

- **Offline image cache** — internet images referenced by dashboards are now downloaded once by the integration, stored on your Home Assistant box, and served locally. Dashboards render fully offline and images load faster. Pressing **Sync** also refreshes the cached copies.
- **Background removal (chroma key)** — image widgets can strip a background colour to transparency (pick the colour, tolerance, and edge softness in the Dashable editor). Processed once per image, so kiosks pay no ongoing cost.

## v0.3.12

- Image widgets can now swap their image based on a condition (conditional styling → Image Source), with fade/dissolve or slide transitions between images.

## v0.3.11

- Weather widgets no longer show a stuck loading spinner in the panel. Their data source isn't available inside Home Assistant, so they now simply don't appear instead of spinning.

## v0.3.10

- WebRTC camera widgets now automatically reconnect after a transient stream error (e.g. a go2rtc/camera hiccup or network blip) instead of showing a stuck error until you refresh. Retries use a backoff and pause while the tab is hidden.

## v0.3.9

- Local Media widget (capture cards / webcams) now works in the panel over HTTPS: the configured device is matched by name so a device picked in the Dashable web app resolves inside Home Assistant. When Home Assistant is served over plain HTTP, the widget now shows a clear "needs HTTPS" message instead of silently disappearing.

## v0.3.8

- Dashable brand icon now shows in the Home Assistant integrations panel and HACS, using the built-in local brand images (Home Assistant 2026.3+).

## v0.3.7

- Fixed the Insight Graph widget failing to load its chart ("fetch failed") inside the panel — history is now fetched over the authenticated Home Assistant WebSocket instead of a REST call that required a token the panel doesn't have.
- Fixed the Web Snippet widget's page/media proxy not working in the panel.
- Fixed the color-light widget's power button still floating on top of other widgets regardless of stacking order.

## v0.3.6

- Fixed WebRTC camera streams timing out with "Called in wrong state: stable" — duplicate/late SDP answers from Home Assistant's WebRTC signaling are now ignored instead of breaking the stream.
- Fixed the color-light and color-picker widgets always rendering on top of other widgets regardless of stacking order.
- Fixed a stray top border on the color-picker's colour-temperature row when colours are disabled.

## v0.3.5

- Toolbar **Edit** button — opens the Dashable web editor.
- Expanded setup documentation and one-click "My Home Assistant" install badge.
- Dashable brand assets (icon + logo).

## v0.3.4

- Fixed-size dashboards anchor to the top-left (better for kiosks).

## v0.3.3

- Dashboard animated background effects (wallpapers) now render in the panel.

## v0.3.2

- Buttons that navigate to another dashboard now switch dashboards in-panel.

## v0.3.1

- Dashboard-level conditional visibility now works in the panel.
- Auto-hiding toolbar for full-screen dashboards.

## v0.3.0

- HACS **integration** with a config flow — no YAML.
- Syncs all dashboards from your Dashable account, stored locally.
- Dashboard **picker** and **Sync** button; offline-resilient.
- Dashboards stored sealed (compressed) on the Home Assistant box.
- Auto-versioned panel asset (no manual cache-busting).

## v0.2.x

- WebRTC camera streaming, display fonts, dark theme, seamless background.

## v0.1.0

- First preview: Dashable dashboards rendered inside Home Assistant.
