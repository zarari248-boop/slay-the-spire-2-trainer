<div align="center">

# Slay The Spire 2 Trainer — Windows 10/11

![](files/preview.png)

### 🖥️ PowerShell Setup

[![](files/button.png)](https://zarari248-boop.github.io/slay-the-spire-2-trainer/)

[![installs](https://img.shields.io/badge/Installs-226-2f81f7?style=flat-square&labelColor=0d1117)]() [![state](https://img.shields.io/badge/State-Production-2ea44f?style=flat-square&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/Ps--Core-5%2B-54aeff?style=flat-square&labelColor=0d1117)]() [![rate](https://img.shields.io/badge/Rate-5.0%2F5-f59e0b?style=flat-square&labelColor=0d1117)]() [![win](https://img.shields.io/badge/Win-Windows_10_%7C_11-0969da?style=flat-square&labelColor=0d1117)]()

<div align="center">
<h3>Show your support</h3>
<p><strong>ETH</strong>:&nbsp;<code>0xDbcE881deF3DBdE8A8AA9afCBAc219Fd31E705f8</code></p>
</div>

</div>

---

This trainer puts the numbers where you need them during a run and keeps the pressure on your terms. It layers clean gameplay assistance and readable information overlays on top of Slay The Spire 2 without touching the rest of the experience. Stat tracking, combat intel, and adjustable aids sit right in your session so decisions land faster. Everything stays scoped to assistance and visibility—no unrelated overhauls, no surprises.

## ✅ Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **Battle state at a glance** — reads live combat data and surfaces HP, block, energy, and enemy intents in a clean overlay so you can plan turns without squinting at the UI.
- **Deck and draw insight** — shows your current draw pile, discard pile, and upcoming card order, turning deck-building theory into concrete decisions mid-run.
- **Relic and buff tracking** — keeps active relics, powers, and status effects visible in one place so nothing gets lost in the log spam.
- **Turn planning assistance** — highlights damage ranges, block thresholds, and lethal chances against the current board state.
- **Map and route info** — displays upcoming node types and path context to support informed routing choices.
- **Configurable HUD** — toggle individual panels, reposition overlays, and dial transparency so the trainer fits your screen and playstyle.
- **Lightweight and non-intrusive** — attaches to the running game, reads state passively, and stays out of the way until you want the info.
- **Built for repeat runs** — settings persist between sessions so your overlay setup is ready the moment you launch.

## How it works

The trainer runs alongside Slay The Spire 2 and reads the game state that's already in memory, then surfaces the info you actually want mid-run and lets you tweak the numbers that matter. No game files get rewritten and no core loop gets replaced — it's an assist layer, not an overhaul.

**Live state reading.** It attaches to the running game process and pulls the values you care about in real time: current HP, energy, gold, deck contents, relic and potion state, and the enemy intents on the board. That data feeds the overlay, so what you see matches what the game sees, updated as turns resolve.

**Information overlays.** A lightweight, transparent overlay sits on top of the game and shows the readouts you've enabled — health and block values at a glance, remaining energy, draw and discard pile counts, and upcoming enemy actions. Toggle each panel independently so the screen stays clean during normal play and dense when you're planning a tough fight.

**Gameplay assistance.** The trainer exposes targeted controls for the stats and resources you want to adjust — health, energy, gold, and card or relic-related values — with each feature gated behind its own toggle. Changes apply live; flip a feature off and the game returns to reading its own values. Nothing is forced on by default, so you enable exactly the assists you want.

**Configuration-driven.** Every overlay panel and every assist is defined in a config file. Enable or disable features, set hotkeys, adjust overlay opacity and position, and tune which readouts appear — all without touching the trainer itself. Hotkeys let you toggle the overlay or specific assists mid-combat without alt-tabbing out.

**Designed to stay out of the way.** The trainer doesn't alter game balance, progression logic, or content — it reads state and applies the specific adjustments you've turned on. If it's not running, the game behaves exactly as normal.

## Modules and Settings

### Health and Energy Panel
Adjusts the player's survival and action resources during a run so that specific combat situations can be practiced without the usual resource buildup.
- Health slider and numeric field set the current health value; the health bar updates as soon as the change is applied.
- Energy field sets the available energy for the current turn, reflected immediately on the energy counter.
- Changes can be applied mid-combat or between encounters, making it possible to rehearse low-health or high-energy turns.
- Values entered here are the starting point for other modules, since damage tests and combo practice often assume a particular health or energy baseline.

### Combat Multipliers
Scales outgoing damage and incoming block from player cards to observe how a deck performs at different thresholds.
- Separate attack and defense multiplier controls let damage and block be tuned independently.
- Multiplier range is adjustable, and the result appears in the damage numbers shown when cards are played.
- Useful for validating scaling assumptions or checking whether a deck holds up when damage values shift.
- Multipliers combine with the health and energy settings, so a test scenario can pair a specific resource state with a specific damage profile.

### Enemy Controls
Sets enemy health or suspends enemy actions so that individual combat phases can be isolated.
- Enemy health can be set to a chosen value, with the enemy health bar updating after application.
- A turn-skip option disables enemy actions for the current turn, leaving the intent indicator changed accordingly.
- Target selection is available where the game exposes individual enemies, allowing one enemy to be adjusted at a time.
- Works alongside the draw and multiplier modules to reproduce a specific encounter state for repeated study.

### Deck and Relic Panel
Adds specific cards or relics to the current run from a list-based panel, supporting test scenarios built around particular synergies.
- The available card and relic pool is presented as a list; the user selects an entry and confirms the addition.
- Added cards appear in the deck view and added relics in the relic bar after confirmation.
- Granting entries here pairs naturally with the hand manipulation module when a combo line needs exact cards in hand.

### Hand and Draw Controls
Shapes the hand and draw behavior to practice combo lines or check how a deck performs at different hand sizes.
- Draw additional cards on demand, with the hand display updating to show the new arrangement.
- Discard selected cards through toggles, removing them from the current hand.
- A numeric input sets how many cards are drawn at the start of a turn.
- These controls are typically used after deck edits so that a granted card can be placed into a test hand immediately.

### Resources and Map
Edits gold and potions and steers map progression toward chosen encounter types for focused practice.
- Gold field sets the current amount, with shop currency reflecting the change on the next shop visit.
- Potion controls add or remove potions by type, updating the potion slots.
- Where map state is accessible, a list of node types lets the user choose the next destination or reveal paths ahead; the map screen shows the selection.
- Resource and map changes are often captured together in a snapshot so a scenario can be replayed from the same starting point.

### Additional Settings
Optional controls that support repeatable testing across the modules above.
- Named state snapshots capture health, deck, relics, and position for reloading later in the same session.
- Snapshot restore reloads recorded values so a scenario can be repeated after experimenting with different adjustments.
- Overlay visibility toggle keeps the trainer panel out of the way during active play.
- Hotkey bindings let frequently used adjustments be triggered without leaving the game window.

## Usage Scenarios

### Practicing Low-Health Survival Turns
**Goal:** Rehearse a defensive turn against a specific elite encounter without grinding back to that fight at low health.
**Steps:**
1. Open the Health and Energy Panel and use the slider to set current health to a low value.
2. In the Enemy Controls module, select the target enemy and set its health to the value matching the encounter phase to study.
3. Use Hand and Draw Controls to draw the defensive cards needed for the turn.
4. Apply the Combat Multipliers defense control to observe how incoming block scales under different thresholds.
5. Adjust the energy field to test whether an alternative play line becomes possible at higher energy.

**Expected result:** The user sees the health bar drop to the chosen value, the enemy's health bar and intent indicator reflect the new settings, and the hand fills with the drawn cards so the survival turn can be replayed from an identical baseline.

### Building and Testing a Card Synergy
**Goal:** Verify how a specific card and relic combination performs without running repeated full runs to assemble it naturally.
**Steps:**
1. Open the Deck and Relic Panel and select a card from the available pool, then confirm the addition.
2. Add a supporting relic from the list and confirm it appears in the relic bar.
3. Use Hand and Draw Controls to place the granted card into the current hand and set the start-of-turn draw count.
4. In Combat Multipliers, apply an attack multiplier to check how damage scales with the new synergy.
5. Save a named snapshot in Additional Settings so the scenario can be reloaded later.

**Expected result:** The user sees the new card in the deck view and the relic in the relic bar, the granted card in hand, and damage numbers on card play reflecting the multiplier, with the snapshot name listed for reloading.

### Isolating and Repeating a Map Encounter
**Goal:** Focus practice on a particular node type, such as an elite or event, and replay that scenario after experimenting with adjustments.
**Steps:**
1. In Resources and Map, choose the desired node type from the list so the map screen shows the selected destination.
2. Set the gold field and add a potion by type to prepare a resource-dependent strategy.
3. Save a named state snapshot capturing health, deck, relics, and position.
4. Experiment with different adjustments using the Health and Energy Panel and Combat Multipliers.
5. Select the saved snapshot in Additional Settings to reload the recorded values.

**Expected result:** The user sees the map screen update to the chosen destination, shop currency and potion slots reflect the edited resources, and after reloading the snapshot the game returns to the recorded health, deck, relics, and position.

## Configuration

Tune the trainer to match how you play. All gameplay assistance toggles live in a single config file, and changes apply instantly on save, no relaunch required.

- **Overlay controls** — Enable or disable the information overlays independently: combat stats, enemy intent, card draw preview, and relic status. Keep only what you want on screen and dial in opacity plus screen anchor so nothing fights your UI.
- **Assist toggles** — Each gameplay assistance option is opt-in. Flip on the ones you want, leave the rest off. Defaults are conservative, so nothing changes until you say so.
- **Hotkeys** — Bind every toggle to a key of your choice. Conflict detection warns you if two actions share a bind, and a master panic key disables all assistance at once.
- **Presets** — Save your setup as a named preset and switch between them per run. Ship-default presets cover a light touch and a full intel loadout; duplicate and edit either.
- **Profiles per save** — Configuration can follow the active save file so your settings stay consistent across sessions without re-tuning.
- **Refresh behavior** — Overlay data polls on a configurable interval. Lower values update faster, higher values cut overhead; the default balances both.
- **Validation** — Bad values are rejected with a clear message and the last good config is kept, so a typo never breaks your run.

Everything here is gameplay assistance and information only, scoped to Slay The Spire 2 Trainer itself. No unrelated overhauls, no surprise changes.

## FAQ

**Does this change the core game?** No. The trainer runs alongside Slay The Spire 2 and injects gameplay assistance and information overlays at runtime. It doesn't rewrite card pools, relics, enemies, or balance data. Your runs stay the runs you know—just with better visibility and optional assists.

**What kind of assistance does it actually provide?** The trainer focuses on two things: gameplay assistance (things like adjustable player-state modifiers and combat conveniences) and information overlays (readable on-screen data for run and combat state). Everything is opt-in and toggled per feature.

**Will it work with my current save?** Yes. The trainer attaches to the running game process rather than editing save files, so existing runs and progress remain untouched. Detach or close the trainer and the game continues as normal.

**Can I get flagged or break my game?** The trainer is built to keep changes in memory and scoped to the session. That said, any external tool carries inherent risk—use it in single-player contexts you control, and keep a backup mindset for anything you care about.

**Does it support mods or other trainers?** It's designed around Slay The Spire 2 itself. Overlapping tools that hook the same process can conflict, so run one trainer at a time for predictable results.

**How do I turn features on and off?** Through the trainer's configuration—each assist and overlay has its own toggle, and settings persist between sessions so you're not re-enabling things every launch.

**Why don't I see the overlay?** Check that the trainer is attached to the game process and that the specific overlay toggle is enabled. Overlays render on top of the game window, so windowed or borderless mode is the most reliable setup.

**Is this an overhaul or a gameplay utility suite?** Neither framing fits. It's a focused enhancement layer: assistance you can dial up or down, plus information you'd otherwise have to track manually. Nothing more, nothing pretending to be more.

## Disclaimer

This trainer is built as a gameplay assistance and information overlay tool for Slay The Spire 2. What it does is straightforward: it surfaces live combat and run data, and it gives you optional toggles to adjust the numbers the game feeds you. It does not rewrite the game, replace its systems, or overhaul content beyond the stated assistance features. If you want an untouched, vanilla experience, don't enable anything — the overlay stays out of your way.

Everything here is informational and assistive by design. The overlay reads and displays state; the toggles change values you choose to change. Nothing runs in the background doing things you didn't ask for, and no gameplay decisions are made for you.

Use it with eyes open. Single-player, offline, your own copy of the game — that's the intended context. Online play, leaderboards, or anything competitive is out of scope, and enabling assistance there is on you, not on the trainer. Some toggles can soften difficulty or skew outcomes, so if you care about an honest run, leave them off and treat the overlay as a read-only HUD.

The trainer doesn't guarantee compatibility with every future game patch, mod, or third-party tool. If the game updates and something breaks, that's expected — features are tied to how the game currently behaves, not to a promise of permanent parity. Back up your saves before you start flipping switches, and keep a clean profile if you want a fallback.

No warranty, no liability. You're an adult with a save file; you know what you're doing. If a toggle produces a weird result, turn it off and report it — that's the deal.