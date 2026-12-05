# Sudeki Remastered: modding status

*Last updated 2026-12-05*

What mods can change in Sudeki Remastered today, what is experimental and what is still planned. Mods go into the mods folder (or the configuration tool's Mods tab) and never touch the installed game. We update this page as the work moves on.

**The page: https://supremevoid.github.io/sudeki-remastered-modding-status/**

<details>
<summary>Changelog (latest 2026-12-05)</summary>

**2026-12-05**

- New: a Blender add-on, Sudeki Bridge, installed from the Modding Suite's Help menu (Blender 4.2 or newer). It opens zones, models and animations straight from the game or your mod, checks what you made and sends it back into your mod; no export options, no file names by hand. It asks before it writes over a version your scene was not made from.
- The game's own zones can be changed: exported as a glTF scene with the drawn model, the collision, the walkable area and the markers, edited, and put into a mod in place of the original. The game's lights, water and everything you did not touch stay. The change can be undone.
- Collision and walkable area are ordinary objects in the scene (COL_ and NAV_ names), for the game's zones and for a mod's own; the Modding Suite's map view shows both.
- A mod's own zones in Blender: open, change and send them, or start a new one with New Zone (a small closed room with a floor, walls, a Start and an Exit). What was changed in the Modding Suite meanwhile stays.
- The game's animations in Blender, on the character that plays them, for every skeleton: only the bones you changed are written, footsteps and sounds are markers on the timeline, new clips too.
- Photo-mode animations and poses in Blender for Tal, Ailish, Buki and Elco, with their faces.
- Movement from another rig (an .fbx or .bvh, Mixamo's or Rigify's bone names) taken over onto a game character in Blender. Better posture for such movements in the Modding Suite too: Ailish's chest no longer tilts forward.

**2026-11-26**

- The example mod Arena of Sol is done: a Roman arena under its own blue sky, three rounds and a boss fight opened by camera sequences, a crowd that cheers each hit, townsfolk, a shop with a magic staff, a quest giver and the Temple of Sol, a second zone of the mod behind a door in the arena's forecourt.
- Outdoor zones of a mod (.rooms Outdoor = yes): entered and left by a zone change like the game's journeys between regions, the whole party along, with their own sky, sun, sun shadows and music; the door's Return says where the party comes back out. Rooms stay interiors as before.
- A zone's own sky and light: Sky (a clear sky in its own colours, or one of the game's skies), Sun, SunColour, Clouds and Fog in .rooms; sun shadows for a zone made from glTF (daylight).
- Music in a mod's zone: Music = none (silence, also after a Spirit Strike or a skill), outside (the game's way) or one of the game's battle scores in an outdoor zone.
- Several zones in one mod, and a door in a mod's zone that leads into another of its rooms (and back to that door).
- Fight triggers for events: hit, blocked, dodged or defeated, filtered by who, where, damage, share of health, critical hits and knockdowns, every n-th time or by chance; a sound picked at random from a list (Sound = a | b | c).
- Conversations: greetings chosen by a quest's state, conditions over a range of stages (before stage n, from stage n), an item held before a topic is asked.
- Sequences hide the game's interface from their first frame while they have the controls; a Bars = on | off step shows or hides the black bars at any moment.
- Modding Suite: sequences in the Quests tab (a node of the Story graph and a shot list with a field per step, the camera taken from the zone view), props placed and turned in the map view, a room's Outdoor box and Music, the zone wizard keeps a zone's daylight.
- Fixed: a copied weapon is drawn and fires; new item pictures and a boss bar's picture reach the interface (the old known problems of shops and items).

**2026-11-25**

- An enemy of a mod's own: its own attacks (damage, timing, hit areas, effects, new attack slots, thrown attacks), behaviour, animations, sounds and phases; the Arena of Sol's four enemies are made this way, the bronze bull with every motion its own and an entrance.
- Sequences: a camera that drives and looks, the controls taken and given back, spoken lines as subtitles, battles, clips, lights and fire effects changed on a script; the arena's rounds open with one.
- Props with collision and clips in a mod's room (a gate that closes during a fight); a minimap for a mod's zone, drawn from its walkable area; zones of several sectors.
- Entries in the game's list of defeated enemies for a mod's enemies, with text and picture; a boss bar's own picture; item icons and other interface pictures under new names.
- Modding Suite: a mod's zone made from a glTF scene (a wizard), shown in the map view with its characters, paths, lights, starts, exits, battle points and event places; editors for rooms, enemies and their attacks, battles, shops, items' keys, spoken lines, doors, script functions; the mod check knows the new kinds.

**2026-11-22**

- A zone of a mod's own: the example mod Arena of Sol brings a Roman arena behind a door in New Brightwater, with its own model, textures, collision and navigation (made from glTF), townsfolk, a shop and a tournament of three rounds.
- New enemies and battles: copies of the game's monsters with their own models, fights with waves and a boss bar, an event when a fight is won.
- Shops in a conversation, potions and weapons as items with readable keys, recorded lines for new characters, fire effects at lights, doors that take over a locked door, script functions in a mod (.scripts).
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
| A Blender add-on for zones, models and animations (Sudeki Bridge) | 🟠 Experimental | Opens them from the game or the mod and sends them back through the Modding Suite, which has to be installed. Blender 4.2 or newer, tested with 5.3. Placed things (lights, places to sit, doors, characters) are still made in the Modding Suite. |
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
| Models imported from glTF (props, effects, outfits) | 🟡 Supported, with limits | In the Modding Suite or with the Blender add-on. Characters keep their skeleton (same bones). Not yet: tangent frames, two-component UVs, cutscene morphs (the high-detail outfits of Ailish and Buki, some weapons); the Modding Suite and the add-on say so. Interface models are not planned (see Interfaces). |
| Showing the name of the texture under the cursor in the game | ⚪ Planned |  |

## Sound and video

| Feature | Status | Notes |
|---|---|---|
| Movies (Bink 1 .bik) | 🟢 Supported |  |
| Whole sound banks (.xwb, .xsb, .sf) | 🟢 Supported |  |
| Single sounds (.wav) | 🟢 Supported | Replaces one entry of a wave bank. |
| New sounds and cues, retimed speech | 🟠 Experimental | Recorded lines for new characters play in the game; an event can pick a sound at random from a list. Not possible yet: a mod's own looping sounds and music (new cues play once). Not tested: the lip sync of retimed speech. |
| Music in a mod's zone (.rooms Music) | 🟠 Experimental | none: silence in the zone, held even when a Spirit Strike or a skill brings the music back up; outside: the game's way; in an outdoor zone one of the game's battle scores (written, not heard in the game yet). A mod's own music is not possible yet. |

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
| Poses and animations for photo mode (.anim) | 🟢 Supported | Made in the Modding Suite's animation tabs (the former Animation Editor), several animations open at once, or in Blender with the add-on, the face included. |
| Replacing the game's own animation clips (walks, idles, attacks) | 🟢 Supported | On any skeleton: party, NPCs, monsters. In the Modding Suite or in Blender with the add-on; only the bones that were changed have to be in the mod, the others keep the game's movement. A clip cannot change the size of a bone. |
| Movement from another rig (motion capture, Mixamo, Rigify) | 🟡 Supported, with limits | glTF, BVH or, in Blender, anything on an armature; the bones are paired by their names, and the pairs can be changed by hand. Tested with rigs made for the tests, not yet with downloaded ones. |
| Clip events (footsteps, sounds, effects) | 🟢 Supported | In Blender they are markers on the timeline. |
| New clips played by a character's states | 🟢 Supported | Through a .patch of the character's .ani file. |

## Light and look

| Feature | Status | Notes |
|---|---|---|
| New lights in zones, changes to the game's lamps, torches and fires (.lights) | 🟢 Supported | Placed in the Modding Suite's zone view; ray-traced shadows where ray tracing is on. A light can carry a fire effect at its place (a brazier, a torch). |
| A zone's own sky, sun and fog (.rooms Sky, SkyColour, Sun, SunColour, Clouds, Fog) | 🟠 Experimental | A clear sky in the zone's own colours or one of the game's skies, the sun's height and direction with shadows (with ray tracing on and off), cloud cover and fog. Clouds above none and a game sky by name are not tested in the game yet. |
| Colour grading (LUTs) from mods | ⚪ Planned |  |

## World and content

| Feature | Status | Notes |
|---|---|---|
| New doors, places to sit, doors that take over a locked door (.doors, .places) | 🟠 Experimental | A new door into a room of the game or of a mod, places to sit; a door can stand where the game has one that only says "Locked". A door in a mod's zone can lead into another of its rooms (the arena's temple); a door into an outdoor zone says where the party comes back out (Return). |
| The game's own zones changed: model, collision, walkable area | 🟠 Experimental | Exported from the Modding Suite's map view as a glTF scene or opened with the Blender add-on, edited, and sent into the mod in place of the original; the change can be undone. The game's lights, water, entrances, exits, characters and enemies stay where they are, and a check names those that no longer stand on the walkable area. All 80 zones with a model of their own went out and back in a test; four were looked at in the game (New Brightwater, a house there, the Temple of Mo, the Outpost). Limits: exits and the minimap's size and place cannot change; 26 large zones lose their visibility cells, so everything in them is drawn at once. Walking from a changed zone into the next one is not tested yet. |
| A zone of your own: a new place with its model, collision and navigation (.rooms) | 🟠 Experimental | Made from a glTF scene in the Modding Suite, or in Blender with the add-on (New Zone starts with a small closed room); the game's other files of a zone are made at start. A room (an interior, like the game's houses) or an outdoor zone (Outdoor = yes: entered by a zone change, the whole party along, its own sky, sun, shadows and music). Several zones in one mod, several navigation sectors, a minimap drawn from the walkable area. The example mod Arena of Sol: an outdoor arena behind a door in New Brightwater and the Temple of Sol inside it. Limits: one visibility cell a zone, no water in a new zone, no looping sounds or music of its own; a save made inside a mod's zone needs the mod to load. |
| New enemies and battles ([Monster:], [Attack:], [Battle:]) | 🟠 Experimental | An enemy starts as a copy of one of the game's monsters and can have its own model, attacks (damage, timing, hit areas, effects, new slots, thrown attacks), behaviour numbers, animation states, sounds, a script for phases and an entry in the list of defeated enemies. A battle makes enemies appear in waves, with a boss bar and its picture, and runs an event when all are defeated. Still the game's: the skeleton and the AI's state machine. In a room the rest of the party stays outside; in an outdoor zone it comes along (not yet seen with a full party). |
| Sequences: camera, controls, lines, effects on a script ([Sequence:]) | 🟠 Experimental | Steps in order: take and give back the controls (the game's interface hidden meanwhile), show or hide the black bars, cut, drive and turn the camera, wait (seconds, a line, a sound, the enemies), spoken lines as subtitles, start a battle, play a clip, change lights and fire effects, move a prop, fade; the confirm button skips. The same steps can be called from a mod's script functions. Made in the Modding Suite's Quests tab as a shot list, the camera taken from the zone view. Not yet: an effect on a character's bone, a camera that follows a moving enemy. |
| Props with collision and clips in a room ([Prop:]) | 🟠 Experimental | A model placed in a mod's room that blocks the way and plays its clips from a sequence or script (the arena's gate closes when a round starts and opens when it is won). Placed, turned and raised in the Modding Suite's map view. |
| Shops, potions and weapons as items ([Shop:], item keys) | 🟠 Experimental | A character's topic opens the game's shop screen with the mod's and the game's items; potions with their own healing and cures; a copy of a party weapon with its own damage, element, shot, model and weapon page pictures; items with icons and models of their own. Limits: an animated icon shows its first frame only; choosing a new weapon in the game's own weapon menu was not seen in a test. |
| The remaster's own content (the benches of New Brightwater, sitting down) | 🟢 Supported | Built in and always there; a mod replaces any piece of it with a file or place of the same name. |
| New characters (NPCs with an outfit or a model of their own, a name, lines, choices, a walk, spoken lines) | 🟠 Experimental | Made in the Modding Suite. Their own model and clips on one of the game's skeletons; a babbling voice or recorded lines (Say), without lip sync. |
| Quests, new items, conversation choices, events (.quests) | 🟠 Experimental | Whole quests with rewards work in the game (examples: Lighthouse Rivet, Quest Workshop, Arena of Sol). Triggers: reach a spot, interact, stand idle, kill, damage, heal, enter a zone, a quest's state, an item held, sit for a while, and fight triggers (hit, blocked, dodged, defeated, filtered by who, where, damage, critical hits, knockdowns, every n-th time or by chance); once-only events. Actions: start, stage, complete, give and take items, money, XP, messages, sounds (also one picked at random), effects, pictures, damage, heal, cure, knock out, wait, game over, the game's own cutscenes and videos, a mod's sequences. Not yet tested: counts across a save and a load. |
| Conversations that branch, greetings, topics on the game's own characters | 🟠 Experimental | After = makes a choice lead to further choices (a tree, with Back). Greetings chosen by a quest's state; topics offered over a range of a quest's stages or when an item is held. A mod's topic can be offered by one of the game's characters before their own conversation. |
| The Story: a mod's quests and conversations as a node graph | 🟢 Supported | The Modding Suite's Quests tab: quest stages, topics and events as nodes, Undo and Redo, problems shown on the nodes, Simulate to play stages and choices without the game. The game's own quests open as read-only graphs with the conditions their scripts test. |
| Script mods (quests, events, mechanics) | 🔵 In progress | Quests, conversations, events, battles and shops are made from the mods' files; a mod can also bring functions of the game's script language as assembler text (.scripts). A decompiler and a compiler for a readable language are still to come. |
| Whole new levels | ⚪ Planned | A mod's zones work, also outdoors (see "A zone of your own"), but to the game they are still small places reached by a door: a real region of the game, streamed as the party walks, needs its own archive and several visibility cells, which the tools do not write yet. |
| Saves and mods (old saves, mod quests, missing mods) | 🟢 Supported | No new game needed for mods. Mod quests are saved by name; loading a save made with a mod that is now missing or switched off asks first. |
| Editing save games, the game's code | ⚫ Not planned | Mods change the game's data, not its program or your saves. |

## Tools for modders

- **Configuration tool, Mods tab**: Install, order, switch and import mods, with each mod's preview picture; the modding guide in six languages.
- **Sudeki Modding Suite**: Every asset of the game read from your own install: textures, models, characters, animations, zones, sounds, texts, data. Checks mods and makes them (materials, lights, balancing, new characters, quests and conversations on the Story graph, sequences as shot lists, places and doors, new sounds and cues, glTF import, a zone from a glTF scene, rooms and outdoor zones, props, enemies and battles, shops, script functions) into the target mod chosen in its toolbar; every file of a mod is linked from its report. Its animation tabs make poses and animations for Tal, Ailish, Buki and Elco and edit the game's own clips for any skeleton.
- **Blender add-on Sudeki Bridge**: Zones with their collision and walkable area, models, the game's animations and photo-mode animations in Blender, with the Modding Suite behind it: open, check, send. Installed from the Modding Suite (Help > Install the Blender Add-on...).
- **Extract Game Assets**: The game's models (glTF) and textures (PNG) from your own install, as a start for mods.

Sudeki Remastered is a fan project; you need your own copy of Sudeki.
