This gene conditional stat affecter causes stat changes when the pawn's health capacities meet the specified conditions. For those familiar with the [Ability Validator](https://github.com/KonradHeinser/EBSGFramework/wiki/Ability-Validator), it uses the same method as casterCapLimiters:

```
        <conditionalStatAffecters>	
            <li Class="EBSGFramework.ConditionalStatAffecter_Capacities">
                <label>label</label>
                <statFactors>

                </statFactors>
                <statOffsets>

                </statOffsets>
                <capLimiters>
                    <li>
                    </li>
                </capLimiters>
            </li>
        </conditionalStatAffecters>
```

- label : A label to override the default. The default is generic, so it is recommended to include this
- capLimiters : Special list of items that check the pawn's capacities
  - capacity : The PawnCapacityDef to check for
  - minCapValue : Default (0) : The minimum level required. 1 is 100%
  - maxCapValue : Default (9999) : The maximum level the cap can be at