This gene conditional stat affecter causes stat changes when the pawn is standing in certain light levels:

```
        <conditionalStatAffecters>	
            <li Class="EBSGFramework.ConditionalStatAffecter_Light">
                <label>label</label>
                <statFactors>

                </statFactors>
                <statOffsets>

                </statOffsets>
                <minLightLevel></minLightLevel>
                <maxLightLevel></maxLightLevel>
            </li>
        </conditionalStatAffecters>
```

- label : A label to override the default
- minLightLevel : Default (0) : The minimum light % the pawn needs to stand in
- maxLightLevel : Default (1) : The maximum light % the pawn needs to stand in