# D&D Party Display — MVP Specification

## 1. Goal

Build a small, local-first app for a Dungeon Master (DM) to manage party information on a laptop while showing a clean, read-only view on a separate monitor for the players.

The app has two separate windows:

- **Control window:** private DM workspace, kept on the laptop.
- **Player display window:** read-only view, moved to an external monitor and optionally put into fullscreen.

Changes in the control window should appear on the player display automatically and with minimal delay.

## 2. MVP principles

- Keep the first version simple, reliable, and easy to extend.
- Prototype as a local web app that works on Windows, macOS, and Linux in a modern browser.
- Keep the code and data-storage layers portable so the app can later be packaged as an installable desktop app (for example, with Tauri) without rewriting its core features.
- No account, cloud service, or internet connection is required for normal use.
- Save changes automatically on the laptop.
- Never show DM-only controls, staged encounters, monster HP values, or private player attributes on the player display.
- Do not implement broad D&D rules automation. This is a table display and lightweight tracker, not a character builder or virtual tabletop.

## 3. Main screens

### 3.1 Control window

The control window is the DM workspace. It should provide the following sections.

#### Party

- Add, edit, and remove player characters.
- Treat each character as a persistent profile, not as a temporary encounter entry. Character profiles, portraits, attributes, current HP, and statuses must survive app restarts and remain available between game sessions.
- Separate relatively stable character reference information from changing campaign state in the code/data model, even if both are edited on the same character card.
- Each character has:
  - Name
  - Portrait image uploaded by the DM
  - Current HP
  - Maximum HP
  - Initiative modifier
  - Armor Class (AC)
  - Passive Perception score
  - Optional Perception modifier, for active Perception rolls if supported
  - Zero or more free-text status labels (for example: Poisoned, Blessed, Unconscious)
  - Optional private notes
- Provide quick damage/healing controls and a direct current-HP field.
- Provide controls to add and remove status labels.
- HP must stay between 0 and maximum HP. Changing maximum HP must not leave current HP above the new maximum.
- AC, initiative modifier, passive Perception, and other character attributes are private DM reference information; do not show them on the player display unless a future setting explicitly enables that.

#### Monster library

- Provide a persistent, DM-only library of reusable monster templates. The DM can create, view, edit, and delete templates before or between sessions.
- A monster template has these fields:
  - Name (required)
  - Optional portrait uploaded by the DM
  - Initiative modifier
  - Armor Class (optional)
  - Default maximum HP (optional)
  - Optional speed (free-text value, such as `30 ft.`)
  - Zero or more attacks, each with a name and a free-text description of its attack bonus, range, damage, and effect (for example: `Longsword — +4 to hit, 5 ft., 1d8+2 slashing damage`)
  - Zero or more abilities/traits, each with a name and a free-text description
  - Optional private notes
- Keep attacks and abilities as DM reference text. Do not parse them, calculate damage, enforce rules, or attempt to resolve actions automatically.
- The library is populated manually by the DM. Do not include a preloaded Monster Manual database or implement importing copyrighted stat blocks.

#### Combat setup and initiative

- Provide a **Prepare New Encounter** action. It creates a private initiative queue and adds every current party character.
- The DM can add monsters/NPCs either by selecting a saved monster template or by creating a one-off custom combatant.
- When selecting a template, allow the DM to add multiple instances at once (for example, add three Goblins). Each instance is a separate combatant with its own initiative roll and HP. Give instances distinguishable default labels (for example, `Goblin 1`, `Goblin 2`, `Goblin 3`), which the DM can rename.
- When a template is added to an encounter, copy its current values into that combatant as an encounter snapshot. Later edits to the library template must not unexpectedly change an already-prepared or active encounter.
- The DM can override the copied name, portrait, initiative modifier, AC, maximum HP, attacks, abilities, and notes for an individual encounter instance without changing the saved template.
- One-off custom combatants should support the same fields, without requiring the DM to save them to the library.
- Current HP and maximum HP are tracked separately for each monster instance. Current HP defaults to the template's maximum HP when available; otherwise the DM can enter it manually.
- Provide a **Roll Initiative** action. For each combatant, roll `1d20 + initiative modifier` and record the total.
- The DM can reroll all initiative, reroll an individual combatant, or manually edit an initiative total. Manual edits must not be overwritten unless the DM explicitly rerolls that combatant or the whole queue.
- Sort the queue from highest initiative to lowest after an initial roll or reroll. For tied totals, keep the existing order until the DM changes it.
- Provide Up/Down arrow controls to manually reorder combatants. Manual ordering should be preserved until another explicit roll/re-sort action.
- Provide a **Delay** action that moves a combatant one position later in the current queue without changing their initiative total. The DM can use the arrows for further adjustment.
- The prepared queue is visible in the control window but hidden from the player display until the DM presses **Start Combat**.
- While combat is active, the DM can add combatants, reroll or edit initiative, reorder the queue, and update player or monster HP.
- Monster HP values and HP bars are visible in the control window only.
- Selecting a monster in the queue should show its DM-only reference panel, including AC, speed, attacks, abilities/traits, and private notes when those values are available. This is a quick reference; it does not need to be a full stat-block layout.
- Provide an **End Combat** action.

#### Passive Perception helper

- Show each character's saved Passive Perception score in the control window for quick reference.
- Provide a simple way to compare the party's scores against a DC entered by the DM, highlighting which characters meet or exceed it. The DC and results are DM-only.
- Do not roll dice for a passive check by default; passive Perception is treated as a saved score. See the open question in Section 12 about whether an active Perception dice roller is also wanted.

#### Quests

- Add, edit, and remove objectives/quests.
- Each item has a title and an optional short description.
- For the MVP, show the list as entered. Do not add completion states, categories, or quest automation.

#### Player display controls

- Provide an **Open Player Display** button that opens a separate display-only window.
- The DM can continue using the control window while the display window is on the external monitor.
- Provide a setting to enable or disable the optional monster HP color indicator described below.

### 3.2 Player display window

This screen is designed for a TV or monitor viewed across a table. It must be read-only and must not show DM controls or private information.

#### Outside combat

- Show each player character's portrait, name, HP bar, numeric current/max HP, and status labels.
- Show the current objective/quest list, including each title and description when present.
- Do not show the prepared initiative queue or monsters staged for a future encounter.

#### During combat

- Continue showing the party's portraits, names, HP bars, numeric HP, and status labels.
- Show the initiative order, including player characters and monsters/NPCs, with name and initiative total. Show a portrait when one has been supplied.
- Never show monster numeric HP, monster HP bars, or monster max HP on the player display.
- Optional stretch feature: when enabled by the DM, show a small colored indicator beside each monster's name to give players a coarse sense of its remaining health, without showing a bar or number:
  - Green: more than 50% HP remaining
  - Yellow: 20% through 50% HP remaining
  - Red: less than 20% HP remaining
  - If monster HP is not being tracked, show no indicator.
- Hide the quest list while combat is active.

#### Display behavior

- Use a landscape layout suitable for a typical 16:9 monitor.
- Use large, readable text and clear contrast at a distance.
- Include a fullscreen button on the player display. Fullscreen should be initiated by a user click in that window.
- Update automatically when the DM changes data in the control window.
- If there are no characters or quests yet, show a simple empty state rather than a broken or blank layout.

## 4. Suggested interaction flow

1. The DM launches the app and opens the control window.
2. The DM creates the party profiles, uploads character portraits, and enters each character's current/max HP, initiative modifier, AC, and Passive Perception. These profiles are saved and reused in later sessions.
3. The DM creates reusable monster templates in the monster library, including their basic statistics and any attacks or abilities the DM wants to reference.
4. The DM opens the player display, moves it to the external monitor, and enters fullscreen.
5. Outside combat, players see the party and current quest/objective list.
6. The DM presses **Prepare New Encounter**. The app creates a private queue containing all current party characters.
7. The DM adds monsters/NPCs from the library (including multiple copies of a template) or creates one-off combatants. The DM can inspect each monster's reference details in the control window.
8. The DM presses **Roll Initiative**. The app rolls for all combatants and sorts the queue. The DM can reroll or manually edit individual totals and can adjust order with arrows or Delay.
9. The queue remains private until the DM presses **Start Combat**.
10. During combat, the player display shows the initiative order. The DM can update HP/statuses and adjust the queue from the control window.
11. When combat ends, the DM presses **End Combat**. The player display returns to the out-of-combat view. Party HP and statuses remain as they were; the temporary initiative queue is cleared.

## 5. Data model

Use simple local data structures with stable, unique IDs. A suggested starting point:

```ts
type CharacterProfile = {
  name: string;
  portrait?: Blob | string;
  initiativeModifier: number;
  armorClass: number;
  passivePerception: number;
  perceptionModifier?: number;
  privateNotes?: string;
};

type CharacterCampaignState = {
  currentHp: number;
  maxHp: number;
  statuses: string[];
};

type Character = {
  id: string;
  profile: CharacterProfile;
  campaignState: CharacterCampaignState;
};

type Quest = {
  id: string;
  title: string;
  description?: string;
};

type MonsterAttack = {
  id: string;
  name: string;
  description: string; // Free text for bonus, range, damage, and effects.
};

type MonsterAbility = {
  id: string;
  name: string;
  description: string;
};

type MonsterTemplate = {
  id: string;
  name: string;
  portrait?: Blob | string;
  initiativeModifier: number;
  armorClass?: number;
  defaultMaxHp?: number;
  speed?: string;
  attacks: MonsterAttack[];
  abilities: MonsterAbility[];
  privateNotes?: string;
};

type Combatant = {
  id: string;
  name: string;
  kind: "character" | "monster" | "npc";
  characterId?: string; // Set when this entry represents a party character.
  monsterTemplateId?: string; // Original template, if added from the monster library.
  portrait?: Blob | string;
  initiativeModifier: number;
  initiativeTotal?: number;
  armorClass?: number;
  currentHp?: number; // Used for monsters/NPCs; character HP stays on Character.
  maxHp?: number;
  speed?: string;
  attacks?: MonsterAttack[]; // Copied from the template; editable per encounter.
  abilities?: MonsterAbility[]; // Copied from the template; editable per encounter.
  privateNotes?: string;
};

type AppState = {
  characters: Character[];
  monsterTemplates: MonsterTemplate[];
  quests: Quest[];
  combatActive: boolean;
  combatants: Combatant[];
  showMonsterHpColorIndicator: boolean;
};
```

Notes:
- Character profiles are long-lived records. Store relatively stable reference attributes (such as AC and initiative modifier) separately from changing campaign state (such as current HP and statuses), but persist both locally between sessions.
- A character's HP, attributes, and statuses live on the `Character` record; combat entries link to that record rather than duplicating it.
- `MonsterTemplate` records are reusable library entries. A monster combatant added from a template receives a snapshot of the template fields, plus its own current HP and initiative. Editing the template later must not alter existing encounter snapshots.
- Monster/NPC HP is tracked in the DM workspace only. It must not leak into the player-display data or UI except for the optional coarse color indicator.
- Multiple copies of the same monster are separate combatant records with separate IDs and HP.
- Keep manual queue ordering as explicit state (for example, an order index) so it is not lost when the UI rerenders.
- Store portrait images in a format suitable for local persistence; resize/compress uploaded images before saving.
- Persist the monster library alongside character profiles and quests so templates are available after app restarts and between sessions.

## 6. Persistence and window synchronization

- Persist app data automatically on the laptop using IndexedDB (or another suitable local database) rather than relying on local storage for image-heavy data.
- Store portrait images locally. Resize/compress them on upload; a reasonable starting limit is a 400–512 px maximum dimension.
- The control and player display windows must use the same local app origin and browser profile during the web prototype.
- Synchronize changes between windows using `BroadcastChannel`, with a storage-event or periodic reload fallback only if needed.
- On opening or refreshing either window, load the latest saved state.
- Keep persistence and app logic behind small interfaces/adapters so the browser prototype can later be packaged as an installable desktop application without rewriting party, combat, and display logic.
- Do not add a backend, user accounts, remote access, or cloud sync in the MVP.

## 7. Suggested implementation approach

Use a small, maintainable, cross-platform stack:

- Vite + React + TypeScript
- Two routes: `/control` and `/display`
- A small shared state layer for persistence and cross-window updates
- IndexedDB for local data and portrait storage
- Plain CSS or a lightweight component library; avoid introducing a large framework solely for styling
- Keep operating-system-specific code out of the core app. The first version should run in a browser on Windows, macOS, and Linux.
- Structure the project so a later Tauri (or comparable) desktop wrapper can provide an installable app for Windows, macOS, and Linux.

The **Open Player Display** control should open `/display` in a new browser window. If the browser blocks the popup, show a short instruction explaining how to open the display manually.

## 8. Visual direction

Use a clean, dark, legible tabletop dashboard rather than a complex fantasy-themed interface. Readability takes priority.

- Control window: compact forms, clear action buttons, visible monster HP tracking, and fast damage/healing/status controls.
- Player display: spacious character cards, obvious player HP bars, readable status chips, and a clear initiative list during combat.
- Use a restrained accent color and consistent visual hierarchy.
- Avoid small text, dense tables, unnecessary animation, and decorative effects that reduce readability.

## 9. Out of scope for the MVP

- Player logins or player-operated controls
- Remote access from phones/tablets or network multiplayer
- Cloud synchronization or multiple campaign management
- Full character sheets, spell tracking, inventory management, automated stat-block parsing, monster rules automation, or D&D rules enforcement
- Preloaded Monster Manual content, third-party stat-block databases, or bulk import of monster data
- Automated turn/round advancement, legendary actions, or lair actions
- Audio, maps, tokens, virtual tabletop features, and elaborate combat automation
- Quest completion states or quest categories

## 10. Future enhancements (not part of the MVP)

Keep the architecture open to these possibilities, but do not implement them in the first version unless the core MVP is already complete:

- Search, filter, tag, and organize a larger monster library.
- Backup/restore or export/import of the local campaign data.
- Multiple campaigns or separate party rosters.
- More complete, structured monster stat blocks and automated calculations.
- Turn/round tracking, condition durations, and automated turn advancement.
- An active Perception check roller, if desired in addition to the passive score helper.

## 11. Acceptance criteria

The MVP is complete when all of the following work:

1. The DM can create, edit, and delete party characters, and saved character profiles remain available between sessions.
2. The DM can upload a portrait for each character and the portrait persists after restarting the app.
3. The DM can store and edit each character's initiative modifier, AC, and Passive Perception.
4. The DM can change current/max HP and add/remove status labels.
5. The player display shows character portraits, names, HP bars, HP numbers, and statuses, but not private character attributes.
6. The DM can create, edit, and delete objectives/quests; they appear on the player display outside combat.
7. The DM can create, edit, and delete reusable monster templates, including initiative modifier, optional AC/HP/speed, attacks, abilities, portrait, and private notes. Templates persist after restarting the app.
8. The DM can add one or more copies of a saved monster template to an encounter. Each copy has a separate initiative total and current HP, and can be edited without changing the library template.
9. The DM can view a selected monster's reference information privately in the control window.
10. The DM can prepare a new queue containing all current party characters and add multiple monster/NPC entries.
11. The app can roll `1d20 + initiative modifier` for all combatants, and the DM can reroll one or all or manually edit totals.
12. The queue is private before combat starts.
13. The DM can manually reorder combatants with arrows, and Delay moves a combatant one position later without changing its initiative total.
14. During combat, the player display shows the initiative order with names and totals (and portraits when present), but never monster HP bars or numeric monster HP.
15. The DM can track monster HP in the control window. When the optional color indicator is enabled and monster HP is known, the player display uses the specified green/yellow/red thresholds without revealing a number or bar.
16. The DM can view party Passive Perception scores and compare them against a DC in the private control window.
17. HP/status/queue changes made in the control window appear on the player display without manually refreshing it.
18. Ending combat returns the display to the out-of-combat view and clears temporary initiative entries without resetting party HP or statuses.
19. The player display can be opened in its own window and placed into fullscreen on an external monitor.
20. The app works in a modern browser on Windows, macOS, and Linux.
21. Refreshing or restarting the app does not erase saved character profiles, character campaign state, monster templates and their reference details, portraits, or quest data.
