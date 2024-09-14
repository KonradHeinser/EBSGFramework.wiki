This gene conditional stat affecter causes stat changes when the rain and/or snow rates are within certain levels:

```
        <conditionalStatAffecters>	
            <li Class="EBSGFramework.ConditionalStatAffecter_MapCondition">
                <label>label</label>
                <statFactors>

                </statFactors>
                <statOffsets>

                </statOffsets>
                <checkRoof>True</checkRoof>
                <minimumRainRate>0</minimumRainRate>
                <maximumRainRate>9999</maximumRainRate>
                <minimumSnowRate>0</minimumSnowRate>
                <maximumSnowRate>9999</maximumSnowRate>
                <defaultActive>False</defaultActive>
            </li>
        </conditionalStatAffecters>
```

- label : A label to override the default. The default is generic, so it is recommended to include this
- checkRoof : Default (True) : While True, if the pawn is under a roof then they always pass maximum rain/snow rate checks, and automatically fail minimum checks
- minimumRainRate : Default (0) : Requires the map's active WeatherDef a rain rate above this
- maximumRainRate : Default (9999) : Requires the map's active WeatherDef has a rain rate below this
- minimumSnowRate : Default (0) : Requires the map's active WeatherDef has a snow rate above this
- maximumSnowRate : Default (9999) : Requires the map's active WeatherDef has a snow rate below this
- defaultActive : Default (False) : If the pawn isn't spawned or in a map (or the map doesn't have a weather manager for some reason), this determines whether to apply the stat changes or not