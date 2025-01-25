These are just generic stats created within the framework that can be attached anywhere that would normally mess with stats, from traits to hediffs to genes to some other stuff I'm sure. There's nothing special to do to use them. Stats with a minimum value that get a statFactor of 0 will only bring it as close to 0 as the minimum allows.

- [Pawn Stats](https://github.com/KonradHeinser/EBSGFramework/wiki/Pawn-Stats) : Various stats that pawns have that can be changed with things like genes, traits, hediffs, etc. Mechanitor Stats are on a separate page
- [Mechanitor Stats](https://github.com/KonradHeinser/EBSGFramework/wiki/Mechanitor-Stats) : Various stats a mechanitor has that alter the stats of their mechanoids
- [Thing Stats](https://github.com/KonradHeinser/EBSGFramework/wiki/Thing-Stats) : Various stats that can be attached to a Thing in the statBases to alter how it works (i.e. Change how much damage a weapon deals against humanoid foes)



---

### Stats for non-pawn things

These stats are for ThingDefs rather than pawns, meaning they are assigned using statBases instead of statOffsets/statFactors
 - EBSG_DamageFactor_Humanlike : Default (1) : Min (0.0001) : Multiplier on outgoing damage against humanlike targets
 - EBSG_DamageFactor_Dryad : Default (1) : Min (0.0001) : Multiplier on outgoing damage against dryad targets
 - EBSG_DamageFactor_Insect : Default (1) : Min (0.0001) : Multiplier on outgoing damage against insect targets
 - EBSG_DamageFactor_Animal : Default (1) : Min (0.0001) : Multiplier on outgoing damage against animal targets
 - EBSG_DamageFactor_Mechanoid : Default (1) : Min (0.0001) : Multiplier on outgoing damage against mechanoid targets
 - EBSG_DamageFactor_Entity : Default (1) : Min (0.0001) : Multiplier on outgoing damage against anomaly targets

---

---

General instructions for [Making Your Own Stats](https://github.com/KonradHeinser/EBSGFramework/wiki/Making-Your-Own-Stats)
