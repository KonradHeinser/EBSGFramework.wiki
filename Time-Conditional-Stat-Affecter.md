This gene conditional stat affecter causes stat changes based on the time of the day:

```
        <conditionalStatAffecters>	
            <li Class="EBSGFramework.ConditionalStatAffecter_MapCondition">
                <label>label</label>
                <statFactors>

                </statFactors>
                <statOffsets>

                </statOffsets>
                <minPartOfDay>0</minPartOfDay>
                <maxPartOfDay>1</maxPartOfDay>
            </li>
        </conditionalStatAffecters>
```

- label : A label to override the default
 - minPartOfDay : Default (0) : Minimum % of the day that needs to have progressed to use the ability. For example, if this is 0.5 and maxPartOfDay remains at 1, then this would be active in the afternoon and early night
 - maxPartOfDay : Default (1) : Maximum % of the day that needs to have progressed to use the ability. For example, if this is 0.5 and minPartOfDay remains at 0, then this would be active in the late night and morning hours