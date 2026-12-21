More Faction Sector Claims 1.5.3

Lets Alliance of the Word, Fallen Families, Ministry of Finance,
Scale Plate Pact, and Yaki claim sectors through stations with an
Administration Centre or another qualifying claim module.

Requirements and installation
This is a standalone extension for X4: Foundations 9.00 with Split Vendetta
and Cradle of Humanity. Dynamic Universe is optional. When installed,
the extension prevents Unclaimed from becoming a vassal or overlord
and clears such records when an existing save is loaded.
When an overlord transfers a sector to a direct vassal, the vassal
gains 15 happiness, 25 if it has a claim station there, or 35 if the
sector contains its headquarters.
New vassals default to 3% tribute, which is neutral for happiness.
On first load, an existing 5% global default changes to 3%.
Individual vassal tribute rates are preserved.
With X4 closed, extract compubacter_more_faction_sector_claims into your
X4 Foundations/extensions folder. Replace the previous version if already
installed. If you have the earlier local Yaki Sector Claims extension,
disable it before using this one.

Sector ownership
Any qualifying station that the faction owns can contribute a claim.
A transfer of sector ownership requires the recipient to hold the only
qualifying claim. This extension changes faction eligibility. Station
sales, when used, are handled by a separate extension.

Territorial recovery
Every 30 minutes of game time, active claim-capable NPC factions with
an operational station and no owned or contested sector can attempt
one recovery project. This includes all five factions enabled by this
extension and the Xenon.

The faction first checks for a viable ownerless, uncontested sector with
one of its own stations. If an idle, adaptable station can fit an
Administration Centre, it queues the upgrade on its existing plan.
Otherwise, it can queue an outpost in that sector. If no such sector is
available, it considers empty sectors one active gate or superhighway
link from its operational stations. The Xenon use a native Xenon Defence
Platform for both locations.

Construction still needs delivered wares and follows the faction's build
rules. The game awards ownership once the project provides the only
qualifying claim. Headquarters designation plays no part in the project.

Scale Plate Pact diplomacy
On a new game or save load, the pact's relations are unlocked at the
faction level, which allows reputation to change from its current value.
The pact can send an embassy diplomat and take part in diplomatic
incidents under the normal game rules. Recruiting a diplomat still
requires a working embassy and friendly standing.

Pirate relations
Duke's Buccaneers, the Yaki, the Scale Plate Pact, Fallen Families, and
Vigour Syndicate start at peace with one another. Hostile defaults become
neutral and the friendly Scale Plate Pact–Fallen Families relationship is
preserved. Vigour Syndicate is included when Tides of Avarice is active.
On an existing save, one-time updates neutralise only pairs still at their
former hostile default in both directions, subject to diplomacy locks.
Diplomacy can change these relations afterward.

Optional recovery log
Launch X4 with -scriptlogfiles to write the most recent recovery review to
logs/faction-sector-claims/latest-review.log in the active X4 profile.
The file is overwritten each review. For each eligible landless faction it
reports the outcome, candidate counts, attempted plot and build failures,
the last site tried, and the first rule that rejected each inspected sector.
Missing route destinations and failed construction requests are also listed. The previous version's diagnostic table is removed
at the next review. Saves store active recovery projects for duplicate
protection.

Optional compatibility with Recycle Ships and Stations 1.1
The two extensions can be installed together. More Faction Sector Claims
changes claim eligibility and Recycle Ships and Stations handles the sale.
The buyer list and reputation filter still apply. Yaki, Ministry of
Finance, and Scale Plate Pact are already supported buyers. To offer
stations to Alliance of the Word and Fallen Families, add
@faction.alliance and @faction.fallensplit to the $factionsToSupport list
in Recycle Ships and Stations' md/recycleshipsandstationsconfiguration.xml.

Compatibility notes
All five faction selectors and the Mission Director XML were checked
against X4 9.00. In-game recovery construction and station transfers
have yet to be tested.
Extensions that replace the same faction tags may need a compatibility
patch. The claimspace tag can also affect behavior under faction AI mods.
