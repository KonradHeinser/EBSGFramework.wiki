Most of these hediff comps were made to be attached to genes I've made sometimes with the HediffAdder class, and sometimes with an add hediff ability, but they can be used for any hediff with comps.

  - [Create Other Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Create-Other-Hediffs) : Adds and progresses new hediffs on the pawn when thresholds are passed
  - [Give Abilities at Severities](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Abilities-at-Severities) : Gives abilities based on hediff severity
  - [Give Hediffs to Non-Allies](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Hediffs-to-Non%E2%80%90Allies) : Version of give hediffs in an area around the pawn to only the pawns in a hostile faction
  - [Gene Randomizer](https://github.com/KonradHeinser/EBSGFramework/wiki/Gene-Randomizer) : Randomly picks a set of genes that are specified in the hediffComp
  - [Hediff While Moving](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-While-Moving) : Throws hediffs on the pawn based on whether they are moving or not. Has separate lists for moving and not moving
  - [Multiple Lives](https://github.com/KonradHeinser/EBSGFramework/wiki/Multiple-Lives) : Hediff comp that allows you to create a reviving pawn with options for how many lives they have, how the pawn regains a lost life, if applicable, and how long it takes for them to get back up
 - [Remove/Damage Parts](https://github.com/KonradHeinser/EBSGFramework/wiki/Remove-or-Damage-Parts) : Removes or damages specific parts
 - [Tiered Regeneration](https://github.com/KonradHeinser/EBSGFramework/wiki/Tiered-Regeneration) : Gives injury repair/part regrowth based on hediff severity

---

 - Severity Setters : All of these hediff comps set the hediff severity statically, which makes them not work well with each other, or any other hediff comp that sets or changes severity:
   - [Faction Bond](https://github.com/KonradHeinser/EBSGFramework/wiki/Faction-Bond) : Sets the severity to be equal to the number of people in the faction on the current map that have the hediff
   - [Severity by Mental State](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Mental-State) : Hediff comp that sets the hediff's severity based on whether or not the pawn is drafted, undrafted, or in specific mental states. This will not work with any other hediff comp that sets or changes severity
   - [Severity by Nearby Pawns](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Nearby-Pawns) : Sets the severity based on the number of viable nearby pawns
