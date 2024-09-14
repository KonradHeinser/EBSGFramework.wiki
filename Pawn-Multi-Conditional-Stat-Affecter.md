This conditional can check various things related to the pawn themselves, like hediffs, genes, and skills. This should only be used if you need to use multiple conditionals at the same time:

```
        <conditionalStatAffecters>	
            <li Class="EBSGFramework.ConditionalStatAffecter_PawnMulti">
                <label>label</label>
                <statFactors>

                </statFactors>
                <statOffsets>

                </statOffsets>
            </li>
        </conditionalStatAffecters>
```

- label : A label to override the default. The default is generic, so it is recommended to include this

---

- capLimiters : Special list of items that check the pawn's capacities
  - capacity : The PawnCapacityDef to check for
  - minCapValue : Default (0) : The minimum level required. 1 is 100%
  - maxCapValue : Default (9999) : The maximum level the cap can be at

- needLevels : Special list of items that check the pawn's needs
  - need : The need to check for
  - minNeedLevel : Default (0) : Minimum % for it to be valid
  - maxNeedLevel : Default (1) : Maximum % for it to be valid

- skillLimiters : Special list of items that check the pawn's skills
  - skill : The SkillDef to check for
  - minLevel : Default (0) : The lowest skill level required
  - maxLevel : Default (20) : The maximum level the skill can be at

- anyOfHediffs : List of HediffDefs that the pawn requires at least one of for the condition to be met
- allOfHediffs : List of HediffDefs that the pawn needs to have all of for the condition to be met
- noneOfHediffs : List of HediffDefs that the pawn must have none of for the condition to be met

- anyOfGenes : List of GeneDefs that the pawn requires at least one of for the condition to be met
- allOfGenes : List of GeneDefs that the pawn needs to have all of for the condition to be met
- noneOfGenes : List of GeneDefs that the pawn must have none of for the condition to be met