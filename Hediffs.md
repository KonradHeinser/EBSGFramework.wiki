Most of these hediff comps were made to be attached to genes I've made sometimes with the HediffAdder class, and sometimes with an add hediff ability, but they can be used for any hediff with comps.

- [Aging Hediff](https://github.com/KonradHeinser/EBSGFramework/wiki/Aging-Hediff) : Changes the pawn's age over time for however long the hediff is attached
- [Alter Xenotype (Hediff)](https://github.com/KonradHeinser/EBSGFramework/wiki/Alter-Xenotype-(Hediff)) : Override or merge the pawn's xenotype with another
- [Attach Mote](https://github.com/KonradHeinser/EBSGFramework/wiki/Attach-Mote) : Attaches a mote to a pawn
- [Create Items (Hediff)](https://github.com/KonradHeinser/EBSGFramework/wiki/Create-Items-(Hediff)) : Creates new items at the interval when severity conditions are met, or on removal of the hediff and/or death of the pawn
- [Create Other Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Create-Other-Hediffs) : Adds and progresses new hediffs on the pawn when thresholds are passed
- [Damage on Removal](https://github.com/KonradHeinser/EBSGFramework/wiki/Damage-on-Removal) : Deals damage to the pawn when it's removed
- [Damage Over Time](https://github.com/KonradHeinser/EBSGFramework/wiki/Damage-Over-Time) : Deals damage to the pawn for the duration of the hediff with various options for what to hit, and how to hit it
- [Destroy on Death](https://github.com/KonradHeinser/EBSGFramework/wiki/Destroy-on-Death) : Destroys the body on death, with an optional thing replacer and added death sound. Intended more as a catch for having nothing else that exists that fits the desired purpose. If you have a usable alternative, stick with that
- [Display Severity](https://github.com/KonradHeinser/EBSGFramework/wiki/Display-Severity) : Display the severity directly under the description with some prepend and/or append text to make it easier to display certain bits of information (i.e. charges left, % progress, etc)
- [Flip Gender Periodically](https://github.com/KonradHeinser/EBSGFramework/wiki/Flip-Gender-Periodically) : Causes gender to periodically flip between male and female
- [Gender by Age](https://github.com/KonradHeinser/EBSGFramework/wiki/Gender-by-Age-Hediff) : Hediff comp version of [Gender by Age](https://github.com/KonradHeinser/EBSGFramework/wiki/Gender-by-Age-Genes)
- [Gene Randomizer](https://github.com/KonradHeinser/EBSGFramework/wiki/Gene-Randomizer) : Randomly picks a set of genes that are specified in the hediffComp
- [Give Abilities at Severities](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Abilities-at-Severities) : Gives abilities based on hediff severity
- [Give Hediff to Killer](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Hediff-to-Killer) : Attempt to give a hediff to another pawn upon being killed
- [Give Hediffs to Non-Allies](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Hediffs-to-Non%E2%80%90Allies) : Version of give hediffs in an area around the pawn to only the pawns in a hostile faction
- [Give Other Hediff Periodically](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Other-Hediff-Periodically) : Regularly gives, or attempts to give, another hediff on a set interval
- [Hediff on Kill](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-on-Kill) : Creates another hediff whenever the pawn kills something. Has customization options for what counts as something to kill for this comp
- [Hediff While Moving](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-While-Moving) : Throws hediffs on the pawn based on whether they are moving or not. Has separate lists for moving and not moving
- [Hediffs on Removal](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediffs-on-Removal) : Creates other hediffs when the attached hediff is removed
- [Hediffs While Drafted](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediffs-While-Drafted) : Apply other hediffs based on whether or not the pawn is drafted
- [Hediffs While in Severity Ranges](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediffs-While-in-Severity-Ranges) : Add other hediffs to the pawn while the hediff is at certain severity levels. Unlike [Create Other Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Create-Other-Hediffs), these hediffs are deleted the moment the comp's hediff leave the severity range
- [Hemogen on Kill](https://github.com/KonradHeinser/EBSGFramework/wiki/Hemogen-on-Kill) : While severity is at specified levels, gain hemogen every time the pawn kills something within range
- [Hemogen Regeneration](https://github.com/KonradHeinser/EBSGFramework/wiki/Hemogen-Regeneration) : Offsets hemogen over time
- [Make Hediff Invisible at Stage](https://github.com/KonradHeinser/EBSGFramework/wiki/Invisible-at-Stage)
- [Modular Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Modular-Hediffs) : Hediff stuff that allows you to make hediffs that can be installed and uninstalled with items
- [Multiple Lives](https://github.com/KonradHeinser/EBSGFramework/wiki/Multiple-Lives) : Allows you to create a reviving pawn with options for how many lives they have, how the pawn regains a lost life, if applicable, and how long it takes for them to get back up
- [Name Color Hediff](https://github.com/KonradHeinser/EBSGFramework/wiki/Name-Color-Hediff) : Changes the color of a pawn's name, similar to how mental breaks change name color
- [Remove at Severities](https://github.com/KonradHeinser/EBSGFramework/wiki/Remove-at-Severities) : Removes the hediff when the severity is over a specified value or within the specified range(s)
- [Remove/Damage Parts](https://github.com/KonradHeinser/EBSGFramework/wiki/Remove-or-Damage-Parts) : Removes or damages specific parts
- [Remove on Faction Change](https://github.com/KonradHeinser/EBSGFramework/wiki/Remove-on-Faction-Change) : Removes the hediff if the pawn's faction changes. Mostly intended to hand situations where hediffs are supposed to be on hostile pawns, and you want to make sure that player pawns don't have the same effect
- [Remove When Damaged](https://github.com/KonradHeinser/EBSGFramework/wiki/Remove-When-Damaged) : Removes the hediff when the pawn is damaged. Has options for restricting what kind of damage qualifies and how much must be taken before the hediff is removed
- [Severity Change per Attack](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-Change-per-Attack) : Change the hediff's severity every time the pawn attacks based on the criteria set
- [Severity Change When Hit](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-Change-When-Hit) : Alters severity when the pawn is hit assuming conditions are met
- [Severity Per Day by Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-Per-Day-by-Genes) : Increases the hediff's severity based on how various genetic requirements
- [Severity per Interval by Terrain](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-Per-Interval-By-Terrain) : Expanded version of vanilla's HediffCompProperties_Pollution that can check the terrain the pawn is standing on
- [Shield Hediff](https://github.com/KonradHeinser/EBSGFramework/wiki/Shield-Hediff) : Variant of the vanilla shield comp that is attached to a hediff instead of equipment
- [Skill Change Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Skill-Change-Hediff) : Change the pawn's skills for the duration of the hediff similar to how [Skill Changing Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Skill-Changing-Genes) changes skills
- [Spawn Humanlike](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Humanlike) : Spawns humanlikes at certain intervals, on removal, and/or on death. Includes option for starting development stage, and min/max severity
- [Spawn Pawn Kind on Removal](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Pawn-Kind-on-Removal) : Spawns pawns when it's removed
- [Temporary Faction](https://github.com/KonradHeinser/EBSGFramework/wiki/Temporary-Faction) : Changes the pawn's faction until the hediff is removed
- [Temporary Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Temporary-Genes) : Adds genes temporarily based on the severity. Multiple gene sets can be made to cause the hediff to give genes based on various situations
- [Temporary Ideology](https://github.com/KonradHeinser/EBSGFramework/wiki/Temporary-Ideology) : Changes the pawn's ideology until the hediff is removed
- [Temporary Relation](https://github.com/KonradHeinser/EBSGFramework/wiki/Temporary-Relation) : Adds a relation to the pawn and/or the hediff's target until the hediff is removed
- [Terrain Cost Override](https://github.com/KonradHeinser/EBSGFramework/wiki/Terrain-Cost-Override) : Set how much a specific terrain type costs to a pawn, or set a universal one that applies to all terrains not included. Only the first applicable hediff applies to the pawn, but specific terrain overrides can be locked behind things like hediffs
- [Tiered Regeneration](https://github.com/KonradHeinser/EBSGFramework/wiki/Tiered-Regeneration) : Gives injury repair/part regrowth based on hediff severity
- [Various Explosion Hediff Comps](https://github.com/KonradHeinser/EBSGFramework/wiki/Various-Explosion-Hediff-Comps) : Create hediffs that cause explosions when the pawn dies, is damaged, or damages something. All types use the same options, so they are all on the same page


---

### Severity Setters

 - Severity Setters : All of these hediff comps set the hediff severity statically, which makes them not really work with each other, or any other hediff comp that sets or changes severity:
   - [Faction Bond](https://github.com/KonradHeinser/EBSGFramework/wiki/Faction-Bond) : Sets the severity to be equal to the number of people in the faction on the current map that have the hediff
   - [Severity by Age](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Age) : Sets the hediff's severity based on how old the pawn is. Includes some normalization options to handle some things having very different lifespans
   - [Severity by Colony Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Colony-Genes) : Sets the hediff's severity based on how many allies on the map/in the caravan meet the genetic requirements
   - [Severity by Colony Wealth](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Colony-Wealth) : Sets the hediff's severity based on the wealth of the colony
   - [Severity by Equipped](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Equipped) : Sets the hediff's severity based off of the apparel and/or weapon the pawn has equipped
   - [Severity by Gender](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Gender) : Sets the hediff's severity based on gender
   - [Severity by Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Genes) : Sets the hediff's severity based on how various genetic requirements
   - [Severity by Light Level](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Light-Level) : Use a light level curve to set the severity of the hediff
   - [Severity by Map](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Map) : Sets the severity based on whether the pawn is on a map or not, with some options for setting specific severities when they are in an ambush/camp, in a pocket map, or in a player map
   - [Severity by Mental State](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Mental-State) : Sets the hediff's severity based on whether or not the pawn is drafted, undrafted, or in specific mental states
   - [Severity by Nearby Pawns](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Nearby-Pawns) : Sets the severity based on the number of viable nearby pawns
   - [Severity by Need Level](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Need-Level) : Severity Setter that sets severity based on the current level of a need
   - [Severity by Other Hediff Severities](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Other-Hediff-Severities) : Sets the severity based on the severity of other hediffs it's told to check
   - [Severity by Time of Day](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Time-of-Day) : Use a curve to assign severity based on progress through day
   - [Severity When Downed](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-When-Downed) : Changes the severity when the pawn is downed, with an option for also having a specific severity when they are not