This comp causes the pawn to gain/lose hemogen over time while conditions are met. Your comp will look something like this:

```
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_HemogenPerHour">
            </li>
        </comps>
```

These are the tags available

 - hemogenPerHour : Default (0) : The amount of hemogen to provide per hour. A value of 0.1 translates to 10 in the game

 - minSeverity : Default (0) : Minimum severity the parent needs to activate this effect
 - maxSeverity : Default (99999) : Minimum severity the parent can have to activate this effect

 - minHemogen : Default (0) : Minimum amount of hemogen needed to activate this effect
 - maxHemogen : Default (1) : Maximum amount of hemogen allowed to activate this effect
 - removeWhenLimitsPassed : Default (False) : If true, remove this hediff if minHemogen or maxHemogen is passed

---
