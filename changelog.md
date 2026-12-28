---
layout: default
title: Changelog
nav_order: 5
---

# Changelog

This page summarizes the user-facing changes on Alpha and in the integrated Beta and stable releases. For every release entry and technical fix, see the full [CHANGELOG.md](https://github.com/zol-wow/QUI/blob/alpha/CHANGELOG.md).

## Current Release · 5.6.0-alpha4

{: .important }
Back up your `WTF` folder before updating. Manual installs must copy every `QUI*` folder from the release zip into `Interface\AddOns\`.

One archive targets **WoW 12.2.0 PTR** and experimental **WoW Forever 1.60.2
PTR** (interfaces 120200 and 16002).

- Switching back to Character from Reputation or Currency keeps the Blizzard
  border and background from reappearing around the character model.
- Unit frames, nameplates and Cooldown Manager handle restricted health values
  when showing heal predictions, absorbs, execute highlights and combat bars.
  Nameplates also keep raid markers visible when Blizzard restricts the icon index.
- Power and missing-health text, totem timers and cooldown counts handle
  restricted combat values. Brewmaster Stagger shows the raw amount when
  the percentage is unavailable.
- Damage Meter and resource bars keep valid fills when the client cannot
  check a value’s permissions. Tooltips and icon overlays handle temporary
  restrictions on Blizzard frames.
- Forever bank tabs now use the correct bag slots when switching between
  character and account storage or changing pages. The flight map title and
  tabard controls follow Blizzard’s updated UI.

## v5.6.0-alpha3

- Cooldown Manager keeps its anchor chain in place when you summon or dismiss
  a pet in combat. Tracked Buff Icons can appear and expire while layout
  changes are restricted. Rows may have gaps while those restrictions are active.
- Action-button proc glows recover when a reused glow frame becomes accessible.
- Tooltip cursor follow, tooltip styling, and Quick Salvage handle temporary
  tooltip restrictions without forbidden-object errors.

## v5.6.0-alpha2

- Cooldown Manager skips restricted native frames during layout scans and
  safely handles restricted tooltips, keypress highlights, and proc glows.
- Owned action bars update cooldowns and spell alerts through code paths that
  support Retail PTR restrictions. The settings reload prompt uses Blizzard's
  supported confirmation.
- Damage Meter and Soul Fragments keep their text visible when restricted
  values prevent drawing a proportional fill.
- **Rotation Assist** follows Blizzard's setting until you make a choice
  in QUI. Changes from Settings, Search, or profile switches refresh the
  highlight. Button Glow allocates retry callbacks only when work is deferred.
- The minimap keeps Blizzard's detached zone header hidden across loading
  screens. Switching to a profile with the QUI minimap disabled restores
  the native header.

## v5.6.0-alpha1

Alpha incorporates stable **5.5.6** and Beta updates through **5.5.7-beta1**.
These updates include automatic Forever action-bar spell-rank upgrades, castbar
timing corrections, module switch synchronization, and the TradeSkillMaster
settings fix.

One archive targets **WoW 12.2.0 PTR** and experimental **WoW Forever 1.60.1
PTR** (interfaces 120200 and 16001). The API documentation and FrameXML use
Retail build **12.2.0.71269** and Forever build **1.60.1.71091**.

On Retail PTR, Cooldown Manager preserves its last layout when Blizzard
restricts access to native cooldown and aura frames. It retries when access
returns. Native proc alerts remain available during restrictions, and QUI
refreshes its spell glows when restricted overlay data becomes accessible.

Alpha retains the bank-cache migration for changing bag IDs, mail paging and
refresh skinning, and trainer money styling. Empty bag slots retain QUI's
background after native refreshes. The minimap's external-event shortcut
retains QUI's position through native updates and returns to Blizzard's layout
when QUI releases it.

## v5.5.8-beta3

> **Beta release.** One download supports Retail 12.1.7 and experimental WoW
> Forever 1.60.1 (interfaces 120107 and 16001).

### Added

- **Click-to-Edit** (top-right **Click to Edit** in `/qui`, or `/qui pick`):
  Click any live QUI element to open its setting. Alt-click cycles overlaps;
  Right-click or Esc cancels.
- **Settings Undo & Redo** (**Undo** / **Redo** in `/qui` footer, or
  `Ctrl+Z` / `Ctrl+Shift+Z` / `Ctrl+Y`): Global and group-scoped undo/redo
  across settings pages.
- **Conditional Spec & Activity Overrides** (**General > Overrides**):
  Auto-switch profile and layout overrides by spec and activity with
  layout-save protection.
- **Gear & Talent Loadouts** (**Quality of Life > Loadouts**): Switch gear and
  talent loadouts with delayed-update protection.
- **Integrated Group Finder** (**Quality of Life > Group Finder**): Opt-in
  Group Finder filters, helpers, and roster tools with privacy lifecycle
  handling.
- **Automatic Debuff Priority** (**Group Frames > Auras > Automatic Debuff
  Priority**, or **Auras > Group Frames**): Ranked debuff priority across aura
  strips while preserving private auras and pooled styles.
- **Nameplate Debuff Conditions** (**Nameplates > Auras** or **Auras >
  Nameplates** — add a tracked aura with **Health Bar Tint** & **Debuffs
  (Harmful)**): Match active or missing debuffs with unified filters, tint
  opacity, and stale-tint resets.
- **Per-Icon Talent Conditions** (**Cooldown Manager > Entries** — pick an
  Essential/Utility entry, then **Talent Conditions**): Show, hide, or style
  icons by talents across combat and spec swaps.
- **Party Interrupt Tracker** (**Gameplay > Combat > Party Interrupts**): Track
  party interrupt cooldowns with nameplate integration and live spell/timer
  updates.

### Performance

- **Faster login, `/reload`, and lower memory:** Split Options locales off
  startup with an `enUS` fastpath; fixed `profile` LoD so disabled `QUI_*`
  modules skip startup and deferred Layout Mode, Alts, and Blizzard LoD skins
  until opened; replaced the login defaults walk with an O(1) fingerprint and
  trimmed SavedVariables; staggered startup storage scanners and deferred
  combat bag scans to remove the `+0.5 s` post-login freeze.
- **Higher, steadier raid & Mythic+ FPS:** O(1) nameplate `UNIT_FLAGS` restyles
  with precompiled debuff tints and zero steady-state allocations; gated unused
  Group Frame events, stopped per-tick health relayouts, and cached debuff
  priority and missing-aura containers; deduplicated `UNIT_AURA` with a secret
  fastpath; scoped CDM aura rows and Unit Frame events while parking idle
  mirror, HUD visibility, and ToT pollers; localized Action Bar lookups and
  batched cooldown updates; pooled Damage Meter tables and parked idle Spell
  Reminder tickers.
- **Smoother combat-end transitions:** Consolidated 76 `PLAYER_REGEN_ENABLED`
  listeners into a shared combat queue (frame-0 protected work, staggered
  cosmetic work) with cached anchoring order and targeted subtree applies.
- **Lower idle CPU & snappier UI:** Memoized pixel-scaling, font fallback, and
  LibSharedMedia lookups; removed per-frame `OnUpdate` pollers on rounded
  surfaces; parked idle tickers and disabled unit events; eliminated
  first-keystroke Options search stalls and cached DB paths; cached Resource
  Bar styles/dividers, pooled Bag/Bank/Guild slots with item-info caching, and
  added a secret-safe Chat fastpath.

### Fixed

- **Inspect frame:** Fixed deferred combat blank titles, stale item-level
  flashes, Guild-tab sizing/background restores, and roster-swap tracking
  across chain pulls and unreadable GUIDs.
- **Resource Bars & Bags:** Refused client textures/fonts are no longer
  permanently cached, and resolved item levels survive Bag searches.
- **Aura Browse:** Fixed "Add all" and row clicks during spell catalog updates.
- **Combat & taint hardening:** Hardened anchoring/queue lockdown guards and
  secret-value paths on Retail and Forever.

## v5.5.8-beta2

> **Beta release.** One download supports Retail 12.1.7 and experimental WoW
> Forever 1.60.1 (interfaces 120107 and 16001).

### Added

- Independent **Party Frames** and **Raid Frames** toggles under
  **Group Frames > General** let you enable or disable QUI frames separately
  for party and raid while cleanly restoring Blizzard frames when disabled.
- Opt-in **Friendly Boss NPCs** frames under **Group Frames > General** display
  healable encounter units with targeting, unit menus, group click-casting, and
  an on-screen preview.
- Live party and raid pet frames now render through secure headers with
  targeting, click-casting, and roster updates.
- Separate party and raid dispel settings support displaying one to five dispel
  type icons per group frame with configurable spacing and growth direction.
- Custom role and class ordering under **Group Frames > Layout** lets you drag
  or reorder member priorities per layout, with optional **Split Melee and
  Ranged DPS** and **Ranged DPS First** sorting.
- Opt-in **Health Fading** under party and raid **Health** settings fades
  healthy frames above a chosen threshold while keeping out-of-range, offline,
  dead, and dispellable-debuff states clear.
- Opt-in **AFK**, **Main Tank**, **Main Assist**, **In Combat**, **PvP
  Objective**, and **Incoming Ping** indicators under **Group Frames >
  Indicators** with separate party and raid sizing and placement.
- **Show When Missing** for helpful tracked group-frame auras displays
  desaturated icons, squares, tints, or borders when tracked buffs are absent,
  including during restricted combat.
- **Undo** and **Redo** buttons beside **Unit Group** track up to 100 in-session
  Group Frames settings changes across party and raid views outside combat.
- Opt-in **My Nickname**, **Local Nicknames**, **Share My Nickname**, and
  **Show Shared Nicknames** controls under **Group Frames > Appearance** let
  consenting group members display custom frame names without affecting sorting,
  targeting, or click-casting.

### Fixed

- Tracked aura borders on group frames now update live during restricted combat
  using native aura slots.
- Group frame health, power, absorb, and incoming-heal bursts throttle per unit
  instead of delaying unrelated frames or re-running stale refreshes.
- Group frame targeted spell indicators reject conflicting unit evidence, clear
  promptly on retargets, and report accurate cast durations.
- **Smart Resurrection** now applies across all friendly click-cast bindings
  (mouse buttons, modifiers, keyboard keys, and scroll wheel) and updates when
  resurrection spells change.
- Per-spec default chat tabs no longer switch out of an open whisper tab on
  group-member specialization updates, and clicking a whisper tab no longer
  errors under restricted edit-box focus.
- Hovering QUI action buttons no longer overwrites configured keybind text
  colors with Blizzard's default range colors.
- Completed quest enemies on Forever clear their quest nameplate color and icon
  once objectives finish.
- Faded option sliders no longer show overlapping track lines behind the thumb.
- Micro menu alerts and reminders now stay on screen below top-edge buttons and
  remain hidden while their button is hidden or faded on Retail and Forever.

## v5.5.8-beta1

> **Beta release.** One download supports Retail 12.1.7 and experimental WoW
> Forever 1.60.1 (interfaces 120107 and 16001).

QUI 5.5.8-beta1 starts the next beta cycle with the fixes from stable 5.5.7,
including the Retail minimap header fix and the zone-label fix when switching
to a profile that disables QUI's minimap.

## v5.5.7

> **Stable release.** One download supports Retail 12.1.7 and experimental WoW
> Forever 1.60.1 (interfaces 120107 and 16001).

### Fixed

- On Retail 12.1.7, keep the detached Blizzard minimap header from appearing
  in the center of the screen when entering the world with QUI's minimap
  enabled.
- Hide the previous QUI zone label when switching to a profile that disables
  QUI's minimap.

## v5.5.7-beta2

> **Beta release.** One download supports Retail 12.1.7 and experimental WoW
> Forever 1.60.1 (interfaces 120107 and 16001).

### Fixed

- On Retail 12.1.7, keep the detached Blizzard minimap header from appearing
  in the center of the screen when entering the world. The Blizzard header
  remains available when QUI's minimap starts disabled.

## v5.5.7-beta1

> **Beta release.** One download supports Retail 12.1.7 and experimental WoW
> Forever 1.60.1 (interfaces 120107 and 16001).

QUI 5.5.7-beta1 starts the next beta cycle with the same addon behavior as
stable 5.5.6. It retains all the features and fixes listed below.

## v5.5.6

> **Stable release.** One download supports Retail 12.1.7 and experimental WoW
> Forever 1.60.1 (interfaces 120107 and 16001).

### Added

- Forever action bars automatically replace the previous highest spell rank
  when a higher rank is learned. **Auto-upgrade Spell Ranks** is enabled by
  default; deliberately lower ranks, macros, and items are preserved. Changes
  wait until you leave combat and your cursor is empty.

### Improved

- The Cooldown Manager spell picker hides lower spell ranks. Existing saved
  selections keep their assigned IDs.
- Filled bars use rounded borders on Retail and Forever, including swing
  timers and thicker border settings.

### Fixed

- TradeSkillMaster's settings window opens while QUI Chat is enabled instead
  of failing with an assertion error and an empty page.
- A module's **Enable** switch on its settings page, in search results, and in
  the setup wizard matches its sidebar switch when the module's addon is
  disabled for the current character.
- Turning a module on or off from search results or the setup wizard also
  enables or disables its addon for the current character, as the sidebar
  switch does.
- Unit-frame castbars on Retail and Forever update their progress, countdown,
  and finish time when damage delays a cast or changes channel timing.
- Refreshing boss casts longer than five seconds preserves their elapsed time
  instead of restarting the displayed duration.
- Empty bag and bank slots retain QUI styling instead of native background art.
- The spellbook filter dropdown uses QUI styling, and the expand/collapse
  control fits within its header.
- The Forever character panel includes the player's surname.
- Opening the Reminders Journal no longer attempts to restore invalid tier zero.
- Quest-interaction cast and channel bars show localized **Opening** instead of
  the internal **Opening - No Text** label, while preserving descriptive text.
- Prevent protected cooldown values from causing Lua errors in action bars,
  the cursor reticle, and action-button glows.
- Keep QUI's AceDB and LibRangeCheck fixes active when another addon loads
  an older copy first. Update LibSharedMedia to report rejected media assets.

## v5.5.6-beta4

The published 5.5.6-beta4 archive supports interfaces 120100, 120105, and 16001.

## v5.5.6-beta1

> **Beta release.** One download supports Midnight 12.1 live, Midnight
> 12.1.5 PTR, and experimental WoW Forever 1.60.1 (interfaces 120100,
> 120105, and 16001).

QUI 5.5.6-beta1 starts the next beta cycle from stable 5.5.5. It retains all
features and fixes listed below, with no new runtime behavior in this release.

## v5.5.5

> **Stable release.** One download supports Midnight 12.1 live, Midnight
> 12.1.5 PTR, and experimental WoW Forever 1.60.1 (interfaces 120100,
> 120105, and 16001).

QUI 5.5.5 brings the improvements from 5.5.4-beta2 and 5.5.4-beta3 to the
stable channel. It retains the features and fixes from 5.5.4.

### Improved

- **Appearance > Background Coloring** brings existing background controls
  together while retaining each feature's settings. Ready checks, alerts, and
  Forever swing timers also have matching controls on their own settings pages.
- **Bags > General > Window Colors** adds border and background overrides,
  including hide options, for bag, bank, guild bank, and search windows.
- **Level Difficulty Color** is available for player, target, target-of-target,
  focus, pet, and boss unit frames. It is off by default, preserves your chosen
  opacity, and falls back to the manual color when difficulty is unavailable.
  Colors use effective levels, refresh when you level up, and appear in previews.
- Forever shows first and last names by default on nameplates, individual unit
  frames, and party and raid frames. **Show Last Name** controls let you change
  this per frame or nameplate type; party targets inherit the party setting.
  Existing name-length limits still apply.

### Fixed

- Unit-frame name, level, health, and power text anchor to the health area,
  keeping bottom-anchored text above the power bar in live frames and settings
  previews.
- Selective profile exports retain background settings for status tracking bars,
  alerts, ready checks, and swing timers in their matching categories.
- Border Coloring navigation shows its category links on the first visit.
- Casts and channels use the action name when the game's display label
  is empty, while preserving the game-provided icon.

## v5.5.4

> **Stable release.** One download supports Midnight 12.1 live, Midnight
> 12.1.5 PTR, and experimental WoW Forever 1.60.1 (interfaces 120100,
> 120105, and 16001).

QUI 5.5.4 brings the fixes from 5.5.4-beta1 to the stable channel. It retains
the features and fixes from 5.5.3.

### Fixed

- Damage Meter handles restricted native icons safely and preserves Mythic+
  meter choices when importing profiles.
- Deleting every Damage Meter window stays saved after reload. Recreated
  windows start with fresh anchors.
- Rebuilding settings pages no longer retains resize callbacks from old widgets.
- Cooldown Manager avoids indexing incomplete category ordering data.
- Forever's Cooldown Manager composer shows labels and representative icons for
  additional consumable categories, slot icons for empty or uncached trinkets,
  and a question mark when a picker icon is unavailable.

## v5.5.3

> **Stable release.** One download supports Midnight 12.1 live, Midnight
> 12.1.5 PTR, and experimental WoW Forever 1.60.1 (interfaces 120100,
> 120105, and 16001).

QUI 5.5.3 brings the improvements from 5.5.3-beta1 through 5.5.3-beta5 to the
stable channel. It retains the features and fixes from 5.5.2.

### Improved

- Settings search covers more controls and opens their matching page, section,
  and selected unit or display. Navigation uses compact groups and individual
  Spell Reminder entries; cached pages retain editor state.
- Settings cards, pickers, and editors adapt to narrower windows. Opening
  inherited settings preserves shared values until edited.
- Blizzard windows, alerts, loot, tooltips, and status bars have refined styling.

### Fixed

- Layout Mode preserves linked mover spacing. Castbars and Objective Tracker
  placement survive combat reloads and native layout changes.
- Raid Buff reminders reappear after combat. Consumable settings honor
  character-specific choices, and bag contents remain visible during combat.
- Retail and Forever profile imports accept each other's full, selected, and
  nameplate exports while retaining payload validation. Spell and specialization
  data are not automatically converted between clients.
- Cooldown Manager setup notices wait for saved settings, native shortcuts use
  separate Spellbook and Talent buttons when available, and group-frame glow
  animations preserve opacity. Forever movement stats and swing timer styling
  preserve native values and behavior.

## v5.5.2

> **Stable release.** One download supports Midnight 12.1 live, Midnight
> 12.1.5 PTR, and experimental WoW Forever 1.60.1 (interfaces 120100,
> 120105, and 16001).

### Improved

- **Group-frame Cleanse-Ready Glow** has independent debuff scope, custom or
  per-type colors, opacity, and static, pulse, or moving-highlight animations.
  Previews reflect these choices separately from the dispel border.
- **Settings navigation** provides consistent sidebar links on pages with three
  or more available sections. Links follow selected settings, including action
  bars, and jump to the correct headings on first use. Pages switch without
  flashing, retain their scrolling area on resize, and keep expanded group-aura
  editors from overlapping following sections.
- **Spell Reminders and Layout Mode** have clearer controls, saved-reminder
  lists, stable previews, a picker for overlapping movers, a settings gear, and
  compact settings that fit their content. Power Infusion samples can be moved
  from the full recipient preview. Mover settings open the matching reminder,
  refresh saved anchors and offsets, and follow icon-size changes.
- **Startup and native panels** do less repeated action-bar and aura setup.
  Hidden Blizzard panels defer skinning until first shown, including in combat.
  Updated Retail and Forever API references.

### Fixed

- **Objective Tracker:** Max Height uses the full configured space and is
  restored during native refreshes, including supported combat updates. Quest
  and recipe text is measured with its styled font, preventing overlap and
  height flashes. Appearance refreshes no longer request shared native tracker
  updates; font changes take effect on the next native layout so text and
  measured spacing stay consistent. Collapse buttons retain QUI glyphs.
- **Combat and visibility:** Hidden essential and utility Cooldown Manager
  buttons no longer intercept clicks under supported mounted and out-of-combat
  visibility settings; the HUD appears before clicks resume. Raid frames show
  players joining previously empty allowed subgroups during combat, with group
  labels following visible frames. Info Bar icons use native secure clicks in
  combat. Spellbook and Talents also use native clicks outside combat to avoid
  secret-value cooldown errors; on Retail, both follow Blizzard's remembered
  Player Spells tab.
- **Reminders and saved state:** Reminder toggles update existing movers, and
  closing Layout Mode with the master switch off preserves each reminder's
  saved enabled choice. Entering combat restores normal cooldown output and
  hides samples while respecting hidden frames and anchors. Chat history loads
  before login messages and default-chat backfill. Reputation scans restore
  collapsed headers, including shared faction IDs. Missing raid-buff icons
  follow current spell ranks without changing saved selections.
- **Blizzard windows:** PlayerChoice windows, including the Codex, no longer
  grow taller on repeated opens. Character and Inspect recognize permanent
  glove enchants; Inspect models have more camera clearance. Trade rows and
  acceptance highlights align correctly. Loot, money, and collection alerts
  and Achievement hover highlights retain QUI styling. World Map quest and
  campaign text remains readable. Delve Companion's Adventure Guide tab keeps
  its own position. Character tabs and Close remain usable when enhancements
  are off. Stable windows no longer retain decorative artwork over QUI.
- **Compatibility and controls:** Rounded surfaces handle restricted Blizzard
  positioning, and font styling avoids recursive font-object updates. Paging
  arrows use native images instead of font-dependent symbols. The minimap's
  external-event shortcut remains clickable without its backdrop. Forever
  experience/reputation backgrounds align with their fills, and Hide Border
  (Top) supports newer minimap headers while restoring native effects when
  disabled or in Edit Mode.

## What's New in 5.5.3-beta1

### Improved

- Layout Mode preserves saved anchor spacing across linked movers when their
  dimensions change. **Open settings** selects the matching section and tab,
  scrolls them into view, and reveals the active navigation entry.
- Swing timer mover drawers focus on position and size. Gameplay and appearance
  controls remain in **Gameplay > Swing Timers**. On Forever, previews preserve
  native timer state; set Blizzard Edit Mode visibility to **Always** to let QUI
  control gameplay visibility.
- Blizzard windows, alerts, loot, tooltips, and the settings color picker have
  refined styling. Status tracking bars use shared border-color controls, with
  those choices included in profile exports.

### Fixed

- Cooldown Manager refreshes ability assignments after specialization changes.
  Its setup warning waits for settings to load and clears when the native
  cooldown viewer is enabled.
- Bag and bank item buttons that cannot be created during combat appear after
  combat ends. Group frames clear auras for disconnected players.
- Theme color changes preserve the selected settings tab and scroll position.
- The equipment durability indicator retains its saved QUI anchor through
  native positioning updates.
- On Forever, Character Pane movement speed and its tooltip reuse Blizzard's
  values without restricted speed calculations.

## What's New in 5.5.2-beta12

### Improved

- Group-frame Cleanse-Ready Glow has its own debuff scope, custom or per-type
  colors, opacity, and static, pulse, or moving-highlight animations. Settings
  previews reflect these choices independently of the dispel border.

### Fixed

- Hidden essential and utility Cooldown Manager buttons no longer intercept
  clicks under supported mounted and out-of-combat visibility settings. When
  combat makes the HUD visible, it appears before clicks are enabled.
- Inspect models have more camera clearance. Trade item rows and acceptance
  highlights align correctly, with duplicate decorative borders removed.
- Rated-loot, money, and collection alerts retain QUI styling through native
  animations. Achievement hover highlights use QUI styling.

## What's New in 5.5.2-beta11

### Changed

- Settings pages with three or more available sections now show direct section
  links in the left navigation. Smaller pages remain simple destinations, and
  links update with the selected unit, reminder, or data provider. Group Frames
  and Spell Reminders use this shared navigation.
- Startup avoids repeated action bar and aura setup. Hidden Blizzard panels
  defer skinning until they are shown.

### Fixed

- Saved chat history loads before new messages, preserving message order.
- Info Bar micro menu buttons route combat clicks through Blizzard's secure
  buttons. On Retail, Spellbook and Talents use Blizzard's remembered tab.
- Raid subgroup headers stay available for players who join during combat,
  while empty groups keep their labels hidden.
- Reputation scans restore collapsed headers correctly, including headers
  that share a faction ID.
- Font styling no longer recursively reapplies itself through native font
  object updates.

## Earlier Cumulative Alpha Integration

### Added

- **Encounter Debuffs** is a new Aura Display selection that hides player- and
  pet-applied debuffs and common noise. Existing displays keep their current
  selection until changed.
- **Spell Reminders** for Power Infusion, Innervate, and custom spells provide
  cooldown prompts, sounds, spoken alerts, and load conditions. Enable them
  under **Reminders → Spell Reminders**. Power Infusion adds offensive-buff
  tracking, group-frame highlights, focus alerts, and optional whisper-triggered
  priority or rotation lists; configured lists choose the recipient.
- **Recipe tooltips** show characters under **Can learn** and **Already known**,
  using each character's last checked result. Known or unlearnable recipes
  receive red tint in bags and storage when **Mark Unusable Items** is enabled.
  It defaults on for new profiles and the Starter Profile; existing settings
  are preserved.
- **Opening the Underlight Angler artifact** now shows the helper directly over
  the artifact window, on its tree tab. The overlay hides the Checklist tab;
  `/quiangler` opens the standalone helper on its Checklist tab.

### Fixed

- **Guild and Communities chat messages and input follow the global font**,
  including when the window loads after login.
- **Group frames appear reliably after a fresh login**, without requiring
  `/reload` to initialize them.

## v5.5.2-beta10

### Fixed

- Codex choice panels no longer grow taller each time they reopen.
- Objective Tracker appearance refreshes no longer schedule a shared Blizzard
  tracker update. Font changes that affect text size now wait for the next
  native layout update, preserving the measured spacing between objectives.

## v5.5.2-beta9

### Fixed

- Objective Tracker quest and profession recipe text now uses the correct layout
  height, preventing wrapped text and font changes from overlapping nearby items.
- Objective Tracker restores Max Height immediately during refreshes, including
  unrestricted combat updates, preventing extra objectives from briefly flashing
  before they are hidden.

## v5.5.2-beta8

### Fixed

- Expanded group aura settings retain their height so the Targeted Spells and
  Dispel sections below them no longer overlap the editor.
- Objective Tracker **Max Height** can expand beyond Blizzard's saved height,
  providing more room for tracked quests and recipes.

## v5.5.2-beta7

### Fixed

- Settings pages no longer flash or fade when switching modules or subpages.
  Navigation flyouts retain their entrance animation.
- Paging arrows use native images so fonts without triangle symbols no longer
  display missing-character boxes, including on vendor page buttons.

## v5.5.2-beta6

### Fixed

- Character and Inspect windows now recognize permanent glove enchants and show
  the missing-enchant marker when gloves have no enchant applied.
- Options navigation keeps its full scrolling area when the window is resized,
  including when layout updates briefly report a zero-height content area.
- World Map quest and campaign headers retain readable title and progress text
  after native updates, with campaign backgrounds below the text and spacing
  beneath the next objective.
- Objective Tracker collapse buttons keep their QUI plus/minus glyphs without
  native artwork reappearing behind them.

## v5.5.2-beta5 - 2026-10-17

### Fixed

- Spell Reminder settings list saved reminders, explain each control, and adapt
  their tabs and scrolling to the available space.
- Reminder previews preserve their position through settings updates. Power
  Infusion recipient previews are included in the drag area, and reminders
  expose their anchoring controls in Layout Mode.
- Layout Mode adds settings gears and a chooser for overlapping movers. Its
  settings panel adapts to its content, keeps controls from overlapping, and
  refreshes offsets and anchor selections when reopened.
- Reminder movers follow icon size and enable changes without resetting ongoing
  placement. Preview artwork stops during combat so normal cooldown displays
  and saved gameplay visibility take effect.
- Character window tabs retain the correct sizing and background when reopened.
  Disabling Character Pane enhancements leaves native tab sizing and controls
  unchanged.

## v5.5.2-beta4 - 2026-10-16

### Fixed

- Missing raid-buff icons now show the current spell rank after spell changes,
  while retaining saved spell selections and hidden-buff settings.
- The native external-event minimap shortcut remains visible and clickable when
  QUI hides the minimap backdrop.
- Character experience and reputation track backgrounds align with their native
  fill areas on WoW Forever.
- Stable windows no longer retain decorative footer, divider, and panel artwork
  over QUI styling. Native slot states, models, and controls remain intact.
- **Hide Border (Top)** supports the new WoW Forever minimap header textures and
  restores native hover and pressed effects when disabled or in Edit Mode.

### Compatibility

- Refreshed Retail and WoW Forever API and interface references. WoW Forever
  support remains experimental.

## v5.5.2-beta3 - 2026-10-16

### Fixed

- Fixed Lua errors when rounded surfaces update on Blizzard frames with
  restricted positioning. Rounded borders retain their native anchors and resume
  pixel alignment when measurements become available.

## v5.5.2-beta2 - 2026-10-15

### Fixed

- The Adventure Guide's Delves tab from Delve Companion no longer merges into
  the Dungeons tab. It sits between Suggested Content and Dungeons with QUI
  styling.

## v5.5.2-beta1 - 2026-10-15

### Beta Line

- Starts the 5.5.2 beta line from stable 5.5.1.
- Updates release versions only; runtime behavior is unchanged from 5.5.1.

## v5.5.1

> **Stable release.** One download supports WoW 12.1.0 live Retail,
> WoW 12.1.5 PTR, and WoW Forever 1.60.1 (interfaces 120100, 120105, and 16001).
> Forever support remains experimental.

### Fixed

- Fixed a Lua error that could interrupt the loot window when transmog markers
  were enabled, including for items such as Stinging Nettle.

## v5.5.1 - 2026-10-13

### Fixed

- Fixed a Lua error that could interrupt the loot window when transmog markers
  were enabled, including for items such as Stinging Nettle.

## v5.5.1-beta1 - 2026-10-13

### Fixed

- Fixed a Lua error that could interrupt the loot window when transmog markers
  were enabled, including for items such as Stinging Nettle.

## v5.5.0

> **Stable release.** One download supports WoW 12.1.0 live Retail,
> WoW 12.1.5 PTR, and WoW Forever 1.60.1 (interfaces 120100, 120105, and 16001).
> Forever support remains experimental.

QUI 5.5.0 brings the improvements since stable 5.3.1 to the stable channel,
including Spell Reminders, the Underlight Angler Helper, Satin appearance,
expanded native-window styling, and Forever compatibility.

### Added

- **Spell Reminders** provide cooldown prompts, sounds, spoken alerts, and load
  conditions for Power Infusion, Innervate, and custom spells. Enable them under
  **Reminders → Spell Reminders**; they default to Off. **Power Infusion
  coordination** adds offensive-buff tracking, group-frame highlights, focus
  alerts, and optional whisper-triggered priority or rotation lists. Configured
  lists choose the recipient. Estimated early alerts are optional and never
  mark a spell ready.
- **Underlight Angler Helper** provides an unlock checklist, a restored artifact
  trait tree with purchase confirmations, and fishing tips for alts. The module
  ships enabled and can be toggled under **Module Addons**. `/angler` or
  `/quiangler` opens the standalone Checklist; opening the Underlight Angler
  artifact shows the helper on its tree tab, without the Checklist tab.
- **Quality of Life → Automation** adds optional automatic resurrection
  acceptance and appearance-buff removal, both Off by default. Resurrection
  modes are separate for dungeons, raids, PvP, and the open world; hold Shift to
  keep an offer manual. Appearance removal lets you select supported
  transformations and profession outfits, waits for combat and aura
  restrictions to end, and preserves fishing outfits while casting. **Keystone
  Reroll Reminder** shows “Re-roll key?” after eligible dungeon completions;
  it defaults to enabled for 15 seconds, with Off and 15/30/60-second controls.
- **Damage Meter result sharing** sends the selected metric and segment to
  Party, Raid, or Whisper from **Share Results**. Choose Top 3, Top 5, Top 10,
  or All; the default is five data rows, All is capped at 40, and reports use
  the shared chat-throttling queue.
- **Encounter Debuffs** is a new Aura Display selection that hides player- and
  pet-applied debuffs and common noise. Existing displays retain their selected
  filter until changed.

### Improved

- **Satin appearance and rounded native controls** give QUI surfaces, bars,
  icons, and Blizzard windows a consistent finish while retaining configured
  colors and native interactions. Satin is the default; the profile-selectable
  Legacy finish remains available. **Objective Tracker appearance** now offers
  theme, custom-color, transparent, or Blizzard-opacity backgrounds,
  independent opacity, and shared or custom border colors. These controls are
  included in profile exports.
- **Settings navigation and previews** have streamlined layouts, responsive
  sizing, section navigation, updated search routes, and translations. Pages
  build when selected and search jumps wait for layout to settle. Nameplate
  previews fit their viewport, with preview controls accessible by scrolling.
- **Layout Mode and Aura Displays** preserve precision when moving or nudging
  anchored groups. Shift-drag aligns frame edges, detaching clears pending
  anchors, and right-click settings for aura displays and groups expose
  **Anchor To**, attachment points, and offsets. Vertical growth, wrapping,
  outlines, and row spacing match live layouts; action-bar size and spacing
  previews update their buttons while dragging.
- **Recipe tooltips and bag tinting** show which characters can learn a recipe
  or already know it, using each character's last checked result. Known or
  unavailable recipes receive red tint when **Mark Unusable Items** is enabled;
  it defaults on for new profiles and the Starter Profile, while existing
  saved choices remain intact. **Damage Meter text without outlines** gains a
  black shadow and readable fills on bright bars, preserving hue and opacity.
- **Forever compatibility** includes native swing timer appearance and Layout
  Mode controls, native combo points and druid mana, character stats and sidebar
  navigation, bank and group frames, mouse-button clickcasting, Quick Salvage,
  and optional Legacy System and Pet Stable skins, both Off by default.
  Blizzard handles swing timing. Profile exports identify their client and
  reject imports tagged for a different client; existing untagged exports remain
  compatible. GSE integration remains unavailable on Forever.

### Fixed

- **Combat and cooldown updates** respect native receiver restrictions and
  repaint deferred Action Bar, Group Frame, bag, and world-map teleport
  cooldowns when allowed. Consumable-check layout waits until combat ends,
  Spell Reminders retry initialization when restrictions lift, and Cooldown
  Manager reuses released icons. Hidden player castbars retain Edit Mode
  geometry, and action-bar range indicators avoid duplicate scans while keeping
  range tint active independently of usability coloring.
- **Profiles survive character-identity changes**, including existing regional
  character-name changes and Forever talent-group specialization switching.
  Existing long profile names remain selected after login and work with profile
  and specialization selection; new names retain the supported length limit.
  Forever reload buttons and confirmation dialogs use the supported reload path.
- **Native windows retain their layout and controls**, including World Map
  navigation and campaign headers, character tabs and model controls, and
  protected Spellbook sizing after combat. Rounded surfaces avoid errors from
  restricted coordinates. Journals, achievements, professions, auctions,
  social panels, mail, and interaction dialogs style recycled rows correctly;
  hidden bank, guild-bank, and macro icon selectors no longer fail before first
  opening. Standalone item and pet tooltips keep native content layout, status
  bars retain hover tooltips, and Suggested Content paging arrows remain readable.
- **Objective Tracker and loot layouts stay consistent.** The tracker retains
  its configured anchor during native panel updates, and scenario text stages
  keep native spacing and height with QUI-styled headers, countdowns, and bars.
  Loot notifications refresh changed or empty slots; loot windows preserve
  scrolling and click controls, and timers follow remaining time. Loot History
  has matching timer borders, scrollbar styling, and a visible resize grip;
  setting changes take effect on reload, with consistent installed artwork if
  reload is deferred. Encounter power bars retain native timers.
- **Bags, group frames, chat, and movable panels refresh reliably.** Category
  bags honor sort key and reverse settings after sorting, stack changes, and
  item-detail updates. Group frames initialize on a fresh login without a
  reload. Guild and Communities messages and input follow the global font;
  unroutable channel notices are skipped and guild communication respects
  speaking permissions. Gold tooltips deduplicate legacy realm-name aliases.
  Selected movable panels stay in front, Talents opens safely when mover setup
  is disabled or deferred, and loot windows and previews use the supported
  item-quality color API.

## v5.5.0 - 2026-10-11

> **Stable release.** One download supports WoW 12.1.0 live Retail,
> WoW 12.1.5 PTR, and WoW Forever 1.60.1 (interfaces 120100, 120105, and 16001).
> Forever support remains experimental.

QUI 5.5.0 brings the improvements since stable 5.3.1 to the stable channel,
including Spell Reminders, the Underlight Angler Helper, Satin appearance,
expanded native-window styling, and Forever compatibility.

### Added

- **Spell Reminders** provide cooldown prompts, sounds, spoken alerts, and load
  conditions for Power Infusion, Innervate, and custom spells. Enable them under
  **Reminders → Spell Reminders**; they default to Off. **Power Infusion
  coordination** adds offensive-buff tracking, group-frame highlights, focus
  alerts, and optional whisper-triggered priority or rotation lists. Configured
  lists choose the recipient. Estimated early alerts are optional and never
  mark a spell ready.
- **Underlight Angler Helper** provides an unlock checklist, a restored artifact
  trait tree with purchase confirmations, and fishing tips for alts. The module
  ships enabled and can be toggled under **Module Addons**. `/angler` or
  `/quiangler` opens the standalone Checklist; opening the Underlight Angler
  artifact shows the helper on its tree tab, without the Checklist tab.
- **Quality of Life → Automation** adds optional automatic resurrection
  acceptance and appearance-buff removal, both Off by default. Resurrection
  modes are separate for dungeons, raids, PvP, and the open world; hold Shift to
  keep an offer manual. Appearance removal lets you select supported
  transformations and profession outfits, waits for combat and aura
  restrictions to end, and preserves fishing outfits while casting. **Keystone
  Reroll Reminder** shows “Re-roll key?” after eligible dungeon completions;
  it defaults to enabled for 15 seconds, with Off and 15/30/60-second controls.
- **Damage Meter result sharing** sends the selected metric and segment to
  Party, Raid, or Whisper from **Share Results**. Choose Top 3, Top 5, Top 10,
  or All; the default is five data rows, All is capped at 40, and reports use
  the shared chat-throttling queue.
- **Encounter Debuffs** is a new Aura Display selection that hides player- and
  pet-applied debuffs and common noise. Existing displays retain their selected
  filter until changed.

### Improved

- **Satin appearance and rounded native controls** give QUI surfaces, bars,
  icons, and Blizzard windows a consistent finish while retaining configured
  colors and native interactions. Satin is the default; the profile-selectable
  Legacy finish remains available. **Objective Tracker appearance** now offers
  theme, custom-color, transparent, or Blizzard-opacity backgrounds,
  independent opacity, and shared or custom border colors. These controls are
  included in profile exports.
- **Settings navigation and previews** have streamlined layouts, responsive
  sizing, section navigation, updated search routes, and translations. Pages
  build when selected and search jumps wait for layout to settle. Nameplate
  previews fit their viewport, with preview controls accessible by scrolling.
- **Layout Mode and Aura Displays** preserve precision when moving or nudging
  anchored groups. Shift-drag aligns frame edges, detaching clears pending
  anchors, and right-click settings for aura displays and groups expose
  **Anchor To**, attachment points, and offsets. Vertical growth, wrapping,
  outlines, and row spacing match live layouts; action-bar size and spacing
  previews update their buttons while dragging.
- **Recipe tooltips and bag tinting** show which characters can learn a recipe
  or already know it, using each character's last checked result. Known or
  unavailable recipes receive red tint when **Mark Unusable Items** is enabled;
  it defaults on for new profiles and the Starter Profile, while existing
  saved choices remain intact. **Damage Meter text without outlines** gains a
  black shadow and readable fills on bright bars, preserving hue and opacity.
- **Forever compatibility** includes native swing timer appearance and Layout
  Mode controls, native combo points and druid mana, character stats and sidebar
  navigation, bank and group frames, mouse-button clickcasting, Quick Salvage,
  and optional Legacy System and Pet Stable skins, both Off by default.
  Blizzard handles swing timing. Profile exports identify their client and
  reject imports tagged for a different client; existing untagged exports remain
  compatible. GSE integration remains unavailable on Forever.

### Fixed

- **Combat and cooldown updates** respect native receiver restrictions and
  repaint deferred Action Bar, Group Frame, bag, and world-map teleport
  cooldowns when allowed. Consumable-check layout waits until combat ends,
  Spell Reminders retry initialization when restrictions lift, and Cooldown
  Manager reuses released icons. Hidden player castbars retain Edit Mode
  geometry, and action-bar range indicators avoid duplicate scans while keeping
  range tint active independently of usability coloring.
- **Profiles survive character-identity changes**, including existing regional
  character-name changes and Forever talent-group specialization switching.
  Existing long profile names remain selected after login and work with profile
  and specialization selection; new names retain the supported length limit.
  Forever reload buttons and confirmation dialogs use the supported reload path.
- **Native windows retain their layout and controls**, including World Map
  navigation and campaign headers, character tabs and model controls, and
  protected Spellbook sizing after combat. Rounded surfaces avoid errors from
  restricted coordinates. Journals, achievements, professions, auctions,
  social panels, mail, and interaction dialogs style recycled rows correctly;
  hidden bank, guild-bank, and macro icon selectors no longer fail before first
  opening. Standalone item and pet tooltips keep native content layout, status
  bars retain hover tooltips, and Suggested Content paging arrows remain readable.
- **Objective Tracker and loot layouts stay consistent.** The tracker retains
  its configured anchor during native panel updates, and scenario text stages
  keep native spacing and height with QUI-styled headers, countdowns, and bars.
  Loot notifications refresh changed or empty slots; loot windows preserve
  scrolling and click controls, and timers follow remaining time. Loot History
  has matching timer borders, scrollbar styling, and a visible resize grip;
  setting changes take effect on reload, with consistent installed artwork if
  reload is deferred. Encounter power bars retain native timers.
- **Bags, group frames, chat, and movable panels refresh reliably.** Category
  bags honor sort key and reverse settings after sorting, stack changes, and
  item-detail updates. Group frames initialize on a fresh login without a
  reload. Guild and Communities messages and input follow the global font;
  unroutable channel notices are skipped and guild communication respects
  speaking permissions. Gold tooltips deduplicate legacy realm-name aliases.
  Selected movable panels stay in front, Talents opens safely when mover setup
  is disabled or deferred, and loot windows and previews use the supported
  item-quality color API.

## v5.5.0-beta3 - 2026-10-11

### Fixed

- World Map navigation and campaign headers preserve native layout state while
  retaining QUI styling.
- Scenario text stages retain native spacing and height while their headers,
  countdowns, and status bars keep QUI styling.
- Loot History's countdown fits its track and follows remaining time, with
  matching timer borders, scrollbar styling, and a visible resize grip.
- Loot History setting changes take effect on reload. Deferring the reload keeps
  the installed timer layout and artwork consistent.

## v5.5.0-beta2 - 2026-10-11

### Added and Changed

- **Objective Tracker appearance controls** offer QUI theme, custom-color,
  transparent, or Blizzard-opacity backgrounds, independent background opacity,
  and shared or custom border colors. These settings are included in profile
  exports.
- **Settings pages build when selected**, with section and search jumps waiting
  for the layout to settle. Nameplate previews fit their viewport and keep
  preview controls accessible by scrolling.

### Fixed

- The Objective Tracker stays at its configured anchor during native panel
  updates, and Layout Mode moves its holder with consistent scaled coordinates.
- Scenario headers, countdowns, and status bars retain QUI styling during native
  widget updates. Simple stages use tighter spacing while preserving native
  timers, layout, and interactions.
- Character tabs retain native state and ownership. Protected Spellbook control
  sizing waits until combat ends.
- Rounded surfaces handle restricted native coordinates and dimensions without
  secret-value comparison or arithmetic errors.
- Forever bank bag slots receive quality borders, and unavailable live bank
  choices are disabled. Social invite borders fit their controls, and the
  Encounter Journal keeps its circular overview portrait.

## v5.5.0-beta1 - 2026-10-10

> **Alpha promoted to Beta.** One download supports WoW 12.1.0 live Retail,
> WoW 12.1.5 PTR, and WoW Forever 1.60.1 (interfaces 120100, 120105, and 16001).
> Forever support remains experimental.

### Added and Changed

- **Satin appearance** provides a profile-selectable finish across QUI surfaces
  and icons, with matching Starter profile defaults.
- **Rounded native panels and controls** extend consistent styling across
  Blizzard windows, character controls, gameplay displays, bars, and icons while
  preserving native interactions, configured borders, and profession colors.
- **Native window refinements** cover journals, achievements, professions,
  auction listings, social panels, mail, and interaction dialogs, including
  recycled rows and controls. Character and Inspect windows retain native
  model controls and Forever sidebar geometry.
- **Options navigation and previews** use streamlined layouts, responsive sizing,
  and updated search routes and translations.
- **Forever client support** includes native swing timer controls, resource bars,
  character stats and sidebar behavior, bank and group frames, clickcasting,
  Quick Salvage, and optional Legacy System and Pet Stable skins. Profile exports
  identify their client to prevent importing settings from a different client.
- **All Beta11 features and fixes remain included**, including Spell Reminders,
  Encounter Debuffs, recipe knowledge tinting, the Angler overlay checklist,
  Guild and Communities fonts, and cold-login group frame initialization.

### Fixed

- Existing bag profiles retain their saved unusable-item tint preference.
- Spell Reminders retry initialization when execution restrictions end.
- Existing long profile names remain selected after login and continue to work
  with profile selection and specialization switching. New profile names retain
  the supported length limit.
- Existing profiles survive regional character-name changes, and Forever
  specialization profiles follow the native talent groups.
- Hidden bank, guild-bank, and macro icon selectors no longer trigger a
  ScrollBox initialization error before their first opening.
- Standalone item and pet-ability tooltips receive matching chrome while
  preserving their native content layout. Status tracking bars retain hover
  tooltips, and Suggested Content paging shows readable arrows.

## What's New in 5.5.0-ptr-alpha10

### Forever Native Compatibility and Skinning

- **Forever build 70205 uses QUI's shared secure controls again**, including
  owned action buttons, paging, flyouts, press-and-hold, group headers, hover
  keyboard/wheel clickcasting, chat visibility, and protected panel movement
  and scaling. This follows Blizzard's repaired secure-environment load order.
  GSE integration remains unavailable, and Quick Salvage remains outside combat.
  Native Cooldown Manager preview textures now stay under Blizzard's ownership.
- **The current Forever character sidebar supports all four tabs**: stats,
  equipment, titles, and pet. Character and Inspect skins follow native mode
  tabs and acquired stat rows; switching away from the character equipment
  page removes QUI overlays and restores the native panel bounds.
- **Existing skins follow the native windows loaded on Forever**, including
  Group Finder, professions, Collections, and currency/statistics panels.
  Flight Map skinning also covers the native taxi window, and Guild Registrar
  skinning covers the guild charter window. New **Legacy System** and **Pet
  Stable** skins are optional and default to Off; native selection, rewards,
  dragging, and purchase controls retain Blizzard's behavior.
- **Loot updates retain the open window's position and make every slot
  reachable**, preserving modified-click and master-loot context. Roll timers
  follow native remaining time, including queued and restored rolls; cancelling
  all rolls clears their queue. Encounter power bars handle maximum-power
  changes, while vehicle health/mana visibility, buff timers, and pitch controls
  stay native. Vehicle geometry changes wait until combat ends.
- **Selective skin exports and imports retain optional panel choices**, and
  settings search includes both client variants while showing controls for
  your client. Forever omits the Keystone skin control because its client does
  not load that native window. See the
  [Forever support strategy](blizzard/forever-support-strategy).

### Included Beta Additions

- **Keystone reroll reminder duration** can be set to **15, 30, or 60 seconds**
  under **Quality of Life → Automation**. The default remains 15 seconds;
  changes apply to the next reminder and are included in profile exports.
- **Underlight Angler Helper** adds an unlock checklist, a restored artifact
  trait tree with purchase confirmations, and fishing tips for alts. Open it
  with `/angler` or `/quiangler`; configure it under **Module Addons**.
- **Keystone Reroll Reminder** can be enabled or disabled under **Quality of Life
  → Automation** and defaults to enabled.
- **Share damage-meter results** from the window header's **Share Results** menu
  to Party, Raid or Whisper. Select **Rows → Top 3 / Top 5 / Top 10 / All**;
  five data rows plus the heading is the default, and All is capped at 40 rows.
  The choice is saved per window. Instance groups use instance chat, and outgoing
  reports use the shared chat-throttling queue.
- **Keystone reroll reminder** displays a large “Re-roll key?” prompt after a
  non-practice dungeon completion when the completed key level is at least your
  refreshed owned key level. The prompt expires after the configured duration,
  which defaults to 15 seconds.
- **Optional appearance-buff removal** under Quality of Life → Automation lets
  you choose which supported transformations and profession outfits to remove.
  The feature defaults to Off.
  Removal waits until combat and aura restrictions end, and fishing outfits
  stay active while casting. Equipped transmog and class forms are unchanged.

### Included Beta Fixes

- **Shift-drag anchoring in Layout Mode aligns frame edges flush**, with left,
  center, or right alignment above and below a target, and top, center, or bottom
  alignment beside it. Moving and nudging anchored frames preserve alignment
  without rounding drift, and detached frames stay detached when changes are saved.
- **Aura Display outlines and previews match vertical growth and wrapping**,
  including icon spacing, row spacing, and edge alignment. Right-clicking an
  individual display or group in Layout Mode opens its Position controls,
  including **Anchor To** and offsets.
- **Action-bar buttons update while dragging size and spacing settings**,
  keeping the preview consistent with the actual button layout.
- **Category bag views honor the selected sort key and reverse order** and
  refresh when sort settings, item details, or stack counts change. Completing
  a sort also refreshes the bag view.
- **Keystone reroll reminders retry unavailable owned-key data for up to five
  seconds** after completion instead of stopping after the first check.
- **Consumable-check layout waits until combat ends**, including ready checks,
  avoiding protected UI work during combat.
- **Gold tooltips no longer double-count characters whose realm name changed
  punctuation or spacing**, such as Kelthuzad and Kel'Thuzad. Removing a
  character also clears matching legacy entries so they stay removed.
- **Action-bar range indicators avoid duplicate full-bar scans** on clients with
  native range events. Range tint remains active when usability coloring is off,
  and configured hidden buttons are tracked before they become visible.
- **Chat skips channel notices that have no valid destination**, matching native
  chat routing while preserving invitations and system errors.
- **Guild addon communication respects speaking permissions**, avoiding automatic
  guild messages when you cannot speak in guild chat. Group communication remains
  available.
- **Opening Talents avoids a panel-initialization error** when movable-panel
  setup is disabled or deferred.
- **Resurrection automation accepts eligible raid offers reliably**, including
  offers without a visible popup. Out of Combat mode checks the resurrector's
  combat state, accepts unidentified offerers, and preserves the Shift override
  and recovery exclusions.
- **Cooldown Manager reuses released icons**, preventing abandoned frames from
  accumulating during repeated layout changes. Hiding the Blizzard player
  castbar also preserves the geometry needed by Edit Mode.
- **Movable Blizzard panels stay in front when selected**, including during
  merchant updates. Party keystones follow the instance window, the lust timer
  stays below other panels, and extra ability buttons retain safe layout ownership.
- **Battle.net friend invite menus hide disabled entries for other games**,
  keeping the available invite choices easier to find.
- **Damage Meter text is easier to read without font outlines.** Bright fills
  automatically darken behind light text while preserving their hue and opacity,
  and unoutlined window text gets a black shadow. Dark-text and outlined bar
  styles keep their original fills.

## What's New in 5.5.0-ptr-alpha9

Historical release notes from September 18, 2026. The storage and verification
caveats below describe that release at the time; they are not current Alpha10
limits. The alpha8 upgrade guidance still applies.

### Account-Wide Storage Restored

- **Forever and Retail now both use account-wide `QUIDB` and `QUI_StorageDB`.**
  Alpha8's Forever-only character-local workaround has been removed because it
  did not establish a reliable fix. Early SavedVariables loading is retained.
- **The reported Forever persistence issue remains unresolved.** Restoring the
  original storage declaration does not establish that settings will persist.

{: .warning }
**Before updating from alpha8 on Forever, export any profile settings you want
to keep and back up your `WTF` folder.** Alpha8's character-local data is **not
automatically migrated back** to account-wide storage. After updating, import
your same-client profile export to restore those settings if needed. Profile
exports do not include tracked data in `QUI_StorageDB`; keep the full `WTF`
backup to preserve that data.

### Included from Alpha8

- **Native swing timers now have QUI controls** under Gameplay → Swing Timers.
  Configure main-hand, off-hand, and ranged bars independently, including size,
  texture, text, and visibility. Layout Mode previews all three bars and lets
  you move and resize them while Blizzard continues to handle weapon timing.
- **QUI's bank and group frames now have Forever support.** The custom bank
  uses native bag equipment and purchase controls, with paging in the All view.
  Party, raid, and spotlight frames use native group-header controls; mouse
  buttons and modifier clickcasting are available.
- **Quick Salvage works outside combat**, and Blizzard Frame Mover can position
  registered, open native panels while preserving Blizzard's clamping.
- **Resource bars support rogue and energy-form druid combo points**, plus mana
  in other non-mana druid forms. Defensive suggestions use known spells from
  upstream class metadata; manual spell IDs remain available.
- **Character stats follow Forever's native categories, values, and tooltips**,
  including corrected resistance labels. The stats panel fits its native
  viewport, refreshes after stat changes, and follows the correct sidebar tabs.

### Included from Alpha7

- **Auto Accept Resurrection** under QoL → Automation offers separate settings
  for dungeons, raids, PvP, and the open world. Each defaults to **Off**, with
  **Out of Combat** and **Always** options. **Always** also accepts battle
  resurrections during combat. Hold **Shift** when an offer arrives to keep it
  manual; offers with resurrection sickness or a recovery delay stay manual.
- **Damage Meter automatically darkens bright bars behind light text when an
  outline is disabled**, improving readability for colors such as priest white
  and rogue yellow. No-outline text also receives a shadow. This applies to
  the main meter, spell and target breakdowns, and death recaps.
- **Forever profile identity migration preserves character selections and
  Cooldown Manager ownership within the loaded database.** This is separate
  from the storage declaration change above, which does not migrate alpha8's
  character-local data.
  Invalid profile names are rejected before creation,
  selection, or spec assignment; invalid saved spec mappings are skipped
  without deleting their data.
- **Forever Reload buttons and confirmations use the client's supported
  reload action**, including the settings sidebar and post-combat prompt.
- **Forever character tabs and reputation bars avoid the reported layout and
  styling errors.** Native main-bar dividers stay hidden, the Info Bar Legacy
  button opens its panel, and item-quality colors use the supported API.
- **Secure-execution and Cooldown Manager workarounds now apply across Forever
  builds**, retaining native action-button and group-control behavior and
  avoiding missing-icon errors in Edit Mode previews.

### Included from Alpha6

- **The same alpha archive now supports WoW Forever 1.60.1 and Midnight
  12.1.5 PTR.** Type `/qui client` to check the detected client and build.
- **Forever keeps Blizzard's action buttons** while
  avoiding its reported secure-execution failure. QUI styles and positions
  native action bars, waits for settings registration, and
  prevents native layout changes from creating circular anchors.
- **Collections tabs open and switch without the reported script-hook error**,
  keeping their icons and selected-tab highlight. Chat hyperlink handling
  also avoids constructing an incomplete native chat frame.
- **New profile exports identify their client**, and imports reject a different
  tagged client before applying settings. Older untagged exports remain accepted.

### Alpha9 Limits (Historical)

Alpha10 restores the secure controls listed above; the following describes
alpha9 as released on September 18, 2026.

- **GSE integration remains unavailable.** Hover keyboard and mouse-wheel
  clickcasting are also unavailable; saved bindings are retained.
- **Protected-frame movement is limited to registered, open native panels.**
  Arbitrary protected popups and protected scaling remain unsupported. Native
  action-bar controls remain subject to Blizzard's Edit Mode limits.
- **Defensive suggestions are not a complete Forever dataset.** Known-spell
  filtering does not verify every effect, and other resource mappings still
  need client-specific verification.
- **Forever persistence remains unresolved.** Both clients use account-wide
  storage again, but alpha8's character-local data is not automatically migrated.
- Headless checks cover both clients. Combat behavior, native skins, spell/spec
  defaults, and other gameplay-specific features still need live verification.
  See the [Forever support strategy](https://github.com/zol-wow/QUI-docs/blob/alpha/blizzard/forever-support-strategy.md).

### Included PTR Features and Fixes

- **Stable 5.3.1 fixes are now included**, covering native buff placement,
  centered buff rows, target and focus aura refreshes, chat realm names,
  new raid-member sizes, upgraded bag item levels, and imported macro names.
- **Pandemic glows follow the configured icon size when WoW restricts
  frame dimensions**, including after resizing, while retaining the chosen
  glow style, color, and offsets.
- **The custom Info Bar Shop button is restored**, preserving existing settings
  and its established opening and closing behavior.
- **PTR aura controls add optional caster labels, pandemic pulses, and entry
  flashes.** Search uses native Unicode case folding.
- **Possession abilities stay visible and keep your usual keys**, including
  after fade timers expire. Raid markers remain visible with restricted values.
- **Encounter-gated Aura Displays prepare before combat**, and individual
  previews restore group packing when closed. Imports validate legacy duration
  settings, and aura sound settings reconcile without render-time changes.
- **Damage Meter keeps the selected death recap across refreshes**, and boss
  castbars coalesce deferred retries and cancel them when the cast ends.
- **Cooldown Manager explains when Blizzard's native viewers are disabled.**
  Microbar ownership recovers after Blizzard releases it.

## Previous Release: 5.3.1

{: .warning }
**WoW 12.1 only.** This build targets patch 12.1 (interface 120100) and will not load on the 12.0.x client.

QUI 5.3.1 brings the beta improvements to stable. It adds optional defensive reminders, bonus-roll filtering, and
group-frame visibility options, with fixes for combat whispers, arena target
class colors, rotation suggestions, castbar anchors, and settings search.
It also updates Cooldown Manager aura tracking, buff layouts, glow refreshes,
and chat recipient routing, reduces startup and raid-frame work, and fixes
restricted achievement messages and saved minimap datatext positions.
The latest fixes keep buff icons from duplicating in combat, center visible
buff rows, refresh auras when target or focus changes, and honor pandemic
glow styles and chat realm-name preferences.
Native aura sound and text-to-speech configuration stays in Blizzard's
Cooldown Manager editor to prevent protected aura and cooldown errors.
New raid members now use your configured frame size. Native buff slots stay
distinct through combat, glow sizing avoids restricted-value errors, upgraded
bag items retain their correct item levels, and imported click-cast macros
keep their names.

{: .important }
Back up your `WTF` folder before updating. Manual installs must copy every `QUI*` folder from the release zip into `Interface\AddOns\`.

## What's New in 5.3.1

### Added

- **Reminders is a new optional module, off by default**, with defensive
  callouts driven by BigWigs, DBM, or Blizzard's encounter timeline. Configure
  per-spec defensive priorities and boss abilities under Gameplay → Reminders,
  with movable callouts, sound or text-to-speech, optional chat, and CDM glows.
- **Bonus Roll filters** under Quality of Life let you hide prompts by raid
  difficulty, boss, dungeon or Delve, or set a Mythic+ minimum key level.
  Filtering is off by default and saved per profile. Recover an unexpired
  hidden offer through its chat link, the settings page, or `/qui bonusroll show`.
- **Group Frames can hide raid groups 7 and 8 in Mythic raids**, while keeping
  those groups visible outside Mythic.
- **Group Frames can hide unit tooltips during combat.**

### Changed

- **Settings load when needed**, reducing startup work and avoiding repeated
  skin refreshes when the settings window is created.
- **Raid frames prepare only the selected layout** and reuse unit buttons,
  reducing allocations and repeated styling during roster updates.
- **Cooldown Manager uses Blizzard's native aura tracking for custom entries**,
  including Buff Bars, fallback Buff Icons, and custom containers. Aura alert
  settings explain native sound and text-to-speech limitations.

### Fixed

- **New party and raid members use your configured frame dimensions**,
  including separate raid groups, self frames, and spotlights.
- **Native Cooldown Manager proc and cast-highlight glows avoid restricted
  size errors**, preserving your chosen glow style and offsets.
- **Native buff slots stay distinct and retain their placement in combat**,
  keeping related buffs from collapsing into one icon and hiding duplicate
  base icons behind managed aura displays.
- **Bag item levels stay correct for upgraded copies of the same item**,
  with cached details kept separately for each item link.
- **Imported click-cast macros keep their names in the binding list**,
  instead of displaying only “Macro”.

- **Cooldown Manager keeps custom buff icons from duplicating in combat**
  when WoW restricts aura configuration.
- **Centered mixed buff rows follow the visible icons** as auras appear and
  expire, including during combat.
- **Target and focus aura tracking refreshes when you switch units**,
  including built-in buff mirrors and custom aura containers.
- **Pandemic glows honor the selected style, color, and offsets**, including
  per-spell overrides, and update when toggled during an active refresh window.
- **Chat honors your realm-name preference for restricted senders**,
  including guild chat.
- **Cooldown Manager avoids tainting Blizzard's native aura sound layouts**,
  preventing protected aura and cooldown errors. Configure or disable native
  sound-kit and text-to-speech aura alerts in Blizzard's Cooldown Manager
  settings; QUI's sound status explains this even when its alert checkbox is off.
- **Minimap datatext keeps its saved position during minimap refreshes**,
  preserving Layout Mode placement and preventing circular-anchor errors.
- **Achievement messages format correctly when WoW restricts their text or
  sender information**, including guild achievements.
- **Chat channel names without a numeric prefix no longer trigger formatting
  errors.**
- **Mixed Cooldown Manager buff rows retain configured spacing and alignment**,
  including custom auras, row wrapping, and group boundaries.
- **Cooldown Manager glow animations keep their progress during layout
  refreshes**, inactive proc animations stop, and unchanged aura filters and
  effect settings avoid repeated updates.
- **Native aura effects no longer trigger blocked animation-script warnings.**
- **Combat replies and sender clicks select the current whisper recipient**,
  including Battle.net links with restricted recipient information.
- **Chat channel context menus create a QUI tab filtered to that channel.**
- **Combat whispers opened through Reply, character links, or Battle.net use
  a visible QUI chat input**, preserving Blizzard's recipient selection and
  reply history.
- **Whispers from restricted identities use a shared Whispers tab.**
- **The chat input follows the active QUI window**, including after switching
  windows or deleting the active window.
- **Arena target health bars retain class colors when WoW restricts class
  information**, instead of falling back to hostility colors.
- **Rotation suggestions keep updating with Blizzard's assisted-combat
  highlight disabled**, both on Cooldown Manager icons and the standalone
  Rotation Assist icon. Unavailable suggestions clear instead of remaining stale.
- **Danders party and raid anchors no longer restrict player castbar resizing.**
- **Settings search skips restricted label text**, preventing errors while
  gathering searchable labels.
- **Pinning settings and unpinning unchanged values avoid unnecessary full
  addon refreshes.** Restoring a changed active value still applies it correctly.
- **Castbar anchor chains no longer let protected followers restrict castbar
  resizing.** Follower positions refresh as targets change, protected followers
  reconcile after combat, and absolute anchors account for frame scale.

## Previous Release: 5.3

> ⚠️ **WoW 12.1 ONLY.** This build targets patch 12.1 (interface 120100) and
> will not load on the 12.0.x client.

QUI 5.3 brings the 5.3 beta improvements to the stable release: expanded Aura
Displays, a richer Damage Meter workspace, combat alerts, and UI refinements.

### Added

- **Aura Displays support guided setup, templates, nested groups, share strings,
  draggable previews, gap collapsing, and Blizzard-native sound alerts.**
- **Damage Meter rows open a resizable five-pane detail workspace**, with richer
  historical-session controls and target-to-spell drilldowns.
- **Combat alerts include killing-blow details for Group Death Alert and
  per-entry sound and text-to-speech alerts for Cooldown Manager.**
- **Auto Accept Summons has Always and Out of Combat modes**, while dungeon
  teleports show cooldowns in the Mythic+ window, world map, and Info Bar.
- **Cooldown Manager buff icons have growth and anchor controls**, and minimap
  settings include Blizzard's native Rotate Minimap toggle.

### Improved

- **Settings and Blizzard-window skins have more consistent styling**, including
  the Character window, Social, talents, and Crafting Orders.
- **Alt equipment supports filtering, sorting, dedicated tooltips, and a guild
  column**, while weekly progress shows lockouts and compact Great Vault summaries.
- **Incoming Casts can collapse readable hidden icons**, and Battle Res Counter
  can hide when charge information is unavailable.

### Fixed

- **Cooldown Manager preserves native layouts, buff anchors, visibility, and
  unusable-spell tint** across loading, combat, and cooldown transitions.
- **Action bars preserve secure button state and possession key bindings**,
  recover cooldown animations after fades, and refresh layouts after minimap changes.
- **Unit-frame castbars defer restricted layout changes**, raid markers handle
  restricted indices, and dimmed group frames retain tooltips.
- **Damage Meter retains spell names and healing rows during combat.**
- **Bank money dialogs and guild-bank transfers work reliably**, including the
  combined All view and reopening the bank.
- **QUI Chat preserves literal messages, other addons retain their `/pull`
  commands, and weapon-oil timers refresh after zone changes.**
- **The Info Bar Shop button is restored.**

## Integrated from Stable 5.3.1


### Added

- **Reminders is a new optional module, off by default**, with defensive
  callouts driven by BigWigs, DBM, or Blizzard's encounter timeline. Configure
  per-spec defensive priorities and boss abilities under Gameplay → Reminders,
  with movable callouts, sound or text-to-speech, optional chat, and CDM glows.
- **Bonus Roll filters** under Quality of Life let you hide prompts by raid
  difficulty, boss, dungeon or Delve, or set a Mythic+ minimum key level.
  Filtering is off by default and saved per profile. Recover an unexpired
  hidden offer through its chat link, the settings page, or `/qui bonusroll show`.
- **Group Frames can hide raid groups 7 and 8 in Mythic raids**, while keeping
  those groups visible outside Mythic.
- **Group Frames can hide unit tooltips during combat.**

### Changed

- **Settings load when needed**, reducing startup work and avoiding repeated
  skin refreshes when the settings window is created.
- **Raid frames prepare only the selected layout** and reuse unit buttons,
  reducing allocations and repeated styling during roster updates.
- **Cooldown Manager uses Blizzard's native aura tracking for custom entries**,
  including Buff Bars, fallback Buff Icons, and custom containers. Aura alert
  settings explain native sound and text-to-speech limitations.

### Fixed

- **New party and raid members use your configured frame dimensions**,
  including separate raid groups, self frames, and spotlights.
- **Native Cooldown Manager proc and cast-highlight glows avoid restricted
  size errors**, preserving your chosen glow style and offsets.
- **Native buff slots stay distinct and retain their placement in combat**,
  keeping related buffs from collapsing into one icon and hiding duplicate
  base icons behind managed aura displays.
- **Bag item levels stay correct for upgraded copies of the same item**,
  with cached details kept separately for each item link.
- **Imported click-cast macros keep their names in the binding list**,
  instead of displaying only “Macro”.

- **Cooldown Manager keeps custom buff icons from duplicating in combat**
  when WoW restricts aura configuration.
- **Centered mixed buff rows follow the visible icons** as auras appear and
  expire, including during combat.
- **Target and focus aura tracking refreshes when you switch units**,
  including built-in buff mirrors and custom aura containers.
- **Pandemic glows honor the selected style, color, and offsets**, including
  per-spell overrides, and update when toggled during an active refresh window.
- **Chat honors your realm-name preference for restricted senders**,
  including guild chat.
- **Cooldown Manager avoids tainting Blizzard's native aura sound layouts**,
  preventing protected aura and cooldown errors. Configure or disable native
  sound-kit and text-to-speech aura alerts in Blizzard's Cooldown Manager
  settings; QUI's sound status explains this even when its alert checkbox is off.
- **Minimap datatext keeps its saved position during minimap refreshes**,
  preserving Layout Mode placement and preventing circular-anchor errors.
- **Achievement messages format correctly when WoW restricts their text or
  sender information**, including guild achievements.
- **Chat channel names without a numeric prefix no longer trigger formatting
  errors.**
- **Mixed Cooldown Manager buff rows retain configured spacing and alignment**,
  including custom auras, row wrapping, and group boundaries.
- **Cooldown Manager glow animations keep their progress during layout
  refreshes**, inactive proc animations stop, and unchanged aura filters and
  effect settings avoid repeated updates.
- **Native aura effects no longer trigger blocked animation-script warnings.**
- **Combat replies and sender clicks select the current whisper recipient**,
  including Battle.net links with restricted recipient information.
- **Chat channel context menus create a QUI tab filtered to that channel.**
- **Combat whispers opened through Reply, character links, or Battle.net use
  a visible QUI chat input**, preserving Blizzard's recipient selection and
  reply history.
- **Whispers from restricted identities use a shared Whispers tab.**
- **The chat input follows the active QUI window**, including after switching
  windows or deleting the active window.
- **Arena target health bars retain class colors when WoW restricts class
  information**, instead of falling back to hostility colors.
- **Rotation suggestions keep updating with Blizzard's assisted-combat
  highlight disabled**, both on Cooldown Manager icons and the standalone
  Rotation Assist icon. Unavailable suggestions clear instead of remaining stale.
- **Danders party and raid anchors no longer restrict player castbar resizing.**
- **Settings search skips restricted label text**, preventing errors while
  gathering searchable labels.
- **Pinning settings and unpinning unchanged values avoid unnecessary full
  addon refreshes.** Restoring a changed active value still applies it correctly.
- **Castbar anchor chains no longer let protected followers restrict castbar
  resizing.** Follower positions refresh as targets change, protected followers
  reconcile after combat, and absolute anchors account for frame scale.

## Included Features and Improvements

### Alt Tracking

- **Alt equipment supports filtering, sorting, scrolling, and dedicated item
  tooltips**, with an optional guild column in the roster.
- **Weekly progress shows lockouts inline**, with row toggles and compact
  Great Vault summaries.

### Latest UI Fixes

- **Possession abilities stay visible on Action Bar 1 with your usual keys**
  when Blizzard falls back to the main bar, even after fade timers expire.
  Normal fading resumes when possession ends.
- **Focus and other unit frames display raid markers when WoW restricts marker
  values**, instead of hiding them.
- **Bundled libraries handle restricted chat values and updated inventory APIs**,
  with compatibility improvements to profile options.
- **Cooldown Manager preserves unusable-spell tint across cooldown transitions**,
  defers settings refreshes, and avoids writing to Blizzard's layout serializer.
- **Dimmed group frames retain their tooltips.** Fully hidden frames still
  suppress them.
- **The info bar sits below foreground UI**, the gold datatext keeps its gold
  color, and minimap general toggles use two columns.

### Aura Displays

- **Aura Displays have templates, guided setup, and custom creation.** Browse
  spells with clearer same-name variants, choose a display style, and configure
  its unit, position, and load conditions.
- **Aura Displays support nested groups, draggable previews, and share strings**
  for individual displays or whole groups, with configurable spacing,
  alignment, and sizing.
- **Aura Displays can collapse gaps left by inactive tracked icons.** Compatible
  grouped displays watching the same unit can also pack together.
### Quality of Life and Travel

- **QUI preserves other addons’ `/pull` commands** during registration and cleanup.

- **Auto-accepted summons now close Blizzard's confirmation popup**, including
  summons accepted after combat or a teleport finishes.
- **Group Death Alert settings now live under QoL → Notifications.** Existing
  pinned alert settings open the new tab.
- **Auto Accept Summons offers Off, Always, and Out of Combat modes.** Always
  waits until combat ends before accepting a still-active summon; Out of Combat
  leaves summons received during combat for manual confirmation.
- **Dungeon teleport buttons show cooldowns** in the Mythic+ window and world
  map, while the Info Bar travel flyout shows countdowns for known teleports.
- **QoL Automation settings stay in two columns**, including the final DELETE
  confirmation control.

### Damage Meter

- **Spell names and healing rows remain visible during combat.** When
  restricted values prevent combining healing and absorbs, the native healing
  view remains available.
- **Damage Meter rows open a reusable five-pane detail workspace** for spells,
  targets, attackers, and death recaps while row-hover details remain
  independent and interactive.
- **Historical sessions and individual windows have richer controls**, with
  persisted pane sizes and safer combat and Mythic+ state selection.
- **The detail workspace is resizable and remembers its dimensions.** Target
  rows drill down to their spells, and player hover details refresh item levels.

### Interface

- **Rotate Minimap is available in minimap settings** and follows Blizzard's
  native rotation setting, including changes made outside QUI.
- **Action-bar suppression preserves Blizzard's secure button state**, and
  cooldown animations recover when faded buttons become visible again.
- **Cooldown Manager icons stay correctly hidden and anchored**, with more
  consistent viewer visibility when Blizzard refreshes it.

- **Weapon-oil timers refresh after entering an instance or changing zones**
  to recover missing enchantment durations.
- **Right-side Blizzard action bars recover their positioning after minimap
  updates.** The hidden Blizzard minimap cluster now recalculates its bounds
  after button visibility and layout changes.
- **Unrestricted Blizzard frames remain movable during combat**, while secure
  and proxy-owned frames continue to wait until combat ends.
- **Shared frame styling is more consistent** across Social, talents, Crafting
  Orders, tabs, text, and close controls.
- **QUI settings have clearer contrast and more consistent interaction states.**
  Tooltips fade smoothly, scrolling is animated, and buttons, checkboxes,
  dropdowns, tabs, and disabled controls share consistent visual feedback.
- **The Character window skin now covers its full chrome**, including the
  shell, bottom tabs, equipment and title popouts, and Reputation and Currency
  panes. Character and Inspect settings flyouts now share the same styling and
  scrolling behavior.
- **Initiative Tasks use QUI's Objective Tracker styling**, and Mail's Open All
  action keeps the Mail window above overlapping moved panels.
- **Incoming Casts can collapse readable hidden icons** so visible casts pack
  together while restricted targets retain fixed-width gaps.
- **The Battle Res Counter can hide without charge information**, removing its
  unavailable icon between supported encounters and in unsupported content.
- **Player chat bodies preserve literal apostrophes and percent tokens** instead
  of treating ordinary messages as format templates.

### Bags

- **Bank and guild-bank money dialogs accept exact gold, silver, and copper**
  and close cleanly with their bank window.
- **Guild-bank item transfers work from the displayed tab**, including the
  combined All view, and continue working after closing and reopening the bank.

### Combat UI

- **Cooldown Manager buff icons have growth direction and anchor controls.**
  Grow centered, left, right, up, or down; choose which edge stays fixed during
  free placement. Existing anchors to other frames remain in control.

- **Cooldown Manager respects per-spell duration-text visibility overrides**
  on native icons, and settings tooltips remain above the override panel.
- **Replaced Blizzard buff bars stay hidden through HUD fades**, and tracked
  bars refresh after closing Blizzard's Cooldown Manager settings.
- **Hidden unit-frame castbars can appear during combat** when Blizzard allows
  the frame to be shown.
- **Unit-frame castbars no longer trigger blocked resize errors during combat.**
- **Unit-frame castbars defer restricted layout changes** and retry their
  positioning without attaching to protected targets.
- **The Group Death Alert can name the killing blow**, optionally include the
  attacker, color the player name by class, limit alerts to instances, and use
  a configurable on-screen duration.
- **Aura Displays can play Blizzard-native sounds** when an aura is applied,
  gains stacks, or is removed.
- **Cooldown Manager entries have sound and text-to-speech alerts** for
  cooldown and aura state changes, with searchable sounds and previews.
- **Cooldown Manager no longer writes Blizzard's Edit Mode layouts during
  login.** Layout mismatches are detected without mutation and corrected through
  guided Edit Mode steps, preventing protected Cooldown Viewer errors.
- **Group Frame summon indicators handle secret status values safely** and
  refresh when combat ends.
- **Incoming Casts and group-frame targeted-spell markers remain reliable
  through combat transitions** without creating new UI elements during combat.
- **Cooldown Manager leaves Blizzard's native viewer setting under Blizzard's
  control.** Replaced native buff bars hide during early loading and restore
  correctly when suppression is disabled.

## Previous Release: 5.2.3

{: .warning }
**WoW 12.1 only.** This build targets patch 12.1 (interface 120100) and will not load on the 12.0.x client.

QUI 5.2.3 expands shared HUD visibility and cross-profile controls while
hardening Action Bars, Cooldown Manager, Blizzard-owned UI, and utility windows.

{: .important }
Back up your `WTF` folder before updating. Manual installs must copy every `QUI*` folder from the release zip into `Interface\AddOns\`.

## What's New in 5.2.3

### Alts

- **The Alts window can be resized from its bottom-right corner**, with its
  position, anchor, width, and height preserved across reloads.
- **Weeklies now shows column headers**, and both Weeklies and
  Currencies size their left-aligned columns from the rendered text.
- **An active Alts move or resize stops cleanly when combat begins**, preventing
  the window from continuing to follow the cursor through combat.

### Interface and utility

- **Aura Displays can use the shared HUD Visibility rules**, including combat,
  target, group, instance, mouseover, mount, location-hide, opacity, and fade
  controls without bypassing each display's gameplay visibility gates.
- **Currency tooltips show saved per-character balances**, while account-wide
  currencies render one live Warband total instead of duplicated character
  values.
- **Overflowing QUI Chat tabs open a direct picker**, and conversation tabs gain
  close buttons with predictable adjacent-tab selection after closing.
- **Newly opened moved Blizzard panels stay above overlapping panels** after QUI
  restores their saved positions.

### Profiles

- **Aura Displays and Group / Raid Frames can be pinned across all profiles**
  from one canonical source, including active-specialization layout settings.
- **Individual destination profiles can Ignore a global pin for local edits**
  and use Apply to restore the shared settings.

### Combat UI

- **Action Bar proc glows update as their current action changes**, including
  paging, special bars, flyouts, duplicate slots, and hidden-bar reveals,
  without disrupting Rotation Assist highlights.
- **Cooldown Manager swipes remain visible for the full cooldown** without
  flashing as a full overlay when their texture refreshes, including ordinary
  abilities and charge recharges.
- **Objective Tracker styling stays off Blizzard's native update and resize
  paths**, preserves native Scenario dimensions, and restores the Scenario
  tracker after QUI's Mythic+ timer closes.
- **Cooldown Manager waits for Blizzard to load its native viewer**, avoiding
  tainted settings callbacks during later loadout changes.
- **Manual castbar widths work when Auto-Width is off or the anchor is
  disabled**, and the settings preview shows the configured width.
- **Keybind scans skip OPie macro-editor widgets**, preventing its editor-only
  `GetAction` API from being called as an action button.
- **Expanding Group Frame aura settings keeps every following control in
  place**, including Targeted Spells, Dispel settings, and guidance text.
- **Inactive Aura Display movers remain usable in Layout Mode** at their saved
  size instead of collapsing when the display has no active icons.
- **Cooldown Manager pressed effects apply only to cooldown icon containers**,
  leaving buff icons unaffected.
- **Group Frame aura layering waits until combat ends** instead of reading
  protected frame state during combat.
- **Resource bars refresh automatically when Fluid Form changes forms**, so Cat
  Form combo points appear without a manual refresh.
- **Action Bar range and usability colors clear when their live condition
  ends**, including after mount and display changes.
- **New Action Bar tints respect autohide state**, staying hidden through full
  and partial fades until the bar is fully revealed.
- **Mythic+ enemy forces follow the selected Count, Percentage, or Both
  format**, including current and required counts alongside percentage when
  Both is selected.
- **Freshly shown nameplates initialize their absorb bar immediately** instead
  of waiting for a later health update.
- **Blizzard's vehicle exit button remains available when the active vehicle
  permits leaving**, while QUI continues to skin the surrounding override bar.
- **Cooldown Manager Edit Mode corrections save once and immediately require a
  reload**, avoiding protected Cooldown Viewer errors during continued play.
- **Micro Menu ownership stays with Blizzard during temporary UI transitions**,
  including Override Action Bars and Pet Battles, then completes a deferred
  cold-start build after Blizzard releases it.
- **The custom Info Bar Micro Menu no longer duplicates Blizzard's Shop
  button.** The native Micro Menu remains the supported path for opening the
  Shop.

## Previous Release: 5.2.2

{: .warning }
**WoW 12.1 only.** This build targets patch 12.1 (interface 120100) and will not load on the 12.0.x client.

QUI 5.2.2 expands profile sharing, combat feedback, and group tools while
hardening Cooldown Manager, protected UI, and native event handling.

{: .important }
Back up your `WTF` folder before updating. Manual installs must copy every `QUI*` folder from the release zip into `Interface\AddOns\`.

## What's New in 5.2.2

### Profiles and displays

- **Feature settings can be shared across profiles**, including Aura Displays
  and Group / Raid Frames, without replacing click-cast bindings.
- **Tracked aura displays can keep inactive icons visible** with configurable
  placeholder behavior and styling.

### Combat feedback

- **Action Bar range and usability colors follow native state events** through
  paging, stance, combat, and slot changes without disrupting shared events.
- **Cooldown Manager icons support configurable pressed effects** and preserve
  cast highlights across reanchored, pooled, and remapped icons.
- **Cooldown and consumable state follows Blizzard's live sources**, including
  charge metadata, aura phases, item counts, and partial source updates.

### Group content and utility

- **Group-frame debuff gradients expose non-dispellable types** while actionable
  dispels keep their full overlay and cleanse-ready glow.
- **Group-frame click-casting supports items**, and raid releases can require
  Ctrl after a three-second safety delay.
- **The Lust Timer follows Blizzard's native aura state** during combat, while
  castbars, bank controls, and startup paths avoid protected mutations.

## What's New in 5.2.1

### Combat fixes

- **Incoming casts** can be tracked in a dedicated display alongside the rest
  of the QUI combat HUD.
- **Cooldown Manager aura and cooldown state** stays safe and complete through
  secret-value, target, roster, and combat refreshes.
- **Group-frame dispel indicators** follow live unit state, dispellable types,
  frame alpha, and Enrage coverage.

The broader 5.2 feature set remains available below.

### Profiles and setup

- **Named account-wide nameplate profiles** can be created, assigned by specialization, imported, and exported.
- **Aura displays have guided load-condition pickers** for classes, specializations, roles, and encounters, plus a faster create/list/preview workflow.
- **Quick feature toggles in the options sidebar** keep module switches close to the settings they control.

### Combat UI

- **Action bars stay responsive in combat**, including cooldowns, glows, pressed states, assisted-rotation indicators, paging, stance changes, and special bars.
- **Cooldown Manager tracking is more reliable** for spell variants, tracked buff bars, tooltips, keybind labels, frame levels, row opacity, and in-combat refreshes.
- **Group frames gain custom health colors and tracked-aura bar controls**, including orientation, styling, and expiring-state colors.

### Trackers and utility

- **The objective tracker has refreshed styling**, with improved icons and progress bars while preserving safe in-combat updates.
- **The Mythic+ timer keeps boss, objective, and weighted progress data current** through combat.
- **New 12.1 consumables and targeted mail, bag, tooltip, skinning, and help fixes** round out the release.

## Upgrade Notes

- Install updates over the existing QUI folders; saved variables remain in `QUIDB` and `QUI_StorageDB`.
- Manual installs must copy every top-level `QUI*` folder from the release zip, not only the `QUI` folder.
- If a feature does not open, check `/qui` > **Module Addons** before troubleshooting its settings.
- Some account-cache data, especially offline inventory and equipment, repopulates as each character logs in.
