# Sudeki Remastered: modding status

*Last updated 2026-11-22*

What mods can change in Sudeki Remastered today, what is experimental and what is still planned. Mods go into the mods folder (or the configuration tool's Mods tab) and never touch the installed game. We update this page as the work moves on.

**The page: https://supremevoid.github.io/sudeki-remastered-modding-status/**

<details>
<summary>Changelog (latest 2026-11-22)</summary>

**2026-11-22**

- Quests: new triggers (reach a spot, interact, stand idle, kill, damage, heal, enter a zone, a quest's state, an item held, sit for a while) and actions (take items, sounds, effects, pictures, damage, heal, cure, knock out, wait, game over, the game's cutscenes and videos), once-only events; a second example mod, Quest Workshop, uses every one.
- Conversations branch (After =): a choice leads to further choices, with Back; new topics also on the game's own characters.
- The Modding Suite's Story: a mod's quests and conversations on one node graph, with Simulate to play them without the game; the game's quests open as read-only graphs.
- New: object ids, a readable lasting id for every game object and every mod thing (a Namespace in mod.ini), used for references between mods.
- Balancing: the party skills' durations, factors and heals (.balance [Skills], 55 numbers) and a few enemy behaviours (Krenn's recharge, drains, summons: [Enemies], 17 numbers), written into the game's scripts; the Suite's Skill effects and Enemy script values tables.
- Russian: the remaster's own texts are in Russian; the original game's texts and voices through a Russian language mod (mod.ini Language=Russian); mods may carry Russian texts. The modding guide in six languages.
- The Modding Suite has a new interface (docking panels, an event footer instead of pop-ups) and the Animation Editor is now its animation tabs; every file of a mod is reachable from its report and editable in its tab (quests, items, places, doors, new sounds and cues, new models and clips).
- The Mods tab shows a mod's preview picture (a picture named preview or mod in the mod's folder).

**2026-10-30**

- New: quests in the quest log, new items, choices to ask new characters and events when the character sits down (.quests), experimental.
- New characters: a model and animations of their own (on one of the game's skeletons), choices in conversations and a babbling voice.
- Saves and mods: old saves work with new mods; saves keep mod quests by name; the mods a save was made with are recorded, and loading a save whose mods are missing asks first.
- New: an Id in mod.ini (written by the Modding Suite) that identifies a mod for saves.
- An example mod with all of it: Lighthouse Rivet (a robot, a quest, a reward).

**2026-10-29**

- A balancing editor in the Modding Suite: supported (the Balancing tab).
- New: balancing values the game's scripts set (.balance files), supported.
- New: enemies of one zone changed alone (region copies), supported.
- Data values (.patch) now include character templates (enemy HP, XP, skills).
- Difficulty scaling: supported with limits (a setting in the ini file for now).
- Mods tab: balancing mods are compared value by value.
- New: the Steam and GOG versions of the game, supported.
- mod.ini: one name and a Markdown description in the author's language.
- New: the remaster's own content (benches, sitting down), which mods can replace.
- Interfaces (menus, the HUD): not planned; interface models are no longer listed as coming.
- The Modding Suite and the Animation Editor save into a target mod chosen in their toolbar.

**2026-10-28**

- Initial status.

</details>

🟢 Supported · 🟡 Supported, with limits · 🟠 Experimental · 🔵 In progress · ⚪ Planned · ⚫ Not planned

## Mods in general

| Feature | Status | Notes |
|---|---|---|
| Mod folders and .zip files, mod.ini (name, author, version, a Markdown description) | 🟢 Supported | One name and description in the author's language; a mod works the same in every language of the game. |
| A mod Id in mod.ini (identifies a mod for saves) | 🟢 Supported | Written by the Modding Suite when it makes or exports a mod; mods without one are known by their name. |
| Object ids (a readable, lasting id for every game object and mod thing) | 🟢 Supported | A mod's ids start with its Namespace in mod.ini; references between mods and onto the game's characters use them (@id). The game's 5,797 ids come from its own spawn files, so no mod shifts them. |
| A preview picture of a mod | 🟢 Supported | A picture named preview or mod (PNG, JPG ...) in the mod, shown in the Mods tab and the Modding Suite's report. |
| Steam and GOG versions of the game | 🟢 Supported | The same mods on both. |
| Load order, conflicts between mods, switching mods on and off | 🟢 Supported | In the configuration tool's Mods tab. Balancing mods are compared value by value: the Mods tab lists every value two mods set differently and which one wins. |
| TexMod / uMod packages (.tpf) turned into mods | 🟢 Supported | All 406 known texture hashes matched. |
| Checking a mod (errors and warnings for every file) | 🟢 Supported | Modding Suite, Mods tab. |
| Changes while the game runs | 🟢 Supported | Pictures, .materials and .lights are taken again when saved ([Mods] HotReload). Everything else applies at start. |
| Requires= (a mod that needs another one) | 🟡 Supported, with limits | Checked and warned about; the game does not act on it yet. |

## Textures and models

| Feature | Status | Notes |
|---|---|---|
| Replacing any file of the game's archives (models, textures, entities, tables) | 🟢 Supported | Same format as the original. |
| High-resolution textures (.png, .jpg, .dds BC1-BC3, BC7) | 🟢 Supported | Any resolution; animated textures frame by frame. |
| New textures under new names | 🟢 Supported | For a mod's model that names them. |
| Surface relief and parallax per texture (.materials) | 🟢 Supported |  |
| Models exported to glTF | 🟢 Supported | All 2,432 models of the game. |
| Models imported from glTF (props, effects, outfits) | 🟡 Supported, with limits | Characters keep their skeleton (same bones). Not yet: tangent frames, two-component UVs, cutscene morphs. Interface models are not planned (see Interfaces). |
| Showing the name of the texture under the cursor in the game | ⚪ Planned |  |

## Sound and video

| Feature | Status | Notes |
|---|---|---|
| Movies (Bink 1 .bik) | 🟢 Supported |  |
| Whole sound banks (.xwb, .xsb, .sf) | 🟢 Supported |  |
| Single sounds (.wav) | 🟢 Supported | Replaces one entry of a wave bank. |
| New sounds and cues, retimed speech | 🟠 Experimental | Looping new cues and the lip sync of retimed speech are not tested yet. |

## Texts, data and balancing

| Feature | Status | Notes |
|---|---|---|
| Texts (.strings), in every language | 🟢 Supported | Several mods add up. Russian too: the remaster's own texts are Russian; the original game's texts and voices come from a Russian language mod (mod.ini Language=Russian); a mod's .entities and .quests may carry Russian texts. |
| Data values (.patch) | 🟡 Supported, with limits | Several mods add up, character templates (enemy HP, XP, skills) included. The party's base stats and ability gains are kept in the save, so a change shows in a new game only. |
| A balancing editor in the Modding Suite | 🟢 Supported | The Balancing tab: 14 tables (weapons, armour, potions, the party, abilities, the level curve, skills, enemies, drops ...) with the game's names; single cells or a whole column at once (multiply, add, set). |
| Balancing values the game's scripts set (.balance) | 🟢 Supported | Rune strengths, blacksmith and shop prices, what shops sell, traders' prices, defence factors, the AI's damage factor, quest rewards. Quest rewards are not tested in the game yet. |
| Skill and enemy numbers in the game's scripts (.balance [Skills], [Enemies]) | 🟢 Supported | The party skills' durations, factors and heals (55 numbers) and a few enemy behaviours (Krenn's recharge, the queen spider's second stage, the Shadow Ghosts' and Hydrogenates' drains, summons: 17 numbers), written into the loaded scripts. In the Modding Suite's Balancing tab: Skill effects (with each skill's formula) and Enemy script values. |
| Enemies of one zone changed alone (region copies) | 🟢 Supported | A copy of a monster for one zone, edited on its own; bosses are left out (the scripts spawn them). |
| Difficulty scaling (damage, enemy HP, XP, money) | 🟡 Supported, with limits | On top of whatever balancing mods set. A setting in the ini file for now, not yet in the menus. |
| Interfaces (menus, the HUD) | ⚫ Not planned | The layouts live in the interface models and the game's program, out of a mod's reach. Interface changes come as features of the remaster itself, such as its options menu. |

## Animation

| Feature | Status | Notes |
|---|---|---|
| Poses and animations for photo mode (.anim) | 🟢 Supported | Made in the Modding Suite's animation tabs (the former Animation Editor), several animations open at once. |
| Replacing the game's own animation clips (walks, idles, attacks) | 🟢 Supported | On any skeleton: party, NPCs, monsters. |
| Clip events (footsteps, sounds, effects) | 🟢 Supported |  |
| New clips played by a character's states | 🟢 Supported | Through a .patch of the character's .ani file. |

## Light and look

| Feature | Status | Notes |
|---|---|---|
| New lights in zones, changes to the game's lamps, torches and fires (.lights) | 🟢 Supported | Placed in the Modding Suite's zone view; ray-traced shadows where ray tracing is on. |
| Colour grading (LUTs) from mods | ⚪ Planned |  |

## World and content

| Feature | Status | Notes |
|---|---|---|
| New doors, rooms and places to sit (.doors, .rooms, .places) | 🟠 Experimental | A new door into a tavern and places to sit work in the game. A copied room loads but its geometry is not drawn yet. |
| The remaster's own content (the benches of New Brightwater, sitting down) | 🟢 Supported | Built in and always there; a mod replaces any piece of it with a file or place of the same name. |
| New characters (NPCs with an outfit or a model of their own, a name, lines, choices, a walk) | 🟠 Experimental | Made in the Modding Suite. Their own model and clips on one of the game's skeletons; a babbling voice; no spoken lines with lip sync; no skeleton of their own yet. |
| Quests, new items, conversation choices, events (.quests) | 🟠 Experimental | Whole quests with rewards work in the game (examples: Lighthouse Rivet, Quest Workshop). Triggers: reach a spot, interact, stand idle, kill, damage, heal, enter a zone, a quest's state, an item held, sit for a while; once-only events. Actions: start, stage, complete, give and take items, money, XP, messages, sounds, effects, pictures, damage, heal, cure, knock out, wait, game over, the game's own cutscenes and videos. Not yet tested: the kill trigger in a real fight, counts across a save and a load. A mod's own cutscenes are planned. |
| Conversations that branch, topics on the game's own characters | 🟠 Experimental | After = makes a choice lead to further choices (a tree, with Back). A mod's topic can be offered by one of the game's characters before their own conversation. |
| The Story: a mod's quests and conversations as a node graph | 🟢 Supported | The Modding Suite's Quests tab: quest stages, topics and events as nodes, Undo and Redo, problems shown on the nodes, Simulate to play stages and choices without the game. The game's own quests open as read-only graphs with the conditions their scripts test. |
| Script mods (quests, events, mechanics) | 🔵 In progress | Quests, conversations and events with their triggers and actions are made from .quests files; the game's quests are decoded into graphs. A decompiler and a compiler for any script are next. |
| Whole new levels | ⚫ Not planned | Needs collision and navigation formats that are not decoded. |
| Saves and mods (old saves, mod quests, missing mods) | 🟢 Supported | No new game needed for mods. Mod quests are saved by name; loading a save made with a mod that is now missing or switched off asks first. |
| Editing save games, the game's code | ⚫ Not planned | Mods change the game's data, not its program or your saves. |

## Tools for modders

- **Configuration tool, Mods tab**: Install, order, switch and import mods, with each mod's preview picture; the modding guide in six languages.
- **Sudeki Modding Suite**: Every asset of the game read from your own install: textures, models, characters, animations, zones, sounds, texts, data. Checks mods and makes them (materials, lights, balancing, new characters, quests and conversations on the Story graph, places and doors, new sounds and cues, glTF import) into the target mod chosen in its toolbar; every file of a mod is linked from its report. Its animation tabs make poses and animations for Tal, Ailish, Buki and Elco and edit the game's own clips for any skeleton.
- **Extract Game Assets**: The game's models (glTF) and textures (PNG) from your own install, as a start for mods.

Sudeki Remastered is a fan project; you need your own copy of Sudeki.
