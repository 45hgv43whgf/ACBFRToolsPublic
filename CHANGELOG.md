# Changelog

## v1.20

- Fixed fist-combat and sheathed-sword chain-opening takedowns occasionally failing to trigger due to an out-of-bounds read on the single-entry weapon selection list.
- Added a Model Changer tab that replaces any of 36 playable outfits' appearance part lists in memory with any of 183 named models (162 NPCs + 21 story/special outfits) or all 259 appearance table entries.
- NPC Spawner: added a Crew outfit selector for Hired pirates covering Default plus all 14 Jackdaw crew costumes.
- Added four toggleable Camera options (off by default, supported on all builds via signature scans): Remove camera input lock (applies immediately), Disable double-assassination camera, Disable related assassination cameras, and Disable Jackdaw travel-speed camera (restart the game after toggling).
- Save editor (Forts): conquering optional forts now also writes their breached door and destructible damage states in INTERACTIONS so editor-conquered forts match normal in-game captures.
- Save editor (Forts): detects incomplete conquered optional forts (missing map icon, map region, world state, fast travel, officer icon, fleet entry, quest completion, or door/damage state) and lets you reapply Conquered to fill missing pieces without resetting the fort or overwriting completed quest/journal timestamps.
- Save editor (Forts): detects a broken half-finished Punta Guarico ("The Forts" / SQ05_M10) story fort state when post-capture progress is already saved alongside missing/stuck state, and offers an opt-in Repair conquered option (excluded from Conquer all). Unstarted and normally in-progress saves stay read-only.
- Updated the F4 tab strip to wrap cleanly onto multiple rows when the menu window is too narrow for all tabs.

## v1.19

- fixed Hide upgraded ram and Hide upgraded hull armor preventing the Jackdaw's inventory from attaching after loading a save, which left ship weapons unusable and ship options waiting. Both visual options now preserve weapon functionality and upgrade stats.

## v1.18

- added Hide upgraded ram and Hide upgraded hull armor under Ship to visually restore the base bow and hide hull armor plating while keeping upgrade stats. Reload your save to apply.
- added individual Memories sections for Blackbeard's Treasure, Captain Stede Bonnet, Former Glories, and A Finished Home, and grouped Art Lover, Mayan Mysteries, and Damn Fine Gear under Collectible Milestones so their final reward goals can be replayed.
- added separate Memories sections for Naval Contracts (15), Assassination Contracts (30), Templar Hunts (16), and Officer Quests (12), including contract and quest titles, across all supported executables.
- side quests appear once completed. Turn on Show uncompleted / active memories (read-only) to see unfinished quests with Replay disabled.
- fixed consecutive replays downgrading Edward's gear and the Jackdaw by backing up the campaign loadout before launch and restoring it on Return to Campaign.

## v1.17

- added unassigned keyboard and controller shortcuts for whistle controls, encounter options, weather, camera and character distances, movement speeds, field of view, selected memory options, the quartermaster, and other gameplay switches. Assign them in Hotkeys.
- avoided a handled access violation during ship-weapon discovery when a candidate contains an invalid context pointer.
- added crash diagnostics that append exception details and a stack trace when available to scripts/ACBFRToolsCrash.log; some handled exceptions may also be recorded.
- added whistle controls under Player: adjust target range from 10% to 10,000%, choose up to 20 eligible guards to investigate one whistle, allow targeting through obstacles, allow targeting active offscreen guards with an optional all-directions setting, and optionally mark identified in-range guards through walls. Markers use + / − for height differences; only active, loaded guards can be targeted.
- unarmed takedowns and finishing punches in ship boarding and fort assaults (including the fort commander) kill eligible regular enemies natively while keeping the unarmed animations, letting morale, crew targeting, and war-room capture advance normally
- added Kill enemies after non-lethal takedowns to the Player tab. When enabled, eligible regular enemies taken down with Edward's unarmed combat, stealth, aerial, or finishing-punch takedowns die natively anywhere in the game while keeping the unarmed animations (useful for missions that require enemy kills). Boarding and fort handling remains automatic when the toggle is off.
- added limited support for game version 1.0.6 (including the optional Guard Disarm add-on) (expect crashes)
- added Turn off walk by default in combat under Walk by default. It temporarily restores normal movement during combat and returns to the selected pace afterward.
- added Audio from Free Cam under Camera → Free Cam so 3D game audio follows the free camera's position and facing direction instead of Edward's while Free Cam is active.
- blocked launching a Memory Replay while aboard the Jackdaw so you aren't hit by the game's same-world ship-teardown crash (fast-travel to land first).

## v1.16

- added a Memories tab for replaying completed story memories
- added Slow walk speed to the Player tab for Walk by default and the game's hold-to-walk control
- added Adéwalé as quartermaster to the Ship tab. He takes Anne Bonny's place at the Jackdaw's wheel when the berth loads.
- explained the required save folder layout in the save editor and added a verified account ID fallback for saves stored elsewhere.
- fixed unavailable equipment appearing in Unlocks on older game builds
- fixed non-lethal takedowns from above so guards stay unconscious and the takedown stays available while aiming at the same target

## v1.15

- added the Creed 20 Outfit and Brotherhood Compass to Edward's equipment picker when their assets are available in the installed game
- added Non-lethal takedowns from above to the Player tab. Eligible enemies show the Takedown prompt and Edward knocks them out unarmed. The option works independently of fist combat modes and excludes scripted bosses. Assign an optional shortcut under Hotkeys → Player
- added controller support for Walk by default. The stick starts at a walk on foot. Assign Switch walking/running under Hotkeys → Player to change pace. Hold Sprint to temporarily override the selected pace
- added Take ship's wheel to the Ship tab. Mount the Jackdaw's wheel from the deck, shore or water within the adjustable Wheel reach (10–250 m, default 100 m). Keyboard and controller shortcuts start unassigned under Hotkeys → Ship
- fixed an issue where Fight with fists only + Hidden Blade takedown and Hidden Blade takedown after parry used fist takedowns even after Edward unlocked the blade
- fixed Hidden Blade takedown after parry falling back to fists when Keep swords sheathed when combat starts and Punch when swords are sheathed were both enabled
- made chain follow-ups after eligible combat takedowns consistent across both fist modes and Punch when swords are sheathed

## v1.14

- added full support for Assassin's Creed Black Flag Resynced v1.0.9 (Steam build 26885216, Ubisoft Connect, and Ubisoft+) alongside full v1.0.8 support
- fixed Walk by default so Edward keeps his selected pace while the mod UI is open or Free Camera is active. The game's Walk key still switches between walking and running when the game receives keyboard input, including while Free Camera follows Edward.
- integrated Extended Waves into the ASI. The stock Caribbean ocean now loads 11 and 12 Bft wave profiles without a separate Forge patch
- added optional keyboard and controller shortcuts for Keep hood on and Keep hood off. Both start unassigned. Press the active shortcut again to return hood control to the game
- added optional keyboard and controller shortcuts (all unassigned by default) for World time -1 / +1 hour, Show Undug Treasure Markers, Schedule encounter, Hold Attack stealth takedown mode, Clean / Wet / Dry Edward (one-shot and persistent), Spawn selected NPCs, Remove all / dead spawned NPCs, and Hide bodyguard bottle icons
- added Hold Attack stealth takedown to the Player tab. Choose a lethal Hidden Blade takedown or a nonlethal unarmed knockout with either sword-sheathing or fist combat option enabled. Unarmed works on regular enemies, including brutes and captains, even outside stalking zones. Scripted bosses are excluded
- added an optional Guard disarm (Experimental) add-on as a separate download. The mod detects it automatically and only shows the option and its Hotkeys binding when set up. After a parry, press F to take a guard's sword with empty hands or knock it to the ground with Edward's own swords drawn. The option starts off. The unarmed move has one paired animation. The armed move uses the normal parry recovery. Disarmed guards may show unexpected stance or weapon behavior. Verified in-game on Steam; supports all v1.0.8 and v1.0.9 store executables. See Installation for the separate download and one-time setup

## v1.13

- added the NPC Spawner with 624 entries across 26 categories, including ship crews, Jackdaw officers, story friends and enemies, soldiers, civilians, dancers and animals. Spawn up to 16 per batch and track up to 1,024 at once
- added a spawned NPC list with life status and controls to remove one NPC, all dead spawns, or all spawns
- added the option to spawn pirates already hired or recruit other human NPCs as Edward's bodyguards, with support for mixed groups across batches
- added a keyboard or controller Follow / Wait shortcut for spawned bodyguards and a toggle for their overhead bottle icons
- added Walk by default, with the assigned Walk control toggling between walking and running and Sprint temporarily overriding either pace
- added Customize hidden gear for chest and hip pistols, the blowpipe, stowed swords and rope dart, upper and lower belts, pistol and sword holders, the back pouch and both equipped trinkets. The lower belt can be hidden on 45 of 48 outfit variants. Tooltips explain which holders hide with the belt
- added Clean Edward, Wet Edward and Dry Edward, each with a persistent toggle
- added Hide search and Hide Enabled only to the System tab to free up space above the F4 tabs
- fixed saved gameplay settings that only took effect after visiting their F4 tab, such as Allow Fast Travel from restricted zones
- improved F4 overlay compatibility with frame generation when the game replaces or resizes its DirectX 12 swap chain, including menu flicker and incorrect HDR sizing after a resize
- made F4 reopen faster when the language files are unchanged
- the save editor now recovers from interrupted backups and keeps automatic save-folder selection within the detected game edition
- waypoint terrain sampling now recognizes numbered Oodle libraries in either the scripts folder or the game folder

## v1.12

- added Hide language selector
- added French, Italian, Spanish, Arabic, Traditional Chinese, Korean, Japanese, Polish, German and Brazilian Portuguese translations
- added keyboard combinations for hotkeys
- added search in F4 and Hotkeys
- added Enabled only filter
- improved save-editor columns with full-text tooltips and remembered window sizes and column widths
- added independent interface scale
- added Enabled, Active, Waiting and Unavailable status labels for gameplay options
- fixed Noclip following a ship's movement after flying away from its deck
- added Allow leaving the helm in storms
- added Weather encounters away from helm for automatic and F4 encounters

## v1.11

- added automatic retry of failed gameplay initialization checks to prevent Ship controls and currency editing from remaining unavailable after a temporary startup failure
- added Simplified Chinese, Russian and Turkish translations, with support for editable language files and custom languages
- improved Free Cam and the independent Hide HUD and markers option to hide ship boarding outlines and beams
- added Free Cam naval controls with independent cannon direction, configurable weapon cycling, firing and weapon-mode shortcuts

## v1.10

- added Pick up / drop guard sword
- added Keep swords sheathed when combat starts
- added Draw / sheathe swords
- added Punch when swords are sheathed
- added Disable guard loot drops
- added Hide HUD and markers & Hide ship aiming guides
- added World loading distance, Scenery detail distance, NPC detail distance, and Crowd activation distance sliders
- updated Free Cam to hide the ring and beam at ship docking locations

## v1.09

- added analog controller movement and look to Free Cam
- added pickup and drop for dropped guard swords with a keyboard or controller binding
- added manual sword draw and sheathing during combat using the game's mapped sword control
- restored the right-hand combat grip for guard swords and protected them during sword finishers
- updated Free Cam to hide the ring and beam at ship docking locations
- added Hide HUD and markers for gameplay with the normal camera
- added Hide ship aiming guides for broadsides, bow guns and fire barrels
- added World loading distance to load detailed buildings, roofs and other large scenery farther from Edward
- added Scenery detail distance to adjust how far loaded scenery keeps its detailed models, from 25% to 1,000%
- added NPC detail distance to adjust how far active characters keep their detailed models, from 25% to 1,000%
- added Crowd activation distance to adjust how far from Edward pedestrians become full characters during gameplay and Free Cam
- added analog controller movement and look to Noclip for Edward and the Jackdaw
- added multi-button controller shortcuts in Hotkeys
- added shared keyboard and controller bindings for Free Cam and Noclip movement, look and boost, with a reset to defaults
## v1.08

- added Fight with fists
- added Fight with fists with Hidden Blade takedown
- added Always perfect parry
- added Parry unblockable melee attacks
- added Double takedown whenever possible
- added Hidden Blade takedown after parry
- added Unlimited chain takedowns
- added Easier chain takedowns
- added Chain takedowns on brutes
- added Early chain takedowns on bosses
- added Absorb gunshots
- added No rope dart cooldown
- added Rowboat God Mode for harpooning hunts
- added Unlimited harpoons for harpooning hunts
- updated Free Cam to hide loot beams above unlooted bodies
- removed the combined No ship ammo cost toggle
- added No heavy shot cost
- added No fire barrel cost
- added No mortar round cost
- added Unlimited boarding swivel shots
- grouped the cargo editors under Ship cargo

## v1.07

- separated Reveal All Locations from Unlock All Viewpoints and made map-wide points of interest optional
- added individual viewpoint synchronization and relocking, with optional discovery of nearby points of interest
- added individual tavern unlocking and relocking so brawls can be replayed
- excluded Havana’s story viewpoint and tavern from Unlock all by default, with both still selectable individually
- added individual fort capture and reset to Conquer All Forts
- updated Free Cam to hide the rings and beams at ocean hunts and diving-bell sites
- made Edward’s Noclip movement camera-relative and added Follow camera pitch
- added separate shanty controls for weather, naval combat and restricted zones
- added Instant fort victory and Instant fort victory + finish for optional forts
- added World is a restricted zone for enemy detection on land and at sea
- added an Eagle Vision radius slider from 100% to 1000%
- added Keep hood on and Keep hood off for Edward

## v1.06

- added 29 missing items to Unlocks (16 Edward equipment items and 13 Jackdaw cosmetics)
- improved startup logging for splash-screen hangs

## v1.05

- added the NG+ counter editor
- added Red Bull's Wings of the Tempest Sails and renamed the trinket to Stormrunner Pendant

## v1.04

- fixed Open Special Chests and Open All Manuscript Chests
- fixed the 60-second delay when switching away from fog, rain, or thunderstorm presets
- extended Noclip to crouching, climbing, swimming, falling, and steering the Jackdaw
- extended No ship ammo cost to both boarding swivel guns
- extended civilian warning and desync suppression to fishing boats
- added Map Progress by Location
- added Teleport to Waypoint
- added Follow Edward and Follow Jackdaw to Free Cam
- added Freeze World Time
- added controls to view, block, schedule, and loop weather encounters
- added Wind and Waves controls and the optional Extended Waves add-on
- added regional weather readouts and an option to ignore regional weather while a preset is selected
- added Allow travel sails in storms and Keep travel sails near obstacles
- added Instant boarding victory
- added Instant tavern game victory
- added the Kenway’s Fleet editor

## v1.03

- added Set Escudos to the Player tab and 29 New Game+ items to Unlocks
- added Show Undug Treasure Markers
- added Disable Story Map Locks
- added Unlock All Viewpoints & Reveal All Locations
- added Open All Ordinary Chests
- added Open All Manuscript Chests
- added Collect All Letters
- added Collect All Shanties
- added Complete All Local Hunts
- added Conquer All Forts
- added Edward's Manor Art
- added Open Special Chests
- added Unlock All Taverns
- added Collect All Treasure Maps
- added Collect All Maya Stones
- Manual save edits now update the slot's in-game date and time.
- Raised the maximum Time Scale to 10×
- Free Cam now hides the gameplay HUD and interaction prompts
- fixed the missing Arroyos viewpoint in Unlock All Viewpoints

## v1.02

- fixed early Edward and Jackdaw searches and notifications in the main menu and white loading room. Saved options resume when gameplay loads.
- added Ubisoft Connect and Ubisoft+ support for game version 1.0.8.
- added Edward's Upgrades under Unlocks. Raise or lower all seven lines for health, pistol holsters, pouches, and dart durations.
- moved Jackdaw Upgrades to its own Unlocks editor. Raise or lower any of 17 upgrade lines. Downgrading removes higher tiers and equips the chosen tier.

## v1.01

- fixed save file unknown header handling & preservation
- fixed NG+ save file checks
- added alternative winmm.dll loader (alternative to the supplied version.dll loader)

## v1.00

- initial release
