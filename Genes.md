Despite genes being the main thing I work with, and being part of the framework's title, this is probably the most simple section in the wiki. Not all of these use special gene classes, so it's possible to use some of these in genes that require classes.

  - [Abilities From Other Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Abilities-From-Other-Genes) : Genes that grant abilities based on certain genes that the pawn does or does not have
  - [Additional Fertility by Age](https://github.com/KonradHeinser/EBSGFramework/wiki/Additional-Fertility-By-Age) : Adds an additional multiplier to fertility based on more curves. Read [Fertility by Age](https://github.com/KonradHeinser/EBSGFramework/wiki/Fertility-By-Age) first
 - [Biome Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Biome-Genes)
 - [Coma Rest Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Coma-Rest-Genes) : Create genes similar to deathrest
 - [Conflicting Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Conflicting-Genes) : Tag in the EBSG Extension which allows for making genes conflict with specific genes without making a dedicated exclusion tag
 - [Customizable Bloodclotting](https://github.com/KonradHeinser/EBSGFramework/wiki/Customizable-Bloodclotting) : Create bloodclotting variants with different intervals and tend quality than the normal one
 - [Dynamic Resource Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Dynamic-Resource-Genes) : Create basic resource genes similar to the Hemogenic one without having to learn C#
 - [Fertility by Age](https://github.com/KonradHeinser/EBSGFramework/wiki/Fertility-By-Age) : Makes it so the pawn uses these curves for their fertility instead of the normal one. HAR compatibility is unknown
 - [Genetic Romance Chance](https://github.com/KonradHeinser/EBSGFramework/wiki/Genetic-Romance-Chance) : Multiplies the chances of a pawn romancing another by specified stats
 - [Hediff Adder](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-Adder) : Class for adding hediffs that I made after encountering a major issue with VFE's
 - [Hediffs at Age](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediffs-at-Age) : While the gene is active the pawn gains specific hediffs based on their age
 - [Hide Inactive](https://github.com/KonradHeinser/EBSGFramework/wiki/Hide-Inactive) : Allows for hiding individual genes when they are inactive, or for making xenotypes hide their inactive genes, either in bulk or just the hair and/or skin color genes
 - [Hive Mind Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Hive-Mind-Genes) : Create hive minds that apply various hediffs based on the roles found in the hive
 - [Inactive at Age](https://github.com/KonradHeinser/EBSGFramework/wiki/Inactive-at-Age) : When the pawn passes the specified age the gene become inactive
 - [Ingestible Dependency Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Ingestible-Dependency-Genes) : Create dependency on any ingestible thing. This accepts both thing defs and thing categories, and will check ingredient lists (if enabled) to see if a meal the pawn consume happens to fit the criteria
 - [Mutating Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Mutating-Genes) : Genes that alter a pawn's genes shortly after landing. These act as a lesser version of the hediff comp [Gene Randomizer](https://github.com/KonradHeinser/EBSGFramework/wiki/Gene-Randomizer)
 - [Removed at Age](https://github.com/KonradHeinser/EBSGFramework/wiki/Remove-at-Age) : When the pawn passes the specified age the gene is removed
 - [Skill Changing Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Skill-Changing-Genes) : Create genes that alter the passion and level of skills you choose, or completely random ones. This allows for skill changes to be added directly to individual genes so you don't have to rely on the template system
 - [Spawn Age Limiter](https://github.com/KonradHeinser/EBSGFramework/wiki/Spawn-Age-Limiter) : Forces any pawn that gains or spawns with the gene to have their age set to a random value in a range if they are out of the desired age range. Ageless is patched with this class by default, but that can be disabled with the settings
 - [Vanishing Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Vanishing-Gene) : Simple gene comp that makes the gene remove itself after 30 ticks. Not much use, but I was amused by the idea when I made it

[Conditional Stat Affecters](https://github.com/KonradHeinser/EBSGFramework/wiki/Conditional-Stat-Affecters)
- [Capacity](https://github.com/KonradHeinser/EBSGFramework/wiki/Capacity-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active based on the pawn's capacities, like sight
- [Hediff](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active based on the hediffs the pawn currently has
- [Gene](https://github.com/KonradHeinser/EBSGFramework/wiki/Gene-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active based on other genes the pawn has
- [Light](https://github.com/KonradHeinser/EBSGFramework/wiki/Light-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active based on the light level of the area around the pawn
- [Map Condition Conditional Stat Affecter](https://github.com/KonradHeinser/EBSGFramework/wiki/Map-Condition-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active based on the current map condition (i.e. psychic drone, eclipse, heat wave, cold snap, etc)
- [Map Multi](https://github.com/KonradHeinser/EBSGFramework/wiki/Map-Multi-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active when a variety of conditions are met. This should only be used when no other conditional can be used, as this is slightly more performance consuming than normal conditionals. This only covers conditions that only relate to the area around the pawn (i.e. light levels, temperature, time, etc), but won't check stuff related to the pawn themselves (i.e. hediffs, skills, genes, etc) 
- [Multi](https://github.com/KonradHeinser/EBSGFramework/wiki/Multi-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active when a variety of conditions are met. This should only be used when no other conditional can be used, as this is slightly more performance consuming than normal conditionals
- [Need](https://github.com/KonradHeinser/EBSGFramework/wiki/Need-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active based on need levels of the pawn
- [Pawn Multi](https://github.com/KonradHeinser/EBSGFramework/wiki/Pawn-Multi-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active when a variety of conditions are met. This should only be used when no other conditional can be used, as this is slightly more performance consuming than normal conditionals. This only covers conditions that only relate to the pawn themselves (i.e. hediffs, skills, genes, etc), without being able to check the area around them (i.e. light levels, temperature, time, etc)
- [Rain/Snow Rate](https://github.com/KonradHeinser/EBSGFramework/wiki/Rain-and-Snow-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active when the map has the right rain and/or snow rate rate
- [Skill](https://github.com/KonradHeinser/EBSGFramework/wiki/Skill-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active based on the pawn's skllls
- [Temperature](https://github.com/KonradHeinser/EBSGFramework/wiki/Temperature-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active based on the temperature of the area around the pawn
- [Time](https://github.com/KonradHeinser/EBSGFramework/wiki/Time-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active based on the time of day
- [Weather](https://github.com/KonradHeinser/EBSGFramework/wiki/Weather-Conditional-Stat-Affecter) : Causes the stat factors/offsets to only be active based on the current weather of the map

---

## [The EBSG Recorder](https://github.com/KonradHeinser/EBSGFramework/wiki/EBSG-Recorder)

In some cases, there are more minor things that this framework may offer for adding things to various other lists to get recorded properly. For example, the vanilla C# code for checking for bloodfeeders only actually checks for the bloodfeeder gene specifically, meaning if you want to make your own variant, you would normally need to do a harmony patch for bloodfeeder revering pawns to revere your bloodfeeder variant, along with other things. 

Any time I find a situation like that to rectify, the EBSG Recorder will come in use. All this does is accept lists of genes, and with a single patch operation add you can add your own genes to the list to use whatever feature that list is intended to provide.