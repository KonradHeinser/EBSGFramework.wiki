This gene conditional stat affecter causes stat changes based on the current season:

```
        <conditionalStatAffecters>	
            <li Class="EBSGFramework.ConditionalStatAffecter_Time">
                <label>label</label>
                <statFactors>

                </statFactors>
                <statOffsets>

                </statOffsets>
                <seasons>

                </seasons>
            </li>
        </conditionalStatAffecters>
```

- label : A label to override the default
- seasons : A list of valid seasons for this ability to be usable. The options are Spring, Summer, Fall, Winter, PermanentSummer, and PermanentWinter. Summer includes both normal Summer and PermanentSummer, and Winter checks for both Winter and PermanentWinter. However, PermanentSummer and PermanentWinter do not check for their temporary variants