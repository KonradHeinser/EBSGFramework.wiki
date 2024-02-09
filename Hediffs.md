Most of these hediff comps were made to be attached to genes I've made sometimes with the HediffAdder class, and sometimes with an add hediff ability, but they can be used for any hediff with comps.

  - [Create Other Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Create-Other-Hediffs) : Adds and progresses new hediffs on the pawn when thresholds are passed
  - [Give Abilities at Severities](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Abilities-at-Severities) : Gives abilities based on hediff severity
  - [Give Hediffs to Non-Allies](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Hediffs-to-Non%E2%80%90Allies) : Version of give hediffs in an area around the pawn to only the pawns in a hostile faction
  - [Gene Randomizer](https://github.com/KonradHeinser/EBSGFramework/wiki/Gene-Randomizer) : Randomly picks a set of genes that are specified in the hediffComp
  - [Hediff on Kill](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-on-Kill) : Creates another hediff whenever the pawn kills something. Has customization options for what counts as something to kill for this comp
  - [Hediff While Moving](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-While-Moving) : Throws hediffs on the pawn based on whether they are moving or not. Has separate lists for moving and not moving
  - [Multiple Lives](https://github.com/KonradHeinser/EBSGFramework/wiki/Multiple-Lives) : Hediff comp that allows you to create a reviving pawn with options for how many lives they have, how the pawn regains a lost life, if applicable, and how long it takes for them to get back up
 - [Remove/Damage Parts](https://github.com/KonradHeinser/EBSGFramework/wiki/Remove-or-Damage-Parts) : Removes or damages specific parts
 - [Severity Per Day by Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-Per-Day-by-Genes) : Increases the hediff's severity based on how various genetic requirements
 - [Temporary Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Temporary-Genes) : Adds genes temporarily based on the severity. Multiple gene sets can be made to cause the hediff to give genes based on various situations
 - [Tiered Regeneration](https://github.com/KonradHeinser/EBSGFramework/wiki/Tiered-Regeneration) : Gives injury repair/part regrowth based on hediff severity
 - [Various Explosion Hediff Comps](https://github.com/KonradHeinser/EBSGFramework/wiki/Various-Explosion-Hediff-Comps) : Create hediffs that cause explosions when the pawn dies, is damaged, or damages something. All types use the same options, so they are all on the same page


---

 - Severity Setters : All of these hediff comps set the hediff severity statically, which makes them not really work with each other, or any other hediff comp that sets or changes severity:

   - [Faction Bond](https://github.com/KonradHeinser/EBSGFramework/wiki/Faction-Bond) : Sets the severity to be equal to the number of people in the faction on the current map that have the hediff
   - [Severity by Age](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Age) : Sets the hediff's severity based on how old the pawn is. Includes some normalization options to handle some things having very different lifespans
   - [Severity by Colony Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Colony-Genes) : Sets the hediff's severity based on how many allies on the map/in the caravan meet the genetic requirements
   - [Severity by Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Genes) : Hediff comp that sets the hediff's severity based on how various genetic requirements
   - [Severity by Mental State](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Mental-State) : Hediff comp that sets the hediff's severity based on whether or not the pawn is drafted, undrafted, or in specific mental states
   - [Severity by Nearby Pawns](https://github.com/KonradHeinser/EBSGFramework/wiki/Severity-by-Nearby-Pawns) : Sets the severity based on the number of viable nearby pawns
