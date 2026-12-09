This page will record the latest updates to the framework, and what said updates contain. If I'm presently working on a major update, that update will appear on the top of the list, and will expand based on what the update is almost guaranteed to contain. To make it a bit easier to read, each major update will also start a new section on this list. 

---

- Eventually, 2026ish
  - [Crit Damage Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Crit-Damage-Genes) : Allows for more randomness in damage the carrier does with their melee and/or ranged attacks
  - [Enabled Work Tags](https://github.com/KonradHeinser/EBSGFramework/wiki/Enabled-Work-Tag) : Forces work types to be enabled when attached to genes
  - added noSlotMessage and excludedMessage to [CompProperties_UseEffectHediffModule](https://github.com/KonradHeinser/EBSGFramework/wiki/Modular-Hediffs) for those who want to give a more specific message than No valid slots available
  - severity in [Hediff Adder Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-Adder) can now choose to use a range instead of being limited to only a singular value. This will have no impact on existing genes

- November 30, 2026
  - Fixed [Ingestible Dependency Gene](https://github.com/KonradHeinser/EBSGFramework/wiki/Ingestible-Dependency-Genes) hediffs not being satisfied by pawns which are in weirder situations that shouldn't require satisfying the need (i.e. Outposts from VE Outposts)
  - Added displayAvailability to [Modular Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Modular-Hediffs)

- November 29, 2026
  - Fixed [Ingestible Dependency Gene](https://github.com/KonradHeinser/EBSGFramework/wiki/Ingestible-Dependency-Genes) hediffs not being properly added when the gene has a minimum age and the pawn grows up to reach that age
  - Uploaded the previously mentioned updates to the 1.6 version as well. I wanted to avoid it since it could have unexpected effects, but some of the fixes involve some rare but potenially game breaking effects

- November 28, 2026
  - Fixed [Pawn Crates](https://github.com/KonradHeinser/EBSGFramework/wiki/Pawn-Crate) not suspending the pawn when spawned

- November 27, 2026
  - Added hediffsToRemove to [Hediff Adders](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-Adder) to handle cases where a hediff that the gene adds new hediffs themselves, and those hediffs also need cleaned up post-remove
  - hediffsOnFail added to [successChance](https://github.com/KonradHeinser/EBSGFramework/wiki/Success-Chance)
  - targetHasParts added to [Ability Validator](https://github.com/KonradHeinser/EBSGFramework/wiki/Ability-Validator) so you can check things like the number of arms a target has, or if they have an ArtificialBrain
  - Fixed a bug introduced in one of the 1.7 updates that caused pawns launched through [Fly to Map Tile](https://github.com/KonradHeinser/EBSGFramework/wiki/Fly-to-Map-Tile) from a caravan to throw errors and vanish forever
  - Fixed successChance not displaying the chance when using [Give Multiple Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Multiple-Hediffs) 

- November 12, 2026
  - Added requiredResearchProjects to the [Ability Validator](https://github.com/KonradHeinser/EBSGFramework/wiki/Ability-Validator). Credit to [Pahanda](https://github.com/Pahanda) for most of the code
  - Fixed [Multiple Lives](https://github.com/KonradHeinser/EBSGFramework/wiki/Multiple-Lives) throwing errors on pawns with no faction

- October 30, 2026 : Compatibility Continues Consequentially
  - Updated to 1.7. This does not involve any destructive code changes like there was for 1.5 > 1.6 to avoid breaking the compatibility between 1.6 and 1.7. All updates from this point forward (including the two listed below), are for 1.7 only
  - Expanded [EBSG Fur](https://github.com/KonradHeinser/EBSGFramework/wiki/EBSG-Fur) to be able to handle alternate colors
  - targetAsleepOrDowned has been added to the [Ability Validator](https://github.com/KonradHeinser/EBSGFramework/wiki/Ability-Validator)

---

- October 11, 2026
  - Fixed [Modular Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Modular-Hediffs) taking all implants from a stack instead of just one
    - Credit to [vladislemon](https://github.com/vladislemon) for finding and assisting with correcting the bug
  - Fixed the [Spawn Baby comp](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Baby) sending a miscarriage thought when a valid plant is cut, and changed the destroyed check to a stack count check
  - Tweaked the code for [IDG](https://github.com/KonradHeinser/EBSGFramework/wiki/Ingestible-Dependency-Genes) and [DRG](https://github.com/KonradHeinser/EBSGFramework/wiki/Dynamic-Resource-Genes) to make mods like [Capture Expansion](https://steamcommunity.com/sharedfiles/filedetails/?id=3787736781) less likely to confuse the delivery code

- September 30, 2026
  - Added successChance to [Give Multiple Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Multiple-Hediffs) on both a global and individual level
  - Tweaked the [IDG](https://github.com/KonradHeinser/EBSGFramework/wiki/Ingestible-Dependency-Genes) code to have it double check some stuff before it tries to take items from another pawn's inventory

- September 27, 2026
  - [Pawn Crate](https://github.com/KonradHeinser/EBSGFramework/wiki/Pawn-Crate) : A thing class that spawns a pawn when opened or destroyed with the same faction as the destroyer/opener
  - Added changeFactor to [Stop Mental Break (No Psychic)](https://github.com/KonradHeinser/EBSGFramework/wiki/Stop-Mental-Break-(No-Psychic)), which allows for setting a StatDef to alter the success chance
  - Changed the backup pawn kind for [Spawn Humanlike (Ability)](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Humanlike-(Ability)) and [Spawn Humanlike](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Humanlike) has changed to EBSG_BlankColonist, a variation of the colonist PawnKindDef that has 0 techHediffsChance, chemicalAddictionChance, and apparelMoney

- September 15, 2026
  - [Severity by Season](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Season) : A [Severity Setter](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediffs#severity-setters) that sets the hediff's severity based on the season and optionally the day of the quadrum as well
  - Fixed issue in [Regenerating Things](https://github.com/KonradHeinser/EBSGFramework/wiki/Regenerating-Things) where items at full hit points couldn't lose hit points due to negative regeneration
  - Fixed white line issue caused on damaged walls due to EBSG_FlightPod using the Things/Mote/SparkFlash and Graphic_Single for its texture. I don't know why it was causing an issue, but it somehow was
  - Gave [Reloadable Abilities](https://github.com/KonradHeinser/EBSGFramework/wiki/Reloadable-Abilities) chargesPerUse to give a way to have each activation require more ammunition than a single stack allows for 

- September 12, 2026
  - [Alter Item](https://github.com/KonradHeinser/EBSGFramework/wiki/Alter-Item) : An ability comp that changes various properties of most things, like their hp, biocoding, quality, or stuffing
  - [Start on Cooldown](https://github.com/KonradHeinser/EBSGFramework/wiki/Start-on-Cooldown) : An ability comp that causes the ability to start without charges and on cooldown. Charges refers to normal ability charges, not the [Reloadable Ability](https://github.com/KonradHeinser/EBSGFramework/wiki/Reloadable-Abilities) charges
  - Added casterAgeRange, invertCasterAgeRange, targetAgeRange, and invertTargetAgeRange to the [Ability Validator](https://github.com/KonradHeinser/EBSGFramework/wiki/Ability-Validator)
  - Fixed [EBSG Body](https://github.com/KonradHeinser/EBSGFramework/wiki/EBSG-Body) age graphics for attachments not defaulting to graphic for children when child specific nodes aren't used
  - Stopped children from spawning from [Spawn Baby](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Baby) when the plant is cut before 100% growth

- September 6, 2026
  - [Change Gender](https://github.com/KonradHeinser/EBSGFramework/wiki/Change-Gender) : An ability comp that changes the gender of the caster and/or target
    - Also fixed an issue where all gender changing things in this framework were getting confused by the Body_Standard gene
  - [Disliked in Faction](https://github.com/KonradHeinser/EBSGFramework/wiki/Disliked-in-Faction) : A thought worker class that becomes active when the pawn is disliked by spawned pawns on the same map in the same faction
  - [Duplicate Pawn](https://github.com/KonradHeinser/EBSGFramework/wiki/Duplicate-Pawn) : An ability comp that duplicates a pawn
  - [Random Opinion](https://github.com/KonradHeinser/EBSGFramework/wiki/Random-Opinion) : A memory thought class that adds a random number from the specified range to the base opinion of the thought, or sets the opinion if no base opinion is set
  - [Random Periodic Interaction](https://github.com/KonradHeinser/EBSGFramework/wiki/Random-Periodic-Interaction) : A gene class that causes the pawn to periodically interact and/or give thoughts to nearby pawns in the same faction
  - Added Add, Subtract, and skills to [successChance](https://github.com/KonradHeinser/EBSGFramework/wiki/Success-Chance)
  - Fixed bug where harvestable plants using the [Spawn Baby comp](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Baby) wouldn't spawn babies when harvested, and some fully grown plants wouldn't register as fully grown
    - Also fixed some bugs in the [Spawn Baby comp](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Baby) the caused it to not inherit genes and/or xenotypes properly sometimes
  - Increased the flexibility of [Severity by Mental State](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Mental-State) by allowing it to ignore defaults, made it easier to specificy that certain mental states cause will no effect, and allowed it to increment severity in specific situations instead of only replacing

- August 31, 2026
  - Tweaked the ingestible decision code used by [Ingestible Dependency Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Ingestible-Dependency-Genes) to avoid hated foods when possible, and made it obey food policy forbidding

- August 30, 2026
  - Convinced [Ingestible Dependency Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Ingestible-Dependency-Genes) to stop getting confused when all their options are forbidden

- August 22, 2026
  - [Memory on Kill](https://github.com/KonradHeinser/EBSGFramework/wiki/Memory-on-Kill) : A hediff comp that causes a memory when the pawn kills something, with options to give certain memories based on what was killed
  - [Severity by Colony Wealth](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Colony-Wealth) : A [Severity Setter](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediffs#severity-setters) that sets the hediff's severity based on the wealth of the colony
  - [Severity by Equipped](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Equipped) : A [Severity Setter](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediffs#severity-setters) that sets the hediff's severity based on worn apparel or held weapon
  - Added more ways for [Evolving Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Evolving-Genes) to mess with genes, including adding/removing searched for genes and completely changing the pawn's xenotype
  - initialCharges has been added to [Reloadable Abilities](https://github.com/KonradHeinser/EBSGFramework/wiki/Reloadable-Abilities), with the default still giving the same number of charges as maxCharges
    - Also fixed a bug where reloadable abilities weren't reloadable if the ability was temporary
  - ThingCategories can now be used for [Add Things to Inventory](https://github.com/KonradHeinser/EBSGFramework/wiki/Add-Things-to-Inventory) and [Create Items (Hediff)](https://github.com/KonradHeinser/EBSGFramework/wiki/Create-Items-(Hediff))
    - Also added targetQuality and casterQuality to [Add Things to Inventory](https://github.com/KonradHeinser/EBSGFramework/wiki/Add-Things-to-Inventory)
  - Fixing the typo in the class name of the [hediff](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-Conditional-Stat-Affecter) and [gene](https://github.com/KonradHeinser/EBSGFramework/wiki/Gene-Conditional-Stat-Affecter) conditional stat affecters (they are spelled affector instead of affecter because typos are fun). Both spellings will be allowed until 1.7 rolls around. This change is also noted on the [Destructive Changes Page](https://github.com/KonradHeinser/EBSGFramework/wiki/Destructive-Changes)

- July 22, 2026
  - Fixed some on kill effects like [Hediff on Kill](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-on-Kill) not recognizing drones as a type of mechanoid
  - Shield Hediffs now has an option of what color to give the bar (coded by Merryck)
  - Tweaked my CanHitTargetFrom patch so Isekai Creature's patch will hopefully stop breaking it. This patch is used by [Turret Roof Blocked](https://github.com/KonradHeinser/EBSGFramework/wiki/Turret-Roof-Blocked) and [Shield Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Shield-Hediff)

- July 4, 2026
  - Tweaked the [Orbital Strike](https://github.com/KonradHeinser/EBSGFramework/wiki/Orbital-Strike) to change when it calculates the first bomb location to hopefully make it a little more accurate, and also fixed the warmup ticks being ignored

- July 2, 2026
  - Added traits to the [Ability Validator](https://github.com/KonradHeinser/EBSGFramework/wiki/Ability-Validator)
  - Fixed bug in [Additional Lovin' Results](https://github.com/KonradHeinser/EBSGFramework/wiki/Additional-Lovin'-Results) that caused partnerMemory to remove the basic lovin thought when it shouldn't
  - Updated [Limited Charges](https://github.com/KonradHeinser/EBSGFramework/wiki/Limited-Charges) code to work with [Reloadable Abilities](https://github.com/KonradHeinser/EBSGFramework/wiki/Reloadable-Abilities) to make it possible for equipment to give reloadable abilities that way
    - Related to that, added showAmmo and hideCharges to [Limited Charges](https://github.com/KonradHeinser/EBSGFramework/wiki/Limited-Charges) to allow for changing what information the equipment reports
    - Still Slightly related, added hideWhenEmpty to [Reloadable Abilities](https://github.com/KonradHeinser/EBSGFramework/wiki/Reloadable-Abilities)

- June 20, 2026
  - Fixed the logic behind some C# utility stuff this mod contains that was making them have the reverse effect of what was intended

- June 17, 2026
  - Set showIfUndefined to False for stats in this mod 

- June 2, 2026
  - Fixed bug in [Modular Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Modular-Hediffs) that was causing errors when added to a pawn via initial hediffs
  - Improved code for [Give Hediffs to Non-Allies in Range](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Hediffs-to-Non%E2%80%90Allies) to be able to assign a target if it's a HediffWithTarget and recognize the carrier if the hediff placed on non-allies has [Spawn Humanlike](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Humanlike) or [Spawn Pawn Kind on Removal](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Pawn-Kind-on-Removal)

- May 29, 2026
  - Fixed bug in [Shield Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Shield-Hediff) that was causing their gizmo to panic

- May 28, 2026
  - [Change Traits](https://github.com/KonradHeinser/EBSGFramework/wiki/Change-Traits) : An ability comp that changes the target's and/or the caster's traits
  - Fixed rare issue where certain Harmony patches wouldn't work if other mods did certain things before the game loads completely
  - Made various performance improvements, the most notable of which being the bill tab when using [Nice Bill Tab](https://steamcommunity.com/sharedfiles/filedetails/?id=3520130671)

- May 26, 2026
  - [Remove on Damage Taken](https://github.com/KonradHeinser/EBSGFramework/wiki/Remove-on-Damage-Taken) : A hediff comp that removes the hediff in the event that the pawn takes damage, with options for how much damage must be dealt and what defs are valid/ignored
  - Fixed issue where a couple of the settings this mod had were defaulting to active

- May 24, 2026
  - [Hediffs While Drafted](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediffs-While-Drafted) : A hediff comp that will apply other hediffs based on whether or not the pawn is drafted
  - Added excludeNonPawnsAndNonBuildings to [Explosions](https://github.com/KonradHeinser/EBSGFramework/wiki/Explosion)
  - Fixed issue where [Burst Attacks](https://github.com/KonradHeinser/EBSGFramework/wiki/Burst-Attacks) wouldn't center on the pawn when other variables are in play

- May 11, 2026
  - [Severity by Map](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Map) : A severity setter that sets the severity based on whether the pawn is on a map or not, with some options for setting specific severities when they are in an ambush/camp, in a pocket map, or in a player map

- May 8, 2026
  - [Remove on Faction Change](https://github.com/KonradHeinser/EBSGFramework/wiki/Remove-on-Faction-Change) : Hediff comp that removes the hediff if the pawn's faction changes. Mostly intended to hand situations where hediffs are supposed to be on hostile pawns, and you want to make sure that player pawns don't have the same effect
  - [Severity When Downed](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-When-Downed) : A severity setter that changes the severity when the pawn is downed, with an option for also having a specific severity when they are not

- May 3, 2026
  - Added CanCast check to [Reloadable Abilities](https://github.com/KonradHeinser/EBSGFramework/wiki/Reloadable-Abilities) to ensure nothing can cause accidental casting when charges are out

- May 2, 2026
  - Fixed bug where certain hediff adding things (i.e. [Give Multiple Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Multiple-Hediffs)) would cause double severity to be applied because the hediff was accidentally added twice

- April 29, 2026
  - Added hideGizmo to [Remove Things From Inventory](https://github.com/KonradHeinser/EBSGFramework/wiki/Remove-Things-From-Inventory) so the gizmo can be hidden if the caster does not have the things in their inventory
  - Fixed bug in [Abilities From Other Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Abilities-From-Other-Genes) that caused added abilities to not be properly removed
  - Fixed bug in [Multiple Lives](https://github.com/KonradHeinser/EBSGFramework/wiki/Multiple-Lives) where a pawn with multiple sources of lives would burn through them twice as quickly
  - Fixed bug in [Severity by Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Genes) that was causing effects to not be properly added if gene or anyOfGene were missing

- April 12th, 2026
  - Fixed issue with [Need Stats](https://github.com/KonradHeinser/EBSGFramework/wiki/Pawn-Stats#need-stats) that was causing out/indoor needs to not get affected by the stats properly and also fixed compatibility issue with bar overflow

- April 9th, 2026
  - Tweaked the [Ingestible Dependency Gene](https://github.com/KonradHeinser/EBSGFramework/wiki/Ingestible-Dependency-Genes) code some to allow both chemicals and things to be specified at the same time, and to get rid of a weird bug that occassionally caused ingredients to not be checked in certain situations by validThings

- April 8th, 2026
  - Ejectable [Sleep Caskets](https://github.com/KonradHeinser/EBSGFramework/wiki/Sleep-Caskets) now check the internal item's faction it the casket's faction isn't player so containers without factions don't need claimed to eject properly. Also added ejectLabel, ejectDescription, and ejectIcon to allow for changing its gizmo

- April 6th, 2026
  - [Remove When Damaged](https://github.com/KonradHeinser/EBSGFramework/wiki/Remove-When-Damaged) : Hediff comp that removes the hediff when the pawn is damaged. Has options for restricting what kind of damage qualifies and how much must be taken before the hediff is removed
  - Added interval, duration, and successChance to [Give Hediffs to Non-Allies](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Hediffs-to-Non%E2%80%90Allies)
  - Added successChance to [Spawn Humanlike](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Humanlike), [Burst Attacks](https://github.com/KonradHeinser/EBSGFramework/wiki/Burst-Attacks), and [Blast Attacks](https://github.com/KonradHeinser/EBSGFramework/wiki/Blast-Attacks)
  - Changed the default cooldownTicks of [Severity Change When Hit](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-Change-When-Hit) from 0 to 10 to minimize some potential risks
  - Stopped outgoing and incoming damage stats from getting confused when the target is a mineable thing

- March 7, 2026
  - Stopped [Shield Hediff](https://github.com/KonradHeinser/EBSGFramework/wiki/Shield-Hediff) from getting confused when a shield hediff using VEF's shield code is also being used
  - Added some error warnings to a few comps so they will properly warn modders when a required field is missing. At the moment, it's mostly just severity setters that got more warnings, but other comps may end up gaining some new warnings in the future as well

- February 24, 2026
  - Stopping the [Resource Packs for DRG](https://github.com/KonradHeinser/EBSGFramework/wiki/Resource-Packs) from panicking when something that doesn't have any genes consumes them

- February 18, 2026
  - Fixed typo in [Terrain Cost Override](https://github.com/KonradHeinser/EBSGFramework/wiki/Terrain-Cost-Override) that was causing errors on load

- February 14, 2026
  - Tweak [Equip Restrict](https://github.com/KonradHeinser/EBSGFramework/wiki/Equipment-Restricting) code to have some backup null checks

- February 1, 2026
  - Added target mental state stuff to [Ability Validator](https://github.com/KonradHeinser/EBSGFramework/wiki/Ability-Validator), namely targetMentalStates (list of MentalStateDefs) and targetMentalStateCheck (sets the list to Required (the default) and Forbidden)
  - Added some additional null checks to [Equip Restrict](https://github.com/KonradHeinser/EBSGFramework/wiki/Equipment-Restricting) just in case something weird is making checks

- January 9, 2026
  - Added missing null check to [Tiered Regeneration](https://github.com/KonradHeinser/EBSGFramework/wiki/Tiered-Regeneration)

- January 8, 2026
  - Stopped [Tiered Regeneration](https://github.com/KonradHeinser/EBSGFramework/wiki/Tiered-Regeneration) from trying to activate twice as fast as it should, and made it process heals properly

- January 7, 2026
  - Added traits to [Equip Restrict](https://github.com/KonradHeinser/EBSGFramework/wiki/Equipment-Restricting) and cleaned up its code
    - Also reworded some of its messages to be more concise
  - Removed forgotten testing logging in modular hediffs

- December 30, 2025
  - Fixed [Modular Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Modular-Hediffs) getting confused when it has multiple modules, especially when it's multiple of the same module

- December 29, 2025
  - Stopped the [Reloadable Abilities](https://github.com/KonradHeinser/EBSGFramework/wiki/Reloadable-Abilities) gizmo from panicking when there are no charges and no ammo set

- December 28, 2025
  - Fixed an issue where some comps would generate errors when exploding if the DamageDef used didn't have an explosion sound set
  - Fixed an issue where some of the [Various Explosion Hediff Comps](https://github.com/KonradHeinser/EBSGFramework/wiki/Various-Explosion-Hediff-Comps) would not stop exploding on certain buildings until it was destroyed

- December 25, 2025
  - Added chance and endOn to [Give Multiple Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Multiple-Hediffs) and [Hediffs on Removal](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediffs-on-Removal) 
  - Added [successChance](https://github.com/KonradHeinser/EBSGFramework/wiki/Success-Chance) to [Instant Death](https://github.com/KonradHeinser/EBSGFramework/wiki/Instant-Death)
  - Added [successChance](https://github.com/KonradHeinser/EBSGFramework/wiki/Success-Chance) to [Love the Caster](https://github.com/KonradHeinser/EBSGFramework/wiki/Love-the-Caster)
    - Also fixed it not properly assigning duration to the Disappears Comp when the comp isn't marked as psychic
  - Added hideChance to [successChance](https://github.com/KonradHeinser/EBSGFramework/wiki/Success-Chance) to allow for preventing the success chance from appearing when selecting a target
    - successChance messages can now use {0} for the caster's name, and {1} for the target's name

- December 20, 2025
  - [Severity by Need Level](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Need-Level) : Severity Setter that sets severity based on the current level of a need
  - Added addedHediffsOnRemove to [Remove at Severities](https://github.com/KonradHeinser/EBSGFramework/wiki/Remove-at-Severities) so it can add hediffs when it removes stuff
  - Made some more stat reference checks act a little more efficiently (or the exact same in cases where Rimworld doesn't cache the stat)

- December 3, 2025
  - Convinced [Launch Projectile Burst](https://github.com/KonradHeinser/EBSGFramework/wiki/Launch-Projectile-Burst) to shoot multiple projectiles properly

- December 2, 2025
  - Added missing null check to one of those performance improvements previously made

- December 1, 2025
  - [Severity by Gender](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Gender) : Hediff Severity Setter that sets the severity based on the gender of the pawn. This usually applies post add, but will check itself at least once a day to make sure that no surprises happened
  - Performance issue in one of my harmony patches was caught and corrected by phinner  
    - I went through some of my other code to apply similar updates elsewhere, though my changes probably won't do as much because it isn't for code that was quite as over-complicated as what phinner found

- November 21, 2025
  - [Dynamic Resource Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/The-Genes) is phasing out resourcePacksAllowed and checkIngestion because they are not needed anymore post code rework. No xml changes need to be done until 1.7. Added addTargetBar for overriding the resource packs check on the bar for any abilities that use the target for think trees but don't have resource packs, and added iconPath to override the texture used for the small icon. Also added humanlikeCorpseIngestionEffect so corpses can be differentiated slightly
    - Fixed bug where the target bar would never hide when resourcePacks was hidden. It was supposed to be hiding
    - Also fixed a bug where auto consume being toggled wasn't being saved properly

- November 16, 2025
  - [Toggle Hediff](https://github.com/KonradHeinser/EBSGFramework/wiki/Toggle-Hediff) : Ability comp that makes a hediff adds or removes the hediff from the target depending on if whether they have the hediff or not
  - [Spawn Humanlike (Ability)](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Humanlike-(Ability)) : Ability variation of the [hediff comp Spawn Humanlike](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Humanlike)
  - Complete rework of [Fly to Map Tile](https://github.com/KonradHeinser/EBSGFramework/wiki/Fly-to-Map-Tile) so it functions with destinations in orbit and similarly weird situations that may now pop up post-Odyssey
    - Also fixed the typo in noMapTravelWhileImmobilized, so on the off chance someone uses that please make sure you add that extra m in immobilized
    - While unlikely, this update may cause issues in saves where a pawn is in mid-flight due to using this ability comp. If this happens to you, [download this version of the framework](https://github.com/KonradHeinser/EBSGFramework/tree/c9d412f0d4f819a08321c6d12e16cfcc826ce995), let the pawn(s) land, and save. From that point forward, the save should be fine with continuing on the most recent version of the framework again
  - noGear added to [Spawn Humanlike](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Humanlike) to give an easier method for spawning pawns that have no gear, and relation override stuff was added for those who like gamblin'
  - Stopped [Instant Death](https://github.com/KonradHeinser/EBSGFramework/wiki/Instant-Death) from sending two funeral letters when deleteCorpse is True

- November 9, 2025
  - [Give Hediff to Killer](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Hediff-to-Killer) : Hediff Comp that can give a hediff to another pawn upon being killed
  - Added deleteOnFinalRevive to [Multiple Lives](https://github.com/KonradHeinser/EBSGFramework/wiki/Multiple-Lives)
  - Fixed [Ingestible Dependency Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Ingestible-Dependency-Genes) not being able to find nutrient paste dispensers consistently
  - Stopping [Hemogen Max Stats](https://github.com/KonradHeinser/EBSGFramework/wiki/Pawn-Stats#resource-stats) from refreshing the max daily to account for some mods applying their hemogen maximum through set max instead of initial max. This will unfortunately cause the stat to not always update properly due to how the hemogen gene works, but will stop other mods from having their max reset
    - Things that reset the hemogen maximum, like deathresting, will cause the current hemogen maximum update to reflect the stats, and situations where the pawn has the modifier before the max is calculated (i.e. a xenotype with a gene the gives max) will still work without issue

- November 8, 2025
  - Added layers to the [Ability Validator](https://github.com/KonradHeinser/EBSGFramework/wiki/Ability-Validator) for both the caster and the target
  - [Deal Damage](https://github.com/KonradHeinser/EBSGFramework/wiki/Deal-Damage) gained options for restricting parts injured by height and depth when bodyParts isn't used
  - Fixed [Long Distance Teleport](https://github.com/KonradHeinser/EBSGFramework/wiki/Long-Distance-Teleport) not being able to handle destinations in orbit
  - Improved the default label for [Layer Conditional Stat Affecter](https://github.com/KonradHeinser/EBSGFramework/wiki/Layer-Conditional-Stat-Affecter)
  - Removing the stuffing side of [Regenerating Things](https://github.com/KonradHeinser/EBSGFramework/wiki/Regenerating-Things) to minimize performance impact and because I didn't like the jankiness of the application. It will still be available as a way to make buildings and similar things repair themselves, it just won't be applied through stuffing anymore
  - The [Spawn Baby Thing Comp](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Baby) now checks for CompProperties_TemperatureRuinable, and handles stacks slightly better 

- October 23, 2025
  - Stopping [EBSG_OutgoingDamageFactor](https://github.com/KonradHeinser/EBSGFramework/wiki/Pawn-Stats#damage-stats) from multiplying itself more than once in certain situations

- October 11, 2025
  - [Resurrect No Side Effects](https://github.com/KonradHeinser/EBSGFramework/wiki/Resurrect-No-Side-Effects) : A variation of the vanilla CompProperties_Resurrect which allows you to resurrect pawns without applying sickness or the chancy side effects. As of time of writing, due to a bug in the vanilla resurrect code, pawns which are not rottable (i.e. mechanoids) can only be revived with a comp similar to the one this framework adds, as using the vanilla one will generate null reference errors

- October 7, 2025
  - [ThinkNode_ConditionalAbilityCastLastTickOrNever](https://github.com/KonradHeinser/EBSGFramework/wiki/Think-Tree-Stuff#think-node-conditionals) : A new node to add to ThinkTreeDefs that acts similar to ThinkNode_ConditionalAbilityCastLastTick, but if the ability has never been cast it returns True instead of False. The vanilla one is intended for chaining abilities together in the think tree, while this one is for abilities with charges or low cooldowns that shouldn't be spammed
  - Fixed a bug in [Spawn Humanlike](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Humanlike) where I wasn't passing the new pawn to the world when adding to a caravan, and I've added allowInCaravans and tickInCaravans (both defaulting to True) to make it possible to stop stuff from happening in caravans

- September 27, 2025 : Fixing old mistakes
  - XML BREAKING STUFF : [Murderous Need](https://github.com/KonradHeinser/EBSGFramework/wiki/Murderous-Need) is updating the fallPerDay stuff to be less insane by using the fall stuff in the NeedDef. If you're using fallPerDay inside the extension, move it to the main part of the def, otherwise add `<fallPerDay>0.0333</fallPerDay>` to the main part of NeedDef
  - [Propagation Events](https://github.com/KonradHeinser/EBSGFramework/wiki/Propagate-Event) are moving out of the recorder and into the extension. Your xml can be updated any time between the release of this update and 1.7 releasing
  - Reworked the [Murderous Need](https://github.com/KonradHeinser/EBSGFramework/wiki/Murderous-Need) code to inherit from [Generic Needs](https://github.com/KonradHeinser/EBSGFramework/wiki/Generic-Needs) so all of the things from Generic Needs is available in Murderous Needs without risk of things interacting weirdly and updating the code will be easier in the future
    - Related to the rework, [Generic Needs](https://github.com/KonradHeinser/EBSGFramework/wiki/Generic-Needs) gains ageRange to allow for restricting by age
    - [Murderous Need](https://github.com/KonradHeinser/EBSGFramework/wiki/Murderous-Need) also gains ageRange, and in 1.7 the min/max age for need nodes will be removed. Unrelated, Murderous need also gains targetParams, which will replace the current allowType toggles the extension uses so it's more flexible and easier to update in future Rimworld versions. Both of these changes can be implemented any point between the release of this and 1.7 without issue
  - Reworked the Skill Changing [Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Skill-Changing-Genes) and [Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Skill-Change-Hediff) code to be a bit more efficient. The xml side is untouched

---

- September 20, 2025
  - [Destroy Corpse](https://github.com/KonradHeinser/EBSGFramework/wiki/Destroy-Corpse) : Ability comp that destroys a corpse and has some options for making the destruction fancier and/or more useful for the player
  - [Murderous Needs](https://github.com/KonradHeinser/EBSGFramework/wiki/Murderous-Need) gained fallStat and the hediff stuff from [Generic Needs](https://github.com/KonradHeinser/EBSGFramework/wiki/Generic-Needs)
  - Reworked the code for [Instant Death](https://github.com/KonradHeinser/EBSGFramework/wiki/Instant-Death) a little bit. In theory this shouldn't have any actual impact for users since it was just simiplification

- September 19, 2025
  - [Deal Damage](https://github.com/KonradHeinser/EBSGFramework/wiki/Deal-Damage) : Simplistic ability comp that just deals damage
  - [Flip Gender Periodically](https://github.com/KonradHeinser/EBSGFramework/wiki/Flip-Gender-Periodically) : Hediff comp that causes gender to periodically flip between male and female
  - [Gender by Age Hediff](https://github.com/KonradHeinser/EBSGFramework/wiki/Gender-by-Age-Hediff) : Hediff version of [Gender by Age](https://github.com/KonradHeinser/EBSGFramework/wiki/Gender-by-Age-Genes)
  - [Dead pawns should explode](https://github.com/KonradHeinser/EBSGFramework/wiki/Various-Explosion-Hediff-Comps) properly now

- September 13, 2025
  - [Give Resource](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Resource) : DRG ability comp that offsets the resource levels of the target
  - Cleaned up the code of [Resource Using Abilities](https://github.com/KonradHeinser/EBSGFramework/wiki/Resource-Using-Abilities) some. I can't imagine it'll have any actual in-game impacts

- September 7, 2025
  - Fixed bug where low [Gestation Speed](https://github.com/KonradHeinser/EBSGFramework/wiki/Pawn-Stats#misc-stats) wasn't being recognized consistently

- September 3, 2025
  - [Give Multiple Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Multiple-Hediffs) and [Hediffs on Removal](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediffs-on-Removal) have the option to use a severity range instead of a singular value for their severity. If the value picked is at or below 0, then that hediff is usually skipped
  - [Create Other Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Create-Other-Hediffs) can now use ranges for the initial and per day severities. If the initial severity is zero or lower, the hediff is skipped. Severity per day checks a new severityCondition node which which has the options of None (the default which doesn't do any checks), Positive (severity must be above 0 to take effect, and Negative (must be below 0)
  - [Give Other Hediffs Periodically](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Other-Hediff-Periodically) also gained severityCondition and its severity can be a range
  - Fixed a bug where [Equip Restrict](https://github.com/KonradHeinser/EBSGFramework/wiki/Equipment-Restricting) checked the wrong list when checking requireOneOfGenesToEquip

- August 26, 2025
  - Expanded the failsafe set up for [the season conditional](https://github.com/KonradHeinser/EBSGFramework/wiki/Season-Conditional-Stat-Affecter) so it will hopefully be able to handle the weirder issues

- August 21, 2025
  - Stopped the [Weapon Trait Extension](https://github.com/KonradHeinser/EBSGFramework/wiki/Weapon-Trait-Extension) from randomly yelling when it can't find Odyssey or Royalty

- August 18, 2025
  - Fix bug where reduceDamagePostDestroy wouldn't properly reduce damage for [Shield Hediff](https://github.com/KonradHeinser/EBSGFramework/wiki/Shield-Hediff) and [Shield Equipment](https://github.com/KonradHeinser/EBSGFramework/wiki/Shield-Equipment)

- August 16, 2025
  - Simplified my permanent injury damage worker so any mod that alters how AddInjury functions (like Elite Bionics Framework) will also change how my worker functions to match. This worker is mostly used for [Remove/Damage Parts](https://github.com/KonradHeinser/EBSGFramework/wiki/Remove-or-Damage-Parts)

- August 15, 2025
  - [Thoughts on Down from Gene](https://github.com/KonradHeinser/EBSGFramework/wiki/Thoughts-on-Down-from-Gene) : This addition to the EBSG Extension makes it so a gene can cause pawns to experience additional memories when they are downed. Unlike a lot of the gene stuff in this framework, this does not require any special gene class

- August 9, 2025
  - [Remove Hediffs on Removal](https://github.com/KonradHeinser/EBSGFramework/wiki/Remove-Hediffs-on-Removal) : Hediff Comp that causes other hediffs to be removed when the parent is removed. Can be limited to specific body parts if needed
  - [Add or Append Hediff on Ingest](https://github.com/KonradHeinser/EBSGFramework/wiki/Add-or-Append-Hediff-on-Ingest) gained finalRange, a range of severities which the final hediff severity must be between. If the ingestion would not alter the severity, then the range gets ignored

- August 8, 2025
  - [Reloadable Abilities](https://github.com/KonradHeinser/EBSGFramework/wiki/Reloadable-Abilities) should stop throwing errors when the amount consumed is the exact amount needed to reload

- August 7, 2025
  - [Add or Append Hediff on Ingest](https://github.com/KonradHeinser/EBSGFramework/wiki/Add-or-Append-Hediff-on-Ingest) : Ingestion Outcome Doer that adds and/or alters the severity of the specified hediff. Unlike vanilla's IngestionOutcomeDoer_GiveHediff, this allows for negative severity change, and allows you to differentiate between initial and added severity
  - [Layer Conditional Stat Affecter](https://github.com/KonradHeinser/EBSGFramework/wiki/Layer-Conditional-Stat-Affecter) : Conditional stat affecter that is active based on the world map layer the pawn is on


- August 6, 2025
  - [Destroy Filth](https://github.com/KonradHeinser/EBSGFramework/wiki/Destroy-Filth) : Ability comp that destroys filth or decreases the thickness
  - [Destroy Items](https://github.com/KonradHeinser/EBSGFramework/wiki/Destroy-Items) : Ability comp that destroys items on or around the target based on the list given
  - [Severity per Interval by Terrain](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-Per-Interval-By-Terrain) : An expanded version of vanilla's HediffCompProperties_Pollution that can check the type of terrain the pawn is standing on in addition to being able to check if it's polluted
  - [Add Things to Inventory](https://github.com/KonradHeinser/EBSGFramework/wiki/Add-Things-to-Inventory) can now make items spawn equipped if the pawn is capable of equipping it and has nothing in the way, and gained tryEquip which can be set to False to revert it to the old behaviour
  - [EBSG Body's](https://github.com/KonradHeinser/EBSGFramework/wiki/EBSG-Body) code was cleaned up and hopefully improved. It should have an easier time finding the genes, and the generic graphics should be less prone to overriding the body specific ones
  - [Equippable Ability](https://github.com/KonradHeinser/EBSGFramework/wiki/Equippable-Ability) is retired because the vanilla CompProperties_EquippableAbilityReloadable should now allow for abilities that do not require ammunition
  - [Remove or Damage Parts](https://github.com/KonradHeinser/EBSGFramework/wiki/Remove-or-Damage-Parts) gained removeCount and damageCount, which limit how many items from the respective list can be picked

- July 28, 2025
  - Tweaked [Projectile Impact Effects'](https://github.com/KonradHeinser/EBSGFramework/wiki/Projectile-Impact-Effects) harmony patch to make it hopefully more consistent in the activation

- July 24, 2025
  - [Weapon Trait Extension](https://github.com/KonradHeinser/EBSGFramework/wiki/Weapon-Trait-Extension) : An extension for WeaponTraitDefs that allow for changing the projectile fired or melee damage dealt
  - [Ability Validator](https://github.com/KonradHeinser/EBSGFramework/wiki/Ability-Validator) gains inverts for light, body size, and time, and a way to check the current season
  - [Dynamic Resource Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/The-Genes#conditional-draining--regeneration) which use conditional drain/regen can now use invertTime and invertLight, and can now check the season, day of the year, and day of the quadrum
  - [Conditional Stat Affecters](https://github.com/KonradHeinser/EBSGFramework/wiki/Conditional-Stat-Affecters) involving time, light, and temperature all gained inverts, and new conditionals have been created related to the season, day of the year, day of the quadrum, and a multi version for all of the time conditionals. Time related conditionals are still also included in the map multi conditional

- July 22, 2025
  - Fixed 1.6 issue that caused mechs resurrected in the gestator to lose their starting hediffs as long as the pawn kind has the [Force Starting Hediffs Extension](https://github.com/KonradHeinser/EBSGFramework/wiki/Force-Starting-Hediffs)

- July 20, 2025
  - [Flexible Entity Releaser](https://github.com/KonradHeinser/EBSGFramework/wiki/Flexible-Entity-Releaser) : A version of the Building_TrapReleaseEntity that allows for specifying most of the information in xml
  - Due to a vanilla bug, [Damage Over Time](https://github.com/KonradHeinser/EBSGFramework/wiki/Damage-Over-Time) is reverting back to standard CompTick instead of using intervals
  - Forgot to remove Healthiness related xml in the 1.6 update. It wasn't actually doing anything, so this probably won't have an impact on most people

- July 19, 2025
  - Tweaked [Mechanitor Stats](https://github.com/KonradHeinser/EBSGFramework/wiki/Mechanitor-Stats) code in an attempt to increase performance a little bit

- July 18, 2025
  - [Give Multiple Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Multiple-Hediffs) and [Hediffs on Removal](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediffs-on-Removal) gained skipExisting, which allows you to tell the comp to just skip the hediff if it already exists instead of changing the severity
  - Attempted to make [Equip Restrict's](https://github.com/KonradHeinser/EBSGFramework/wiki/Equipment-Restricting) outputs less confusing to read
  - [Gender by Age](https://github.com/KonradHeinser/EBSGFramework/wiki/Gender-by-Age-Genes) should properly change a pawn's gender now, and pawns that turn into females will lose the beard whenever relevant

- July 10, 2025
  - [Alter Xenotype on Use by Severity](https://github.com/KonradHeinser/EBSGFramework/wiki/Alter-Xenotype-on-Use-by-Severity) gained initialSeverity, a special list of XenotypeDefs and float ranges that pawns that should be at later stages in the process start that way if they gained the xenotype through other means and have not yet used the item
  - [Evolving Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Evolving-Genes) gained complexSkillRequirements
  - Any comp that uses the [prerequisites node](https://github.com/KonradHeinser/EBSGFramework/wiki/Generic-Prerequisites) for its prereqs gained skillRequirements and complexSkillRequirements

- July 9, 2025
  - See July 7, but this time I remembered the post add check

- July 8, 2025
  - [Evolving Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Evolving-Genes) gained some options that allow for keeping the gene and causing multiple evolutions
    - More specifically, the following options were added: maxEvolutions, keepEvolvingGene, recoverEvolutions, and overrideKeep

- July 7, 2025
  - Stopped errors caused by [Severity by Light Level](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Light-Level) and [Severity by Nearby Pawns](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Nearby-Pawns) when the pawn is despawned

- July 6, 2025
  - Told [Shield Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Shield-Hediff) to do its dead check before it thinks about drawing

- July 3, 2025
  - Updating DRG gizmo because of base game update
  - Improved the code for most of the [Severity Setters](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediffs#severity-setters)

- June 29, 2025 : 1.6 Update
  - Took care of a lot of errors
  - [Gene Randomizer](https://github.com/KonradHeinser/EBSGFramework/wiki/Gene-Randomizer) now handles alwaysRemovedGenes first instead of last so some PostAdd stuff are handled better later
  - [DESTRUCTIVE CHANGES FOR 1.6 ARE IMPLEMENTED](https://github.com/KonradHeinser/EBSGFramework/wiki/Destructive-Changes#changes-for-16) : It's in all caps to ensure maximum panik

---

- June 5, 2025
  - [Change Faction](https://github.com/KonradHeinser/EBSGFramework/wiki/Change-Faction) : Ability comp that changes the target pawn's faction
  - [Change Ideology](https://github.com/KonradHeinser/EBSGFramework/wiki/Change-Ideology) : Ability comp that changes the target pawn's ideology
  - [Name Color Hediff](https://github.com/KonradHeinser/EBSGFramework/wiki/Name-Color-Hediff) : Hediff comp that changes the color of a pawn's name, similar to how mental breaks change name color
  - [Temporary Faction](https://github.com/KonradHeinser/EBSGFramework/wiki/Temporary-Faction) : Hediff comp that usually changes the pawn's faction until the hediff is removed
  - [Temporary Ideology](https://github.com/KonradHeinser/EBSGFramework/wiki/Temporary-Ideology) : Hediff comp that usually changes the pawn's ideology until the hediff is removed
  - [Temporary Relation](https://github.com/KonradHeinser/EBSGFramework/wiki/Temporary-Relation) : Hediff comp that adds a relation to the pawn and/or the hediff's target until the hediff is removed

- May 14, 2025
  - Fixed bugs in [Give Multiple Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Multiple-Hediffs) and [Hediffs on Removal](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediffs-on-Removal) where they would not add hediffs when replaceExisting is True, and another bug where when you had multiple parts listed and one of them already had the hediff, the other parts would be ignored

- May 5, 2025
   - Pawns with an [Ingestible Dependency Gene](https://github.com/KonradHeinser/EBSGFramework/wiki/Ingestible-Dependency-Genes) should now be fed the ingestible by someone else if they can't walk to a storage themselves

- April 21, 2025 : Major Update 7 : Destructive Preparations
   - [DESTRUCTIVE CHANGES FOR 1.6](https://github.com/KonradHeinser/EBSGFramework/wiki/Destructive-Changes#changes-for-16) : When 1.6 rolls around, any changes listed here will occur. These are changes to the basics of how the xml is set up, which is what makes them destructive. As of this update, you can make these changes in your 1.5 version as well to avoid receiving extra bug reports when the next version rolls around
     - If you opt to not update your current code, I will be posting about the destructive changes on this page for the official 1.6 update as well to ensure the link is still easy to find
   - A large number of other things also had their xml updated, but I was able to update those in a way that will allow existing xml to remain unchanged without causing issues in the future. The related wiki pages have been updated to show these changes
   - [Alter Xenotype on Use by Severity](https://github.com/KonradHeinser/EBSGFramework/wiki/Alter-Xenotype-on-Use-by-Severity) : A variation of [Alter Xenotype on Use](https://github.com/KonradHeinser/EBSGFramework/wiki/Alter-Xenotype-on-Use) with the main aim of making it easier to create an item that alters the user's genes based on how many of the item have been used
   - Comps that use the prerequisites node can now check for xenotype in addition to checking for genes and hediffs

---

- April 11, 2025
   - Added 10 new [Mechanitor Stats](https://github.com/KonradHeinser/EBSGFramework/wiki/Mechanitor-Stats) related to combat stats, 5 factors and 5 offsets

 - April 2, 2025
   - Stopping the biotech stuff from creating errors when Biotech isn't there

 - March 31, 2025
   - Made the [Hemogen Max Stats](https://github.com/KonradHeinser/EBSGFramework/wiki/Pawn-Stats#resource-stats) check if there was a value over 1 for the hemogen level pre-max setting

 - March 29, 2025
   - Made the [Hemogen Max Stats](https://github.com/KonradHeinser/EBSGFramework/wiki/Pawn-Stats#resource-stats) stop interfering with other mods so much. It should be much less intrusive now

 - March 28, 2025
   - [Instant Death](https://github.com/KonradHeinser/EBSGFramework/wiki/Instant-Death) can now also create stuff when the target dies
   - Fixed [IDG](https://github.com/KonradHeinser/EBSGFramework/wiki/Ingestible-Dependency-Genes) bug that caused the description not be able to see lethalSeverity

 - March 20, 2025
   - [Stage Setter](https://github.com/KonradHeinser/EBSGFramework/wiki/Stage-Setter) : Hediff Comp that allows the player to set what stage the hediff is at
   - [Think Tree Stuff](https://github.com/KonradHeinser/EBSGFramework/wiki/Think-Tree-Stuff) gained [autocast toggle](https://github.com/KonradHeinser/EBSGFramework/wiki/Autocast-Toggle), which allow players to disable ai for an ability on a per-pawn basis. It also has a new conditional that acts as an upgraded version of has ability

   - [Interrupt on Damage](https://github.com/KonradHeinser/EBSGFramework/wiki/Damage-Over-Time-(Ability)#interrupt-on-damage) ability comp should be done getting confused by ai casting stuff


 - March 6, 2025
   - [Alter Genes on Ingest](https://github.com/KonradHeinser/EBSGFramework/wiki/Alter-Genes-on-Ingest) : Ingestion outcome doer that can alter genes similar to the [Alter Genes Ability](https://github.com/KonradHeinser/EBSGFramework/wiki/Alter-Genes)
   - [Alter Genes on Use](https://github.com/KonradHeinser/EBSGFramework/wiki/Alter-Genes-on-Use) : Thing comp that can alter genes similar to the [Alter Genes Ability](https://github.com/KonradHeinser/EBSGFramework/wiki/Alter-Genes) when used
   - [Alter Xenotype on Ingest](https://github.com/KonradHeinser/EBSGFramework/wiki/Alter-Xenotype-on-Ingest) : Ingestion outcome doer that can change the pawn's xenotype similar to the [Alter Xenotype Ability](https://github.com/KonradHeinser/EBSGFramework/wiki/Alter-Xenotype-(Ability))
   - [Alter Xenotype on Use](https://github.com/KonradHeinser/EBSGFramework/wiki/Alter-Xenotype-on-Use) : Thing comp that can change the pawn's xenotype similar to the [Alter Xenotype Ability](https://github.com/KonradHeinser/EBSGFramework/wiki/Alter-Xenotype-(Ability)) when used
   - [Give Other Hediff Periodically](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Other-Hediff-Periodically) : Hediff Comp that regularly gives, or attempts to give, another hediff on a set interval
   - [Launch Projectile Burst](https://github.com/KonradHeinser/EBSGFramework/wiki/Launch-Projectile-Burst) : Ability comp [absorbed and improved from Athena](https://github.com/KonradHeinser/EBSGFramework/wiki/Updating-Your-Mod-From-Athena-to-EBSG-Framework) that allows you to make abilities that launch projectiles in a burst rather than just a single one

   - [Create Items Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Create-Items-(Hediff)) gained requireLink to ensure that items will be skipped if the link does not exist. This defaults to True
   - [Equip Restrict](https://github.com/KonradHeinser/EBSGFramework/wiki/Equipment-Restricting) should properly remove clothes from pawns even when the cache hasn't been built yet

 - February 17, 2025
   - [Aging Xenotype](https://github.com/KonradHeinser/EBSGFramework/wiki/Aging-Xenotype) : Gene class that causes a pawn's xenotype to change when they reach a certain age
   - [Damage Over Time (Ability)](https://github.com/KonradHeinser/EBSGFramework/wiki/Damage-Over-Time-(Ability)) : Ability version of [Damage Over Time](https://github.com/KonradHeinser/EBSGFramework/wiki/Damage-Over-Time) that deals damage to the target while the ability is warming up
   - [Evolving Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Evolving-Genes) : Gene class that checks various conditions every hour to try to change itself
   - [Ability Validator](https://github.com/KonradHeinser/EBSGFramework/wiki/Ability-Validator) had some issues with certain targets, but now it should be happier
   - [Additional Lovin' Results](https://github.com/KonradHeinser/EBSGFramework/wiki/Additional-Lovin'-Results) gained partnerHasNoneOf to check for genes the partner shouldn't have, and some memory replacer fields
   - [Push Target](https://github.com/KonradHeinser/EBSGFramework/wiki/Push-Target) gained successChance

 - February 11, 2025
   - [EBSG Render Nodes](https://github.com/KonradHeinser/EBSGFramework/wiki/EBSG-Body#head-attachment-render-node) gained hiddenByLayers, relatedBodyPartGroups, and apparelExceptions, which hides the attachment when certain apparel is covering certain layers
   - [Healthiness](https://github.com/KonradHeinser/EBSGFramework/wiki/Pawn-Stats) is removed due to performance issues I can't solve

 - February 7, 2025
   - [Mechanitor Stats](https://github.com/KonradHeinser/EBSGFramework/wiki/Mechanitor-Stats) : Various stats a mechanitor has that alter the stats of their mechanoids
   - [Gender by Age Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Gender-by-Age-Genes) : Addition to the EBSG Extension that allows for altering the carrier's gender by age, or just set a static one
   - [Think Tree Stuff](https://github.com/KonradHeinser/EBSGFramework/wiki/Think-Tree-Stuff) gains a new job giver to cast on a location between the caster/target and a conditional that checks nearby cover

   - [Spawn Pawn Kinds](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Pawn-Kinds) and [Spawn Pawn Kinds on Removal](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Pawn-Kind-on-Removal) gained staticFaction and should now also default to the pawn kinds faction instead of factionless
   - [Turret Roof Blocked](https://github.com/KonradHeinser/EBSGFramework/wiki/Turret-Roof-Blocked) should now be technically usable by anything that has a verb. In theory
   - [Terrain Cost Override](https://github.com/KonradHeinser/EBSGFramework/wiki/Terrain-Cost-Override) should no longer panic when it encounters beings that are incapable of having genes

 - January 21, 2025 : Major Update 6 : Absorbing Some Athena Framework Bits

   - [Butchery Changing Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Butchery-Changing-Genes) : Alters what the pawn produces when butchered
   - [Damage Modifying Stats Extension](https://github.com/KonradHeinser/EBSGFramework/wiki/Damage-Modifying-Stats-Extension) : Alters outgoing and incoming damage based on the stats of the attacker and/or the victim. Can be attached to genes, weapons, pawn races, and pawn kinds
   - [Equippable Ability](https://github.com/KonradHeinser/EBSGFramework/wiki/Equippable-Ability) : A variation of [Limited Charges](https://github.com/KonradHeinser/EBSGFramework/wiki/Limited-Charges) that gives an ability to the equipper without limiting use
   - [Explode on Removal](https://github.com/KonradHeinser/EBSGFramework/wiki/Various-Explosion-Hediff-Comps) : A new addition to the various explosion hediff comps that causes an explosion when removed
   - [Hediff on Damage](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-on-Damage) : Thing Comp that causes a hediff to be applied when the thing is damaged
   - [Modular Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Modular-Hediffs) : Hediff stuff that allows you to make hediffs that can be installed and uninstalled with items
   - [Projectile Impact Effects](https://github.com/KonradHeinser/EBSGFramework/wiki/Projectile-Impact-Effects) : Thing comp to cause a projectile to have some extra visual effects when it impacts
   - [Random Shot](https://github.com/KonradHeinser/EBSGFramework/wiki/Random-Shot) : Verb that allows for some randomness in what gets shot out of a weapon
   - [Reloadable Abilities](https://github.com/KonradHeinser/EBSGFramework/wiki/Reloadable-Abilities) : Make abilities that have a secondary source of limited charges which are replenished by consuming ThingDefs
   - [Remove at Severities](https://github.com/KonradHeinser/EBSGFramework/wiki/Remove-at-Severities) : Hediff comp that removes the hediff when the severity is over a specified value or within the specified range(s)
   - [Shield Equipment](https://github.com/KonradHeinser/EBSGFramework/wiki/Shield-Equipment) : Variant of the vanilla shield comp that has some extra options available in it
   - [Shield Hediff](https://github.com/KonradHeinser/EBSGFramework/wiki/Shield-Hediff) : Variant of the vanilla shield comp that is attached to a hediff instead of equipment
   - [Stats](https://github.com/KonradHeinser/EBSGFramework/wiki/Stats) has gained EBSG_HungerRateFactor and EBSG_SkillLossRate
   - [Turret Roof Blocked](https://github.com/KonradHeinser/EBSGFramework/wiki/Turret-Roof-Blocked) : Makes the gun do a check to make sure there's no roof overhead

Other Updates
   - [Damage on Removal](https://github.com/KonradHeinser/EBSGFramework/wiki/Damage-on-Removal) : Hediff comp that deals damage to the pawn when it's removed
   - [Force Starting Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Force-Starting-Hediffs) : Mod extension that forces the startingHediffs in the PawnKindDef to apply for newborns as well. This was made because it turns out that mechs that are gestated are technically newborns, and as such can't gain startingHediffs without direct intervention
   - [Invisible at Stage](https://github.com/KonradHeinser/EBSGFramework/wiki/Invisible-at-Stage) : Hediff comp that allows for making the hediff invisible during certain stages. Normal Rimworld stuff prevents hediffs from becoming invisible again unless a comp overrides it
   - [Spawn Pawn Kinds](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Pawn-Kinds) : Ability comp that spawns pawns
   - [Spawn Pawn Kind on Removal](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Pawn-Kind-on-Removal) : Hediff comp that spawns pawns when it's removed
   - [Thought Mood by Hediff Severity](https://github.com/KonradHeinser/EBSGFramework/wiki/Thought-Mood-by-Hediff-Severity) : Allows for the creation of thoughts that evaluate a curve based on a designated hediff's severity to find what mood effect it should have

   - [Ability Validator](https://github.com/KonradHeinser/EBSGFramework/wiki/Ability-Validator) can now restrict to only hostiles, only non-player, only player, and only non-faction (usually just animals and wild people), and it can also check for roofing and specific FactionDefs. It also gained noMessage to give modders a way to stop the message altogether (mostly useful the ai may use the ability and the game generates the message when it shouldn't
   - [Attach Mote](https://github.com/KonradHeinser/EBSGFramework/wiki/Attach-Mote) has a new option for scaling with the pawn's body size
   - [Hediffs on Removal](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediffs-on-Removal) gained validSeverity, a float or range of floats that restricts when the comp can activate
   - [Ingestible Dependency Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Ingestible-Dependency-Genes) had a bug fixed where ingredients weren't being checked properly, and gained minSatisfySeverity to override what the hediff picks by default
   - [Limited Charges](https://github.com/KonradHeinser/EBSGFramework/wiki/Limited-Charges) can now save the cooldown
   - The [Various Explosive Hediff Comps](https://github.com/KonradHeinser/EBSGFramework/wiki/Various-Explosion-Hediff-Comps) gained multiplyRadiusBySeverity and multiplyDamageBySeverity

[Updating Your Mod From Athena to EBSG Framework](https://github.com/KonradHeinser/EBSGFramework/wiki/Updating-Your-Mod-From-Athena-to-EBSG-Framework)

Note: I got permission from Smartkar to absorb the parts of Athena I find interesting/get requested of me. Many mods that rely on Athena Framework in 1.5 will likely require EBSG Framework instead in 1.6 because, at least as of time of writing, Smartkar does not have an interest in continuing to make and update mods. Due to the nature of this change, new saves may be required in certain unpredictable circumstances when shifting from the Athena version to the EBSG version.

---

- December 22, 2024
  - Updated [Skill Change Hediff](https://github.com/KonradHeinser/EBSGFramework/wiki/Skill-Change-Hediff) to alter aptitudes instead of level similar to [Skill Changing Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Skill-Changing-Genes)
  - Fixed bug with alter xenotype (both [Ability](https://github.com/KonradHeinser/EBSGFramework/wiki/Alter-Xenotype-(Ability)) and [Hediff](https://github.com/KonradHeinser/EBSGFramework/wiki/Alter-Xenotype-(Hediff)) versions) where genes wouldn't recognize when their prerequitiste was removed. Thank you to Matsay for help with that one

 - December 20, 2024
   - Fixed a dumb bug where anything that was trying to add hediffs to parts with the framework sometimes decided to blow up. The copy paste monster strikes again

 - December 19, 2024
   - [Additional Lovin' Results](https://github.com/KonradHeinser/EBSGFramework/wiki/Additional-Lovin'-Results) : Gene extension that allows you to give pawns additional hediffs when they finish lovin', along with allowing you to spawn things around them
   - [Attach Mote](https://github.com/KonradHeinser/EBSGFramework/wiki/Attach-Mote) : Hediff comp that attaches a mote to a pawn
   - [Hediff on Consumption](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-on-Consumption) : Addition to the gene extension that allows you to have certain hediffs get added to a pawn when they consume certain things
   - [Sleep Caskets](https://github.com/KonradHeinser/EBSGFramework/wiki/Sleep-Caskets) : A more flexible version of cryptosleep caskets that have an additional optional power generating comp

   - [Multiple Lives](https://github.com/KonradHeinser/EBSGFramework/wiki/Multiple-Lives) can now send messages and letters when revivals finish or fail to start
   - [Pregnancy Replacing Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Pregnancy-Replacing-Genes) can now create filth

 - December 8, 2024
   - Fixed new issue with [IDG](https://github.com/KonradHeinser/EBSGFramework/wiki/Ingestible-Dependency-Genes) that was causing severity to not rise

 - November 29, 2024
   - Fixed bug with [EBSG Body](https://github.com/KonradHeinser/EBSGFramework/wiki/EBSG-Body) where it wouldn't properly change the appearance of pawns in the initial pawn selection menu

 - November 26, 2024
   - [Equip Restrict](https://github.com/KonradHeinser/EBSGFramework/wiki/Equipment-Restricting) should now be less confused by a lack of hediffs on the pawn, and should prevent pawns from automatically equipping restricted items just because they're listed in the apparel policy

 - November 21, 2024
   - [Alter Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Alter-Genes) : Ability Comp that allows for altering genes similar to [the gene randomizer](https://github.com/KonradHeinser/EBSGFramework/wiki/Gene-Randomizer)
   - [Alter Xenotype (Ability)](https://github.com/KonradHeinser/EBSGFramework/wiki/Alter-Xenotype-(Ability)) : Create abilities that override or merge with the target's current xenotype
   - [Alter Xenotype (Hediff)](https://github.com/KonradHeinser/EBSGFramework/wiki/Alter-Xenotype-(Hediff)) : Create hediffs that have a  xenotype to override or merge with the pawn's current xenotype
   - [Pregnancy Replacing Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Pregnancy-Replacing-Genes) : Create genes that cause the standard human pregnancy hediff to be removed, and for things/other hediffs to appear instead
   - Added [Indoor and Outdoor Stats](https://github.com/KonradHeinser/EBSGFramework/wiki/Stats#need-stats)
   - Fixed bug in [Genetic Romance Chance](https://github.com/KonradHeinser/EBSGFramework/wiki/Genetic-Romance-Chance) where multi-stat genes would list properly, but not change the final chance

 - November 9, 2024
   - [Spawn Baby](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Baby) and [Spawn Humanlike](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Humanlike) should be more consistent with the starting ages, and Spawn Baby should now properly send the naming letter

 - November 8, 2024
   - [EBSG Body](https://github.com/KonradHeinser/EBSGFramework/wiki/EBSG-Body) : Mod extension / render node worker that can be added to genes to replace the desiccated body/head, or to set up body/head graphics based on age
   - [Skill Changing Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Skill-Changing-Genes) needed a bug fix to make aptitudes properly get updated. This may result in pawns from existing saves with levels changed by one of these genes to have different levels than before
     - In rare instances set passions can be overwritten with a value lower than it. I'm not presently sure what the source of this issue is
   - Both [Skill Changing Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Skill-Changing-Genes) and [Skill Change Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Skill-Change-Hediff) can now use int ranges instead of being limited to just a single integer
   - [Think Tree Stuff](https://github.com/KonradHeinser/EBSGFramework/wiki/Think-Tree-Stuff) gains a setting for checking whether to use drafted AI or not to avoid requiring individual mod makers make their own setting for it

 - October 30, 2024
   - [Fly to Map Tile](https://github.com/KonradHeinser/EBSGFramework/wiki/Fly-to-Map-Tile) can now display the pawn instead of a static texture

 - October 27, 2024
   - [Careful Conditional](https://github.com/KonradHeinser/EBSGFramework/wiki/Careful-Conditional) : A variation of patch operation conditional that allows for more conditions than a plain pass/fail, removing the need to nest conditionals to avoid errors
   - [Stop Mental Break (No Psychic)](https://github.com/KonradHeinser/EBSGFramework/wiki/Stop-Mental-Break-(No-Psychic)) : A variation of stop mental break without the psychic focus stuff being forced
   - [Spew](https://github.com/KonradHeinser/EBSGFramework/wiki/Spew) : An ability comp causes a cone of damage similar to fire spew, with options for what type of damage, filth, and effecter to use
   - [Equip Restrict](https://github.com/KonradHeinser/EBSGFramework/wiki/Equipment-Restricting) is more efficient when it's checking genes and xenotypes, and can now restrict by specific layers
   - [Spawn Baby](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Baby) thing comp gains an override of developmental stage for those who want it to spawn adults
   - [EBSG Think Tree](https://github.com/KonradHeinser/EBSGFramework/wiki/Think-Tree-Stuff) now has inserts for harmed recently, and the shot recently inserts now only get reached when there is an enemy on the map

 - October 13, 2024 : Major Update 5 : Conditionally Comatose
   - [Coma Rest Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Coma-Rest-Genes) : Create genes similar to deathrest
   - [Limited Charges](https://github.com/KonradHeinser/EBSGFramework/wiki/Limited-Charges) : Equipment comp that grants an ability that has limited charges. These charges can't be recharged, and the equipment can be set to become destroyed after all charges are consumed
   - [Spawn Humanlike](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Humanlike) : Hediff comp that spawns humanlikes at certain intervals, on removal, and/or on death. Includes option for starting development stage, and min/max severity
   - [Type Specific Damage Stats](https://github.com/KonradHeinser/EBSGFramework/wiki/Stats#stats-for-non-pawn-things) can be added to weapons. Add the stat to statBases to make the weapon deal different damage amounts to certain things

   - Conditional Stat Affecters
     - [Capacity Conditional Stat Affecter](https://github.com/KonradHeinser/EBSGFramework/wiki/Capacity-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active based on the pawn's capacities, like sight
     - [Hediff Conditional Stat Affecter](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active based on the hediffs the pawn currently has
     - [Gene Conditional Stat Affecter](https://github.com/KonradHeinser/EBSGFramework/wiki/Gene-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active based on other genes the pawn has
     - [Light Conditional Stat Affecter](https://github.com/KonradHeinser/EBSGFramework/wiki/Light-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active based on the light level of the area around the pawn
     - [Map Condition Conditional Stat Affecter](https://github.com/KonradHeinser/EBSGFramework/wiki/Map-Condition-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active based on the current map condition (i.e. psychic drone, eclipse, heat wave, cold snap, etc)
     - [Map Multi Conditional Stat Affecter](https://github.com/KonradHeinser/EBSGFramework/wiki/Map-Multi-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active when a variety of conditions are met. This should only be used when no other conditional can be used, as this is slightly more performance consuming than normal conditionals. This only covers conditions that only relate to the area around the pawn (i.e. light levels, temperature, time, etc), but won't check stuff related to the pawn themselves (i.e. hediffs, skills, genes, etc) 
     - [Multi Conditional Stat Affecter](https://github.com/KonradHeinser/EBSGFramework/wiki/Multi-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active when a variety of conditions are met. This should only be used when no other conditional can be used, as this is slightly more performance consuming than normal conditionals
     - [Need Conditional Stat Affecter](https://github.com/KonradHeinser/EBSGFramework/wiki/Need-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active based on need levels of the pawn
     - [Pawn Multi Conditional Stat Affecter](https://github.com/KonradHeinser/EBSGFramework/wiki/Pawn-Multi-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active when a variety of conditions are met. This should only be used when no other conditional can be used, as this is slightly more performance consuming than normal conditionals. This only covers conditions that only relate to the pawn themselves (i.e. hediffs, skills, genes, etc), without being able to check the area around them (i.e. light levels, temperature, time, etc)
     - [Rain/Snow Rate Conditional Stat Affecter](https://github.com/KonradHeinser/EBSGFramework/wiki/Rain-and-Snow-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active when the map has the right rain and/or snow rate rate
     - [Skill Conditional Stat Affecter](https://github.com/KonradHeinser/EBSGFramework/wiki/Skill-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active based on the pawn's skllls
     - [Temperature Conditional Stat Affecter](https://github.com/KonradHeinser/EBSGFramework/wiki/Temperature-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active based on the temperature of the area around the pawn
     - [Time Conditional Stat Affecter](https://github.com/KonradHeinser/EBSGFramework/wiki/Time-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active based on the time of day
     - [Weather Conditional Stat Affecter](https://github.com/KonradHeinser/EBSGFramework/wiki/Weather-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active based on the current weather of the map

 - September 20, 2024
   - [Create Items (Hediff)](https://github.com/KonradHeinser/EBSGFramework/wiki/Create-Items-(Hediff)) : A hediff comp that creates new items at the interval when severity conditions are met, or on removal of the hediff and/or death of the pawn
   - [Genetic Romance Chance](https://github.com/KonradHeinser/EBSGFramework/wiki/Genetic-Romance-Chance) can now check for multiple stats on the same pawn
   - [Spawn Baby Thing Comp](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Baby) : A thing comp that causes the item to spawn babies after some time, along with an expansion of [Create Items (Ability)](https://github.com/KonradHeinser/EBSGFramework/wiki/Create-Items) to spawn the thing
   - [Think Tree Stuff](https://github.com/KonradHeinser/EBSGFramework/wiki/Think-Tree-Stuff) gains a new conditional to check for nearby allies, and a job giver to teleport a target to the caster

 - September 11, 2024
   - [Ability Validator](https://github.com/KonradHeinser/EBSGFramework/wiki/Ability-Validator) gained checkRoofForRainSnowRate
   - [Push Target](https://github.com/KonradHeinser/EBSGFramework/wiki/Push-Target) : New ability that combines jumping with teleportation to make it possible to throw pawns around. Will not work on non-pawns
   - Added effecter stuff to [Blast Attacks](https://github.com/KonradHeinser/EBSGFramework/wiki/Blast-Attacks) and [Burst Attacks](https://github.com/KonradHeinser/EBSGFramework/wiki/Burst-Attacks)
   - Fixed bug with [mood rate stats](https://github.com/KonradHeinser/EBSGFramework/wiki/Stats) where they were being applied twice
   - Fixed bug with [recreation rise rate stat](https://github.com/KonradHeinser/EBSGFramework/wiki/Stats) where it wouldn't properly account for chemical tolerances
   - Fixing typo in the class for [Terrain Conditional Stat Affecter](https://github.com/KonradHeinser/EBSGFramework/wiki/Terrain-Conditional-Stat-Affecter), which will require an update in any xml code that happens to be using it

---

 - August 24, 2024
   - Added hideGizmo to [Ability Validator](https://github.com/KonradHeinser/EBSGFramework/wiki/Ability-Validator)
   - Added success chance stuff to [Create Linked Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Create-Linked-Hediffs)

 - August 23, 2024
   - Fixed a bug with the [EBSG AI](https://github.com/KonradHeinser/EBSGFramework/wiki/Think-Tree-Stuff) where anything that referenced nearby targets would get confused by a current target that's too far

 - August 16, 2024
   - [Terrain Conditional Stat Effecter](https://github.com/KonradHeinser/EBSGFramework/wiki/Terrain-Conditional-Stat-Effecter) : Allows for changing stats based on what type of terrain the pawn is standing on, from a generic in/not in water to something far more specific, like a move speed penalty in any water that isn't swamp, or a move speed boost in any type of water plus wet lands like marshy soil
   - Minor efficiency update for [JobGiver_AICastAnyOfAbilityOnEnemyTarget](https://github.com/KonradHeinser/EBSGFramework/wiki/Think-Tree-Stuff#job-givers)

 - August 12, 2024
   - [Terrain Based Place Worker](https://github.com/KonradHeinser/EBSGFramework/wiki/Terrain-Based-Place-Worker) : An independent version of the place worker from [Gatherer Spot](https://github.com/KonradHeinser/EBSGFramework/wiki/Gatherer-Spot) which acts the same, but uses different comp and place worker names
   - Fixed a bug where [Gene in Colony Mood Precept Worker](https://github.com/KonradHeinser/EBSGFramework/wiki/Gene-in-Colony-Mood-Precept) would always be inactive for bloodfeeders

 - July 28, 2024
   - Compatibility fix between [Skill Changing Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Skill-Changing-Genes) and the Metamorphosis gene from [Cyanobot's Genes](https://steamcommunity.com/sharedfiles/filedetails/?id=2889844371)
   - [EBSG Recorder](https://github.com/KonradHeinser/EBSGFramework/wiki/EBSG-Recorder) has a new node that attempts to stop certain PawnKindDefs from ever generating initial relationships. Covers both familial and non-familial relationships, and doesn't stop future relationships from being created

 - July 25, 2024
   - [Thoughts About Water](https://github.com/KonradHeinser/EBSGFramework/wiki/Thoughts-About-Water) now has related hydrophobia mental break stuff
   - Increased the efficiency of some of the existing stuff
     - [Equip Restrict](https://github.com/KonradHeinser/EBSGFramework/wiki/Equipment-Restricting) is better at recognizing when there aren't genes
     - [Explosive Attack Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Various-Explosion-Hediff-Comps) should do a better job of giving up when there's nothing to find
     - [Genetic Romance Chance](https://github.com/KonradHeinser/EBSGFramework/wiki/Genetic-Romance-Chance) is better at knowing when to stop doing math
     - [Murderous Need](https://github.com/KonradHeinser/EBSGFramework/wiki/Murderous-Need) trigger is only attempted if at least one murderous NeedDef exists
     - [Multiple Lives](https://github.com/KonradHeinser/EBSGFramework/wiki/Multiple-Lives) uses a slightly better method for determining indestructible corpses

 - July 6,2024
   - Bug fix for the xenotype portion of [Equip Restrict](https://github.com/KonradHeinser/EBSGFramework/wiki/Equipment-Restricting). Credit to Matsay for finding what was causing the issue

 - June 26, 2024 : Major Update 4 : Thinking about abilities
   - [Gatherer Spot](https://github.com/KonradHeinser/EBSGFramework/wiki/Gatherer-Spot) : A spot for setting up various types of material gathering, from food to gold to pretty much any other ThingDef
   - [Think Tree Stuff](https://github.com/KonradHeinser/EBSGFramework/wiki/Think-Tree-Stuff) : Think tree stuff designed to hopefully make it a bit easier to set up abilities to be autocast

---

 - June 13, 2024
   - Fixed issue where pawns that used [Tree Thoughts Without Precept](https://github.com/KonradHeinser/EBSGFramework/wiki/Tree-Thoughts-Without-Precept) would throw errors when put in a cryptosleep casket
   - Found out the hard way that the hediff [Ingestible Dependency Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Ingestible-Dependency-Genes) uses got a surprise update that broke stuff. This has been corrected

 - May 19, 2024
   - Fixed issue in [Generic Needs](https://github.com/KonradHeinser/EBSGFramework/wiki/Generic-Needs) where the hediff wasn't falling without a really really ridiculous value set

 - May 14, 2024
   - Added Xenotypes and body size to [Ability Validator](https://github.com/KonradHeinser/EBSGFramework/wiki/Ability-Validator)
   - Fixed bug with [Give Hediffs to Non-Allies](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Hediffs-to-Non%E2%80%90Allies) while it's on non-player controlled pawns

 - May 7, 2024
   - [Conflicting Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Conflicting-Genes) added to the EBSG Extension, which allows for making genes conflict with specific genes without making a dedicated exclusion tag
   - [EBSG Recorder](https://github.com/KonradHeinser/EBSGFramework/wiki/EBSG-Recorder) gains the hiddenGenes and hiddenTemplates nodes
   - [Equipment Restricting](https://github.com/KonradHeinser/EBSGFramework/wiki/Equipment-Restricting) should now properly check the pawn as it's being spawned 
   - [Explosive Retaliation and Explode When Damaged](https://github.com/KonradHeinser/EBSGFramework/wiki/Various-Explosion-Hediff-Comps) hediff comps now have a cooldown ticks field to help with potential performance issues
   - [Hemogen on Kill](https://github.com/KonradHeinser/EBSGFramework/wiki/Hemogen-on-Kill) can factor in relative body size
   - [Orbital Strike Ability](https://github.com/KonradHeinser/EBSGFramework/wiki/Orbital-Strike) : Allows for the creation of bombardment type abilities with a lot of the same customization as [burst](https://github.com/KonradHeinser/EBSGFramework/wiki/Burst-Attacks) and [blast](https://github.com/KonradHeinser/EBSGFramework/wiki/Blast-Attacks) attacks
   - [Severity Change When Hit](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-Change-When-Hit) : Alters severity when the pawn is hit assuming conditions are met
   - Added setting to allow custom recipes that have a product to still make use of uiIconPath
   - And some bug fixes too

 - April 21, 2024 : More resources and murder
   - Added ability to make propagate genes events with the help of the [EBSG Recorder](https://github.com/KonradHeinser/EBSGFramework/wiki/EBSG-Recorder)
   - [DRG Gain on Kill](https://github.com/KonradHeinser/EBSGFramework/wiki/DRG-on-Kill) : Hediff comp similar to [Hemogen on Kill](https://github.com/KonradHeinser/EBSGFramework/wiki/Hemogen-on-Kill) that works for any DRG
   - [Fly to Map Tile](https://github.com/KonradHeinser/EBSGFramework/wiki/Fly-to-Map-Tile) can now go from one world map tile to another
   - [Hemogen Regeneration](https://github.com/KonradHeinser/EBSGFramework/wiki/Hemogen-Regeneration) : Hediff comp that offsets hemogen over time
     - And a [DRG](https://github.com/KonradHeinser/EBSGFramework/wiki/DRG-Regeneration) variant of it
   - New [outgoing damage stat variants](https://github.com/KonradHeinser/EBSGFramework/wiki/Stats) 

 - April 18, 2024
   - Added the EBSG_DeathrestRiseRate [Stat](https://github.com/KonradHeinser/EBSGFramework/wiki/Stats), which stacks with efficiency
   - Bugs made me release early. Kill them for freedom! Wait, wrong game.

 - April 17, 2024 : Anomaly stuff
   - [Hediff on Kill](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-on-Kill) can now designate if anything the game recognizes as Anomaly entities is valid
   - [Hemogen on Kill](https://github.com/KonradHeinser/EBSGFramework/wiki/Hemogen-on-Kill) : While severity is at specified levels, gain hemogen every time the pawn kills something within range
   - [Murderous Needs](https://github.com/KonradHeinser/EBSGFramework/wiki/Murderous-Need) can now designate if anything the game recognizes as Anomaly entities is valid
   - [Xenophilobic Thoughts](https://github.com/KonradHeinser/EBSGFramework/wiki/Xenophilobic-Thoughts) have their own wiki page, and got a minor bug fix

 - April 13, 2024 : CHECK YOUR SETTINGS (i added some stuff)
   - [Hide Inactive](https://github.com/KonradHeinser/EBSGFramework/wiki/Hide-Inactive) : Allows for hiding individual genes when they are inactive, or for making xenotypes hide their inactive genes, either in bulk or just the hair and/or skin color genes
   - Some clarification on some stat descriptions

 - April 10, 2024 : The Actual rest of Major Update 3 : There was a notable bug, so I burned down any hope of an intact update
   - Bloodfeeder genes can now be made without having to make a harmony patch for IsBloodfeeder using the [EBSG Recorder](https://github.com/KonradHeinser/EBSGFramework/wiki/EBSG-Recorder)
   - Minor efficiency increase for [Dynamic Resource Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Dynamic-Resource-Genes)
   - [DRG Consumable](https://github.com/KonradHeinser/EBSGFramework/wiki/DRG-Consumable) : Thing comp that makes it possible for a DRG to gain its resource from an item that normally isn't ingestible
   - [Generic Needs](https://github.com/KonradHeinser/EBSGFramework/wiki/Generic-Needs) : Allows for the creation of generic needs that can be assigned a fall rate stat and a hediff to apply when empty
   - [Need Recharge Buildings](https://github.com/KonradHeinser/EBSGFramework/wiki/Pawn-Need-Chargers) : Alters needs similar to how mech energy can be recharged
     - [Can be used for DRGs](https://github.com/KonradHeinser/EBSGFramework/wiki/Dynamic-Resource-Genes-Things)
   - [Offset needs abilities](https://github.com/KonradHeinser/EBSGFramework/wiki/Offset-Needs-Ability) now have separate caster and target need offsets

 - March 28, 2024 : The rest of Major update 3 : Guess it's all in 1.5 now
   - [Ability Validator](https://github.com/KonradHeinser/EBSGFramework/wiki/Ability-Validator) can now check need levels and properly notifies if the target should be a pawn
   - [Equipment Restricting](https://github.com/KonradHeinser/EBSGFramework/wiki/Equipment-Restricting) gains onlyMelee and onlyRanged
   - [Fly to Map Tile](https://github.com/KonradHeinser/EBSGFramework/wiki/Fly-to-Map-Tile) : After using this ability the pawn will "fly" to any passable world map tile within the specified range
     - [And a DRG variant of it](https://github.com/KonradHeinser/EBSGFramework/wiki/DRG-Fly-to-Map-Tile)
   - [Customizable Bloodclotting](https://github.com/KonradHeinser/EBSGFramework/wiki/Customizable-Bloodclotting) : Create bloodclotting variants with different intervals and tend quality than the normal one
   - [Hediffs at Age](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediffs-at-Age) : While the gene is active the pawn gains specific hediffs based on their age
   - [Inactive at Age](https://github.com/KonradHeinser/EBSGFramework/wiki/Inactive-at-Age) : When the pawn passes the specified age the gene become inactive
   - [Multiple Lives](https://github.com/KonradHeinser/EBSGFramework/wiki/Multiple-Lives) gained a random chance of success and the ability to add effects similar to [Destroy on Death](https://github.com/KonradHeinser/EBSGFramework/wiki/Destroy-on-Death) that trigger if the pawn can't revive due to lack of lives or random chance, and also the ability to add effects visual and audio effects when they start or finish reviving
     - Fixed bug where if you had a multi-life pawn die within 3.33 seconds of another multi-life pawn successfully reviving, the multiple life component would go into the fetal position
     - Fixed a few other bugs
   - [Need Thoughts](https://github.com/KonradHeinser/EBSGFramework/wiki/Need-Thoughts) : Thought worker with a stage based on the need level
   - [Murderous Need](https://github.com/KonradHeinser/EBSGFramework/wiki/Murderous-Need) : Customizable variant of the kill thirst need
   - [Removed at Age](https://github.com/KonradHeinser/EBSGFramework/wiki/Remove-at-Age) : When the pawn passes the specified age the gene is removed
   - [Stats](https://github.com/KonradHeinser/EBSGFramework/wiki/Stats) for hemogen max added, namely EBSG_HemogenMaxOffset and EBSG_HemogenMaxFactor
   - Various minor bug fixes
 
 - March 15, 2024 : 1.5 Update
   - Removed [EBSG_JoyFallRate](https://github.com/KonradHeinser/EBSGFramework/wiki/Stats) due to vanilla gaining JoyFallRateFactor
   - Removed around 30-40 errors that popped up after the update

# Everything above this point only works in 1.5

---

 - Probably Final Pre-1.5 Update
   - [Hediffs on Removal](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediffs-on-Removal) : Creates other hediffs when the attached hediff is removed
   - [New Stat](https://github.com/KonradHeinser/EBSGFramework/wiki/Stats) called EBSG_DeathrestFallRate. No related genes for this one due to the balance complications that I didn't want to deal with
   - [Terrain Cost Override](https://github.com/KonradHeinser/EBSGFramework/wiki/Terrain-Cost-Override) : Hediff comp that allows you to set how much a specific terrain type costs to a pawn, or set a universal one that applies to all terrains not included. Only the first applicable hediff applies to the pawn, but specific terrain overrides can be locked behind things like hediffs

 - March 10, 2024
   - [Add Things To Inventory](https://github.com/KonradHeinser/EBSGFramework/wiki/Add-Things-to-Inventory) : Adds an item directly to a pawn's inventory, from resources to stuffable items
   - [Damage Over Time](https://github.com/KonradHeinser/EBSGFramework/wiki/Damage-Over-Time) : Hediff comp that deals damage to the pawn for the duration of the hediff with various options for what to hit, and how to hit it
   - [Regenerating Things](https://github.com/KonradHeinser/EBSGFramework/wiki/Regenerating-Things) : Thing comp that makes things and things made from it regenerate as long as they have a ticker
   - [Remove Things From Inventory](https://github.com/KonradHeinser/EBSGFramework/wiki/Remove-Things-From-Inventory) : Removes an item directly from a pawn's inventory
   - Updates
     - [Give Multiple Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Multiple-Hediffs) should now be able to apply to specific body parts
     - Minor Bug Fixes
     - Finally fixed outgoing damage stat. Probably.


 - March 9, 2024 : SHG - Just the Radiomancer stuff
   - [Ability Validator](https://github.com/KonradHeinser/EBSGFramework/wiki/Ability-Validator) : Set specific conditions for an ability to be usable, like the target/caster having specific genes/hediffs, the time of day, the current map condition, the light level, and any other random thing that pops up in my mind or gets requested
   - [Aging Hediff Comp](https://github.com/KonradHeinser/EBSGFramework/wiki/Aging-Hediff) : Changes the pawn's age over time for however long the hediff is attached
   - [Change Weather](https://github.com/KonradHeinser/EBSGFramework/wiki/Change-Weather) : Ability comp that immediately changes the weather to the new one you specify
   - [Charge Battery](https://github.com/KonradHeinser/EBSGFramework/wiki/Charge-Battery) : Ability comp that charges or drains a battery's level
   - [Create Items Ability](https://github.com/KonradHeinser/EBSGFramework/wiki/Create-Items) : Create things with a pattern system similar to vanilla's raise wall ability
   - [Create Linked Hediffs Ability](https://github.com/KonradHeinser/EBSGFramework/wiki/Create-Linked-Hediffs) : Adds a hediff to the target, and/or a hediff on the caster. If one of them dies, the hediff on the other automatically goes away
   - [Destroy on Death](https://github.com/KonradHeinser/EBSGFramework/wiki/Destroy-on-Death) : Hediff comp that destroys the body on death, with an optional thing replacer and added death sound. Intended more as a catch for having nothing else that exists that fits the desired purpose. If you have a usable alternative, stick with that
   - [Display Severity](https://github.com/KonradHeinser/EBSGFramework/wiki/Display-Severity) : Display the severity directly under the description with some prepend and/or append text to make it easier to display certain bits of information (i.e. charges left)
   - [Dynamic Resource Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Dynamic-Resource-Genes) can check for certain conditions to be met before draining/regenerating the resource
      - Also gains a special [DRG battery recharge](https://github.com/KonradHeinser/EBSGFramework/wiki/DRG-Battery-Recharge) ability that gives battery based on resource used, and allows for a percentage of the resource to be used instead of a static amount
      - Also also includes a [DRG burst](https://github.com/KonradHeinser/EBSGFramework/wiki/DRG-Burst-and-Blast-Attacks) ability which increases in radius and damage based on resource consumed, with all that dynamic cost stuff mentioned above
      - Also also ALSO includes a [DRG blast](https://github.com/KonradHeinser/EBSGFramework/wiki/DRG-Burst-and-Blast-Attacks) ability which increases in radius and damage based on resource consumed, with all that dynamic cost stuff mentioned above
   - [Hediffs While in Severity Ranges](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediffs-While-in-Severity-Ranges) : Hediff comp that adds other hediffs to the pawn while the hediff is at certain severity levels. Unlike [Create Other Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Create-Other-Hediffs), these hediffs are deleted the moment the comp's hediff leave the severity range
   - [Severity by Light Level](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Light-Level) : Use a light level curve to set the severity of the hediff
   - [Severity by Other Hediff Severities](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Other-Hediff-Severities) : Severity setter that sets the severity based on the severity of other hediffs it's told to check
   - [Severity by Time of Day](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Time-of-Day) : Severity setter that uses a curve to assign severity based on progress through day
   - [Severity Change per Attack](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-Change-per-Attack) : Changes the hediff's severity every time the pawn attacks based on the criteria set
   - [Skill Change Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Skill-Change-Hediff) : Hediff comp that changes the pawn's skills for the duration of the hediff similar to how [Skill Changing Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Skill-Changing-Genes) changes skills
   - [Trigger Game Condition](https://github.com/KonradHeinser/EBSGFramework/wiki/Trigger-Game-Condition) : Add map conditions like cold snaps and eclipses
   - Various minor bug fixes

---

 - February 14, 2024
   - [Blast](https://github.com/KonradHeinser/EBSGFramework/wiki/Blast-Attacks) attacks now display their explosion radius properly

 - February 10, 2024
   - Added [Instant Death](https://github.com/KonradHeinser/EBSGFramework/wiki/Instant-Death) ability comp, which kills a target instantly. Can also have it destroy the corpse and create blood if so desired
   - Big fix for [Multiple Lives](https://github.com/KonradHeinser/EBSGFramework/wiki/Multiple-Lives) that should make it save pawns properly now
   - Minor bug fixes

 - February 08, 2024: Round 2 of the Major update of various parts
    - New Stuff
      - [Abilities From Other Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Abilities-From-Other-Genes) : Genes that grant abilities based on what other genes the pawn does or does not have
      - [Blast Attacks](https://github.com/KonradHeinser/EBSGFramework/wiki/Blast-Attacks) : Ability comp that has all the same options as bursts, but centers it on a selected target instead of always being on the caster. You can probably stack this with burst if so desired
      - [Hediff on Kill](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-on-Kill) : Hediff comp that creates another hediff whenever the pawn kills something. Has customization options for what counts as something to kill for this comp
      - [Ingestible Give Hediff Based on Severity](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Hediff-Based-on-Severity) : Ingestible outcome doer that causes the ingestion to cause effects based on the severity of the hediff added, a completely separate hediff, or a list of a bunch of hediffs
      - [Learn Skill Ability](https://github.com/KonradHeinser/EBSGFramework/wiki/Learn-Skill) : Ability comp that increases or decreases the experience a pawn has in the specified skill(s)
      - [Mutating Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Mutating-Genes) : Genes that alter a pawn's genes shortly after landing. These act as a lesser version of the hediff comp [Gene Randomizer](https://github.com/KonradHeinser/EBSGFramework/wiki/Gene-Randomizer)
      - [New Need Stats](https://github.com/KonradHeinser/EBSGFramework/wiki/Stats) for kill satiety, comfort, beauty, mood, and recreation
      - [New Stat](https://github.com/KonradHeinser/EBSGFramework/wiki/Stats) called healthiness. Multiplies the health of all parts a pawn has
      - [New Stat](https://github.com/KonradHeinser/EBSGFramework/wiki/Stats) called outgoing damage factor. Multiplies all damage the pawn does. Not sure how well it works at this point
      - [New Stats](https://github.com/KonradHeinser/EBSGFramework/wiki/Stats) called psyfocus fall rate offset and psyfocus fall rate factor. The offset takes effect before the multiplier, and if the offset is negative, it slows psyfocus fall. It can even regenerate it if the offset decrease is greater than the fall rate the bar section causes
      - [Severity by Age](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Age) : Hediff comp that sets the hediff's severity based on how old the pawn is. Includes some normalization options to handle some things having very different lifespans
      - [Severity by Colony Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Colony-Genes) : Hediff comp that sets the hediff's severity based on how many allies on the map/in the caravan meet the genetic requirements. This will not work with any other hediff comp that sets or changes severity
      - [Severity by Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Genes) : Hediff comp that sets the hediff's severity based on how various genetic requirements. This will not work with any other hediff comp that sets or changes severity
      - [Severity by Mental State](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Mental-State) : Hediff comp that sets the hediff's severity based on whether or not the pawn is drafted, undrafted, or in specific mental states. This will not work with any other hediff comp that sets or changes severity
      - [Severity Per Day by Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-Per-Day-by-Genes) : Hediff comp that increases the hediff's severity based on how various genetic requirements
      - [Spawn Age Limiter Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Age-Limiter) : Gene class that allows you to force any pawn that gains or spawns with the gene to have their age set to a random value in a range if they are out of the desired age range. Ageless is patched with this class by default, but that can be disabled with the settings
      - [Temporary Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Temporary-Genes) : Hediff comp that adds genes temporarily based on the severity. Multiple gene sets can be made to cause the hediff to give genes based on various situations
      - [Thoughts About Water](https://github.com/KonradHeinser/EBSGFramework/wiki/Thoughts-About-Water) : ThoughtWorker that can be tied to traits or genes that sets stage based on nearby water
      - [Thought Multiplying Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Thought-Multiplying-Genes) : Adds extension stuff for thoughts to receive multipliers to their values based on the pawn's genes
      - [Various Explosion Hediff Comps](https://github.com/KonradHeinser/EBSGFramework/wiki/Various-Explosion-Hediff-Comps) : Create hediffs that cause explosions when the pawn dies, is damaged, or damages something. All types use the same options, so they are all on the same page

    - Updates
      - [Equip Restrict](https://github.com/KonradHeinser/EBSGFramework/wiki/Equipment-Restricting) expanded to include options for stopping pawns from equipping all equipment, all weapons, or all apparel
      - Expanded [Biome Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Biome-Genes) to include options for amazing biomes, great biomes, terrible biomes, and abysmal biomes


---

 - January 14, 2024
    - Added [Multiple Lives](https://github.com/KonradHeinser/EBSGFramework/wiki/Multiple-Lives) : Hediff comp that allows you to create a reviving pawn with options for how many lives they have, how the pawn regains a lost life, if applicable, and how long it takes for them to get back up
    - Expanded [Opinions About Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Opinions-About-Genes) to be able to create xenophiles/xenophobes
    - Added [Offset Needs Ability](https://github.com/KonradHeinser/EBSGFramework/wiki/Offset-Needs-Ability) : Ability comp that offsets the need level of all need defs you specify. Includes option for multiplying specific offsets by a stat value
    - Added [Biome Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Biome-Genes) : Genes that offset needs and add hediffs based on what biome the pawn is in. Also includes options for water near the pawn (while in a map) and effects while it's raining
    - Bug Fix for [Skill Changing Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Skill-Changing-Genes). They now take effect a couple seconds after spawning to ensure other stuff is taken care of first, like gene randomizers

 - January 11, 2024: Major update of various parts
    - New things
      - [Burst Attacks](https://github.com/KonradHeinser/EBSGFramework/wiki/Burst-Attacks) : I know a lot of mods have created abilities that create explosions around the caster, but for this ability comp I went a bit further and went through every single option explosions can have, and added nodes to customize the explosion
      - [Ingestible Dependency Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Ingestible-Dependency-Genes) : Create dependency on any ingestible things. This accepts both thing defs and thing categories, and will check ingredient lists (if enabled) to see if a meal the pawn consume happens to fit the criteria
      - [Faction Bond](https://github.com/KonradHeinser/EBSGFramework/wiki/Faction-Bond) : Sets the severity to be equal to the number of people in the faction on the current map that have the hediff. Doesn't work with anything else that changes hediff severity for obvious reasons
      - [Long Distance Teleport](https://github.com/KonradHeinser/EBSGFramework/wiki/Long-Distance-Teleport) : An upgraded version of the vanilla farskip that replaces the Royalty hard-code with more customization options, from the effecters and sounds to creating a maximum distance and navigator free teleportation
      - [Love the Caster](https://github.com/KonradHeinser/EBSGFramework/wiki/Love-the-Caster) : Works similar to word of love, but only makes the target feel opinions about the caster
      - [Opinions About Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Opinions-About-Genes) : Makes it so everyone feels specific emotions about the carrier of a gene/genes
      - [Severity by Nearby Pawns](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Nearby-Pawns) : Sets the severity based on the number of nearby pawns. Can be customized to only include humans, only include player pawns, and only include non-player pawns
      - [Skill Changing Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Skill-Changing-Genes) : Create genes that alter the passion and level of skills you choose, or completely random ones. This allows for skill changes to be added directly to individual genes so you don't have to rely on the template system

    - Updates
      - [Blood Drain](https://github.com/KonradHeinser/EBSGFramework/wiki/Blood-Drain) can be psychic. This can be added to the comp the same way it would be added to any other ability comp
      - [Dynamic Resource Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Dynamic-Resource-Genes) gains a cost factor stat (for CompProperties_AbilityResourceCost), and a passive regeneration/drain stat (attached to the main gene)
      - [Give Multiple Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Multiple-Hediffs) can be psychic. The psychic effects can be applied globally like normal ability comps, or on specific hediff sets
      - [Hediff Adder](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-Adder) is extended to include all gene classes added by the framework, including hive genes and additional fertility by age. It is built directly into those classes, so nothing new needs to occur to use the hediff adder
      - [Gene Randomizer](https://github.com/KonradHeinser/EBSGFramework/wiki/Gene-Randomizer) gains removeHediffAfterwards (Default True). When set to false, the hediff in question will try to stick around after creating genes. Should only be set to false if there are other purposes for the hediff that can't be satisfied by adding multiple hediffs

---

 - December 25, 2023 : [Hediff Adder](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-Adder) now can work with Hemogenic Drain genes(with a special class), and both the initial DRG gene, and any drain genes they use
 - December 21, 2023 : [Hediff While Moving](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-While-Moving) gained severity fade options
 - December 17, 2023 : [Hediff While Moving](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-While-Moving) gained severity stuff
 - December 16, 2023 : Official release