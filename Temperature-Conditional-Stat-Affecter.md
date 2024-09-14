This gene conditional stat affecter causes stat changes when the pawn is standing in certain temperatures:

```
        <conditionalStatAffecters>	
            <li Class="EBSGFramework.ConditionalStatAffecter_Temperature">
                <label>label</label>
                <statFactors>

                </statFactors>
                <statOffsets>

                </statOffsets>
                <minTemp>-9999</minTemp>
                <maxTemp>9999</maxTemp>
                <defaultActive>False</defaultActive>
            </li>
        </conditionalStatAffecters>
```

- label : A label to override the default
- minTemp : Default (-9999) : The minimum temperature the pawn needs to be exposed to for this condition to pass
- maxTemp : Default (9999) : The maximum temperature the pawn can to be exposed to for this condition to pass
- defaultActive : Default (False) : If the pawn isn't spawned or in a map, this determines whether to apply the stat changes or not. It is generally recommended to make this the same as forbiddenConditions