This gene conditional stat affecter causes stat changes when a pawn's health capacities meet the specified conditions. For those familiar with the [Ability Validator](https://github.com/KonradHeinser/EBSGFramework/wiki/Ability-Validator), it uses the same method as casterNeedLevels:

```
        <conditionalStatAffecters>	
            <li Class="EBSGFramework.ConditionalStatAffecter_Needs">
                <label>label</label>
                <statFactors>

                </statFactors>
                <statOffsets>

                </statOffsets>
                <needLevels>
                    <li>
                    </li>
                </needLevels>
            </li>
        </conditionalStatAffecters>
```

- label : A label to override the default. The default is generic, so it is recommended to include this
- needLevels : Special list of items that check the pawn's needs
  - need : The need to check for
  - minNeedLevel : Default (0) : Minimum % for it to be valid
  - maxNeedLevel : Default (1) : Maximum % for it to be valid
