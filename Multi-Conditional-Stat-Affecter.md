This conditional can check a wide variety of conditions all at the same time. This should only be used if you need to use multiple conditionals at the same time, and neither the [Pawn Multi](https://github.com/KonradHeinser/EBSGFramework/wiki/Pawn-Multi-Conditional-Stat-Affecter) nor the [Map Multi](https://github.com/KonradHeinser/EBSGFramework/wiki/Map-Multi-Conditional-Stat-Affecter) contain all the conditions you want to use:

```
        <conditionalStatAffecters>	
            <li Class="EBSGFramework.ConditionalStatAffecter_Multi">
                <label>label</label>
                <statFactors>

                </statFactors>
                <statOffsets>

                </statOffsets>
            </li>
        </conditionalStatAffecters>
```

- label : A label to override the default. The default is generic, so it is recommended to include this
- defaultActive : Default (True) : If the pawn isn't spawned or in a map, this determines whether to apply the stat changes or not, assuming all the pawn based conditions are met

---

### Pawn based conditions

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

---

### Map based conditions

- minPartOfDay : Default (0) : Minimum % of the day that needs to have progressed to use the ability. For example, if this is 0.5 and maxPartOfDay remains at 1, then this would be active in the afternoon and early night
- maxPartOfDay : Default (1) : Maximum % of the day that needs to have progressed to use the ability. For example, if this is 0.5 and minPartOfDay remains at 0, then this would be active in the late night and morning hours
- inPollution : Default (False) : If True, the cell that the pawn is standing on must be polluted for the condition to pass
- notInPollution : Default (False) : If True, the cell that the pawn is standing on must be unpolluted for the condition to pass

- minLightLevel : Default (0) : The minimum light % the pawn needs to stand in
- maxLightLevel : Default (1) : The maximum light % the pawn needs to stand in
- minTemp : Default (-9999) : The minimum temperature the pawn needs to be exposed to for this condition to pass
- maxTemp : Default (9999) : The maximum temperature the pawn can to be exposed to for this condition to pass

- anyWater : Default (False) : Causes this to be active whenever the pawn is standing in any non-hated water terrain. If both this and anyNonWater remain False then only the terrains list determines if this is active
- anyNonWater : Default (False) : Causes this to be active whenever the pawn is standing in any non-hated non-water terrain. If both this and anyNonWater remain False then only the terrains list determines if this is active
- terrains : A list of TerrainDefs to check for. Whether this causes the condition to become active or not is based on hateTerrains
- hateTerrains : Default (False) : This changes what occurs when the pawn is standing on one of the listed terrains. If it remains False, then the conditional will be active when the pawn is standing on one of the terrains or meets the anyWater/anyNonWater condition if one of those is true. When True, the conditional will only be active when the pawn is not standing on one of the listed terrains and meets the anyWater/anyNonWater condition if one of those is true
  - This set up makes it easier to utilize anyWater and anyNonWater. When hateTerrains is False while you have anyWater set to True, you only need to list non-water TerrainDefs because any water terrains will be automatically included in the list. If hateTerrains is True while you're using anyWater, then you can list any water TerrainDefs that you don't want included to limit what is allowed

- conditions : A list of ConditionDefs to check for
- forbiddenConditions : Default (False) : When False, the stat affecter is only active while at least one of the conditions is active. If set to True, it will be active as long as none of the listed conditions are active

- checkRoof : Default (True) : While True, if the pawn is under a roof then they always pass maximum rain/snow rate checks, and automatically fail minimum checks
- minimumRainRate : Default (0) : Requires the map's active WeatherDef a rain rate above this
- maximumRainRate : Default (9999) : Requires the map's active WeatherDef has a rain rate below this
- minimumSnowRate : Default (0) : Requires the map's active WeatherDef has a snow rate above this
- maximumSnowRate : Default (9999) : Requires the map's active WeatherDef has a snow rate below this

- weathers : A list of WeatherDefs to check for
- forbiddenWeathers : Default (False) : When False, the stat affecter is only active while at least one of the weathers is active. If set to True, it will be active as long as none of the listed weathers are active