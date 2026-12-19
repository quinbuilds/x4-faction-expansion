# X4 Faction Expansion Pack

Give five more factions a way to claim territory, let landless factions try to rebuild, and open diplomacy with the Scale Plate Pact in X4: Foundations 9.00. The pack contains two extensions, each with its own toggle in X4’s Extensions menu.

## More Faction Sector Claims

**Sector claims.** Alliance of the Word, Fallen Families, Ministry of Finance, Scale Plate Pact, and Yaki can claim sectors through stations with an Administration Centre or another qualifying claim module. X4’s normal ownership rules still apply. If multiple factions have qualifying claims, construction alone does not hand the sector to a new owner.

**Territorial recovery.** Every 30 game minutes, an active, claim-capable NPC faction with an operational station and no owned or contested sector can attempt one recovery project. This includes the five factions above and the Xenon. The faction first looks for a viable unowned sector where it already has a station. It can add an Administration Centre to a suitable idle station or queue a new outpost. If there is no viable sector with one of its stations, it can look for an empty sector one active gate or superhighway away from its operations. Construction still requires delivered wares.

**Scale Plate Pact diplomacy.** The pack unlocks the Pact’s faction reputation so it can change from its current value. The Pact can take part in diplomatic incidents and send a diplomat under the game’s usual rules. Recruiting its diplomat still requires a working embassy and friendly standing.

**Pirate relations.** The pack changes the affected hostile defaults among Duke’s Buccaneers, the Yaki, the Scale Plate Pact, Fallen Families, and Vigour Syndicate to neutral. It preserves the existing friendship between the Pact and Fallen Families. Vigour Syndicate is included when Tides of Avarice is active. In an existing save, the one-time update applies only to the affected pairs still at their original hostile defaults in both directions, subject to diplomacy locks.

## Optional Dynamic Universe preset

The extension appears in-game as **VRO Politics Pack Defaults** and defaults to off. Enable it if you want new games to start with Dynamic War, Dynamic News, Galactic Politics, notifications, and logbook entries enabled. The preset limits news to known factions and defaults debug output to off. You can still change those settings through Dynamic Universe’s mod menu. Install [Dynamic Universe](https://github.com/IllustrisJack/dynamic-universe) separately to use the preset. The preset works independently of VRO.

## Requirements and installation

1. Use X4: Foundations **9.00** with **Split Vendetta** and **Cradle of Humanity**. Tides of Avarice is optional. More Faction Sector Claims requires no other mods.
2. With X4 closed, extract `compubacter_more_faction_sector_claims` from the pack ZIP into `X4 Foundations/extensions`. Extract `compubacter_vro_politics_defaults` as well if you want the Dynamic Universe preset. Keep one copy of each extension.
3. Start X4 and set the two toggles independently in **Extensions**. Profiles that already used either extension may remember a previous toggle setting.

## Compatibility and troubleshooting

- Mods that replace the same faction tags may need a compatibility patch. Making more factions eligible to claim territory can also change which factions are considered by Dynamic Universe’s Galactic Politics system.
- Recycle Ships and Stations can handle station sales separately. Its supported buyers and reputation rules still determine which stations you can sell to a faction.
- For recovery diagnostics, launch X4 with `-scriptlogfiles`. The most recent review is written to `logs/faction-sector-claims/latest-review.log` in your X4 profile.
- The XML was checked against X4 9.00. Recovery construction, station transfers, and the combined Dynamic Universe setup have yet to be verified in a campaign.

## Credits and disclosure

Pack by **Compubacter**. Dynamic Universe is maintained by **IllustrisJack** and builds on **DeadAir’s** original work. Codex assisted with pack preparation and this documentation.
