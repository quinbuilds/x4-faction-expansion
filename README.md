# X4 Faction Expansion Pack

Give five more factions a way to claim territory, let landless factions try to rebuild, and open diplomacy with the Scale Plate Pact in X4: Foundations 9.00. The pack contains six extensions, each with its own toggle in X4’s Extensions menu. Their names begin with **Faction Expansion Pack** so they are easy to identify together.

The [1.4.3 pack ZIP](package/x4-faction-expansion-pack-1.4.3.zip) is available here. The mod is also listed on [Nexus Mods](https://www.nexusmods.com/x4foundations/mods/2682).

Version 1.4.3 permits Court of Curbs vassalization after either Free Families Conflict ending. Version 1.4.2 preserves Dynamic Universe’s relation lock when Scale Plate is a vassal. Version 1.4.1 updates the faction home shipyard designs and migrates the original minimal standalone yards on load. Version 1.4.0 adds the optional Closed Loop Faction Equipment extension and gives the pack extensions a common name prefix. Version 1.3.2 corrects two expressions rejected by X4 while loading a new universe. Version 1.3.1 delays the home shipyard and garrison review loops until game time advances, including after every reset. It also fixes Scale Plate ship job selectors so X4 applies each change to a single job.

## Pack extensions

### More Faction Sector Claims

**Sector claims.** Alliance of the Word, Fallen Families, Ministry of Finance, Scale Plate Pact, and Yaki can claim sectors through stations with an Administration Centre or another qualifying claim module. X4’s normal ownership rules still apply. If multiple factions have qualifying claims, construction alone does not hand the sector to a new owner.

**Territorial recovery.** Every 30 game minutes, an active, claim-capable NPC faction with an operational station and no owned or contested sector can attempt one recovery project. This includes the five factions above and the Xenon. The faction first looks for a viable unowned sector where it already has a station. It can add an Administration Centre to a suitable idle station or queue a new outpost. If there is no viable sector with one of its stations, it can look for an empty sector one active gate or superhighway away from its operations. Construction still requires delivered wares.

**Scale Plate Pact diplomacy.** The pack unlocks the Pact’s faction reputation so it can change from its current value, unless Dynamic Universe has locked it as a vassal. The Pact can take part in diplomatic incidents and send a diplomat under the game’s usual rules. Recruiting its diplomat still requires a working embassy and friendly standing.

**Pirate relations.** The pack changes the affected hostile defaults among Duke’s Buccaneers, the Yaki, the Scale Plate Pact, Fallen Families, and Vigour Syndicate to neutral. It preserves the existing friendship between the Pact and Fallen Families. Vigour Syndicate is included when Tides of Avarice is active. In an existing save, the one-time update applies only to the affected pairs still at their original hostile defaults in both directions, subject to diplomacy locks.

### Dynamic Universe compatibility

The core extension excludes Unclaimed from both sides of vassalage. Sector transfers involving Unclaimed skip conquest surrender rolls, and Unclaimed cannot inherit vassals. When you load an existing save, the extension removes any vassal record involving Unclaimed, clears the affected vassal's diplomacy lock, and restores its police authority. Valid vassal relationships and asset ownership are preserved. This protection also works with both optional add-ons disabled.

With vassalage enabled, a sector that passes directly from an overlord to its vassal grants **15 happiness**, **25** if the vassal has a claim station in the sector, or **35** if the sector contains its headquarters. The highest applicable bonus is used, up to 100 happiness. The logbook records the gain when you grant a sector. This works with either conquest surrender system.

New vassals default to **3% tribute**, which has no direct effect on happiness. When you first load an existing save, a global default of 5% changes to 3%. Other global defaults and the rates already assigned to individual vassals are preserved. You can still change **Default Tribute %** in Galactic Politics.

### Optional add-ons

Each add-on has its own extension toggle. Their requirements differ; install only those you want.

#### Dynamic Universe preset

The extension appears in-game as **Faction Expansion Pack: Dynamic Universe Preset** and defaults to off. Enable it if you want new games to start with Dynamic War, Dynamic News, Galactic Politics, notifications, and logbook entries enabled. The preset limits news to known factions and defaults debug output to off. You can still change those settings through Dynamic Universe’s mod menu. Install [Dynamic Universe](https://github.com/IllustrisJack/dynamic-universe) separately to use the preset. The preset works independently of VRO.

#### Dynamic Universe: Battle Surrender

With Galactic Politics enabled, losing a defense platform, HQ, wharf, shipyard, or L/XL warship can trigger a surrender roll. An eligible attacker at war with the defender gets credit for the kill. The defender must still own territory. The roll uses Dynamic Universe’s **Conquest Vassalize Chance**, remaining territory, and the tracked war score when available. There is a five-minute cooldown per defending faction.

While Battle Surrender is active, these losses trigger conquest surrender rolls in place of sector ownership changes. The extension requires Dynamic Universe 1.04 or later and works independently of the optional preset. It is enabled by default when installed.

#### Faction Home Shipyards

Hatikvah’s Choice I, Savage Spur I, and Hewa’s Twin IV: The Cove gain access to local S/M, L, and XL fabrication for Hatikvah, Yaki, and the Scale Plate Pact, respectively. The extension first tries to expand the faction’s operational headquarters in its home sector. It preserves the existing plan, queues the missing modules through X4’s build storage, and waits for real construction wares. A fixed or cramped headquarters, or a missing headquarters, can instead receive a separate operational shipworks in that sector. If the home sector already has enough capacity across existing yards, the extension avoids adding another standalone station.

Standalone fallback yards use complete station designs: an Argon wharf-based layout for Hatikvah, a Teladi wharf-based layout for Scale Plate, and the player-created Duke’s Haven design for the Yaki. The Argon and Teladi layouts add L and XL fabrication bays. On loading an existing save, the add-on identifies the old four- or five-module standalone yards in those home sectors and replaces their station plans while keeping the station itself. A prior Scale Plate claim module is retained. Existing station orders remain attached in the isolated Yaki test; the other migrations still need in-game verification. Construction materials for ships must still be delivered.

In The Cove, an eligible ownerless sector can receive a Pact claim module through the same process. Existing foreign claims and ownership remain under X4’s normal rules. Off-sector yards continue to offer production capacity.

Scale Plate job ships use shipyard construction for initial population and replacements. The deep-space scavenger encounter job is disabled. The job patch includes additions from VRO, Ship Variation Expansion, and Skull and Bones when those extensions load before it. The home shipyard setup works without those ship packs and does not grant extra hulls. Use script logging to see which sites queued an HQ expansion and which used a standalone yard.

#### Dynamic Universe Native Garrisons

The initial vassal garrison and its replacements use X4’s native **Defend Area** subgoal. The overlord can assign eligible existing ships and request other ships through the native shipyard queue. Shortages of suitable ships, building slots or supplies can leave the garrison understrength. Support is reviewed every five game minutes for vassal-owned sectors, beginning with the headquarters sector when it qualifies. The add-on uses Dynamic Universe’s garrison on/off switch and sector limit. The reinforcement switch controls repeat support windows. The native goal manages ships within each window.

The two replaced Dynamic Universe calls target version 1.04. Existing garrison ships remain in the campaign. Rebellion aid, embassy defense and expeditions have separate Dynamic Universe call sites. Faction budgets are unaffected.

#### Closed Loop Faction Equipment

Adds Closed Loop recipes to 250 faction engines, shields, turrets, and weapons with matching Argon or common equipment recipes in X4 9.00 and VRO 5.02. It copies the counterpart’s recipe and leaves existing Closed Loop recipes and unmatched equipment unchanged, including unique high-powered weapons. The add-on affects orders built using Closed Loop, including NPC orders. Blueprints and production facilities are still required.

This add-on requires VRO 5.02, Tides of Avarice, Split Vendetta, Cradle of Humanity, Kingdom End, and Timelines. It has been checked against the installed data but not yet tested in a running game. See its `recipe-mapping.txt` for the equipment included.

### Court of Curbs after the Split plot

After either Free Families Conflict ending, the Court can be selected as a vassal through Dynamic Universe’s conquest, war exhaustion, random vassalization, and broker paths, and through the optional Battle Surrender add-on. Normal eligibility checks, ignored-faction settings, and X4’s faction-pair diplomacy exclusions still apply. The Court stays excluded from unrelated Dynamic War events. This change has been checked against Dynamic Universe 1.04 and has not been tested in game.

## Requirements and installation

1. Use X4: Foundations **9.00** with **Split Vendetta** and **Cradle of Humanity**. Tides of Avarice is optional. More Faction Sector Claims requires no other mods.
2. With X4 closed, extract `compubacter_more_faction_sector_claims` from the pack ZIP into `X4 Foundations/extensions`. Extract the compubacter_sca_shipbuilding folder for **Faction Home Shipyards** and build-only Scale Plate replacements. The folder ID retains compatibility with 1.2.0. Install Dynamic Universe separately to use **Dynamic Universe Native Garrisons** or either of the existing Dynamic Universe add-ons. Extract `compubacter_vro_politics_defaults` for the preset or `compubacter_du_battle_surrender` for battle-based surrender. For Closed Loop Faction Equipment, extract `compubacter_closed_loop_equipment` and install the DLC and VRO requirements listed above. Keep one copy of each extension.
3. Start X4 and set the toggles independently in **Extensions**. Existing profiles may remember earlier toggle settings.

## Compatibility and troubleshooting

- Mods that replace the same faction tags may need a compatibility patch. Making more factions eligible to claim territory can also change which factions are considered by Dynamic Universe’s Galactic Politics system.
- Recycle Ships and Stations can handle station sales separately. Its supported buyers and reputation rules still determine which stations you can sell to a faction.
- For recovery diagnostics, launch X4 with `-scriptlogfiles`. The most recent review is written to `logs/faction-sector-claims/latest-review.log` in your X4 profile.
- The XML was checked against X4 9.00. Recovery construction, station transfers, and the combined Dynamic Universe setup have yet to be verified in a campaign. The Battle Surrender patch targets were checked against Dynamic Universe 1.04. Newly spawned assets can take up to 45 seconds to enter tracking. Native garrison dispatch, home HQ expansion and subsequent shipyard production still need a campaign check. The game’s script logging option enables the garrison and shipbuilding traces under logs/faction-expansion.

## Credits and disclosure

Pack by **Compubacter**. Dynamic Universe is maintained by **IllustrisJack** and builds on **DeadAir’s** original work. Codex assisted with pack preparation and this documentation.
