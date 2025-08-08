This Ingestion Outcome Doer allows you to add and/or change the severity of the specified hediff. Unlike vanilla's IngestionOutcomeDoer_GiveHediff, this allows for negative severity change, and allows you to differentiate between initial and added severity. If you are familiar with the vanilla version of the comp, the only difference is that this one uses initialSeverity and severityChange in place of severity, and they default to 0 instead of initial severity:

```
            <outcomeDoers>
                <li Class="EBSGFramework.IngestionOutcomeDoer_AddOrAppendHediff">
                </li>
            </outcomeDoers>
```

These are the options available in the doer:
- hediffDef : The HediffDef to apply
- initialSeverity : Default (0) : The severity to give the hediff if a new one needs to be made. If left at 0, no hediff will be made. If set to -1, it will use the intialSeverity set in the HediffDef. If multiple items are consumed and this is not 0, the additional items increase the severity based on severityChange
- severityChange : Default (0) : If the pawn already has the hediffDef, this is the amount of severity added. In the event that multiple items are consumed, the change is multiplied by the count
- toleranceChemical : ChemicalDef that determines tolerance to the hediff. If the item isn't a drug, this can usually be ignored. This affects both initialSeverity and severityChange
- multiplyByGeneToleranceFactors : Default (False) : If there is a toleranceChemical, this allows genes to also alter the severity. This affects both initialSeverity and severityChange
- divideByBodySize : Default (False) : When set to true, both initialSeverity and severityChange are divided by the pawn's body size