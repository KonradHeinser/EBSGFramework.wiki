This ability comp allows you to set up abilities that can only be used in certain conditions. This can check various things, from the conditions on the caster's map, the caster themselves, and the target. The basic comp looks like this:

```
        <comps>
            <li Class="EBSGFramework.CompProperties_AbilityAbilityValidator">
            </li>
        </comps>
```

There are two options that allow you to alter when the gizmo is usable/visible
- disableGizmo : Default (True) : Checks the caster conditions, and if any of them fail then the gizmo is unusable. Generally recommended to leave this as true
- hideGizmo : Default (False) : Hides the gizmo when it's disabled
- noMessage : Default (False) : Prevents the message from popping up when the player clicks on an invalid pawn or the AI fails mid-cast. Unfortunately, due to the way that Ludeon coded abilities, you'll need to set this to True if you do have an enemy AI that can cast this ability, and said ability is likely to be cast be multiple pawns at once

---

These are the options for checking the conditions on the caster's map:
 - minPartOfDay : Default (0) : Minimum % of the day that needs to have progressed to use the ability. For example, if this is 0.5 and maxPartOfDay remains at 1, then the ability is only usable in afternoon and early night
 - maxPartOfDay : Default (1) : Maximum % of the day that needs to have progressed to use the ability. For example, if this is 0.5 and minPartOfDay remains at 0, then the ability is only usable in late night and morning

 - minimumRainRate : Default (0) : Requires the map's active WeatherDef a rain rate above this
 - maximumRainRate : Default (9999) : Requires the map's active WeatherDef has a rain rate below this
 - minimumSnowRate : Default (0) : Requires the map's active WeatherDef has a snow rate above this
 - maximumSnowRate : Default (9999) : Requires the map's active WeatherDef has a snow rate below this
 - checkRoofForRainSnowRate : Default (False) : When set to true, the ability can't be cast if the pawn is under a roof and needs some rain, and will be able to ignore max snow/rain when under a roof

 - requireOneOfWeather : List of WeatherDefs that allow the ability to be used
 - forbiddenWeather : List of WeatherDefs that prevent the ability from being used
 - requireOneOfCondition : List of GameConditionDefs that allow the ability to be used
 - forbiddenMapConditions : List of GameConditionDefs that prevent the ability from being used

---

Caster checking tags:
 - casterRoof : Default (NoCheck) : Checks the roofing above the caster's head, if there is any. The options are NoRoof, NoThickRoof, AnyRoof, and ThickRoof
 - minCasterLightLevel : Default (0) : Minimum light level in the area the pawn is standing in
 - maxCasterLightLevel : Default (1) : Maximum light level in the area the pawn is standing in

 - casterHasAnyOfHediffs : List of HediffDefs that the pawn requires at least one of for the ability to be usable
 - casterHasAllOfHediffs : List of HediffDefs that the pawn needs to have all of for the ability to be usable
 - casterHasNoneOfHediffs : List of HediffDefs that prevent casting if the pawn has any of them

 - casterCapLimiters : Special list of items that check the pawn's capacities
   - capacity : The PawnCapacityDef to check for
   - minCapValue : Default (0) : The minimum level required. 1 is 100%
   - maxCapValue : Default (9999) : The maximum level the cap can be at
 - casterSkillLimiters : Special list of items that check the pawn's skills
   - skill : The SkillDef to check for
   - minLevel : Default (0) : The lowest skill level required
   - maxLevel : Default (20) : The maximum level the skill can be at
 - casterStatLimiters : Special list of items that check the pawn's stats
   - stat : The StatDef to check for
   - minStatValue : Default (0) : The minimum stat value required for the ability to be usable
   - maxStatValue : Default (99999) : The maximum stat value the stat can be at
 - casterNeedLevels : Special list of items that cause the ability to only work if all needs are in their specified ranges (min 0 to max 1)
   - need : The need to check for
   - minNeedLevel : Default (0)
   - maxNeedLevel : Default (1)

- validCasterFactions : List of FactionDefs that the caster must be part of. It is generally recommended to have disableGizmo and hideGizmo set to true when using this
- forrbiddenCasterFactions : List of FactionDefs that the caster cannot be a part of. It is generally recommended to have disableGizmo and hideGizmo set to true when using this

---

Target checking tags:
 - targetRoof : Default (NoCheck) : Checks the roofing above the caster's head, if there is any. The options are NoRoof, NoThickRoof, AnyRoof, and ThickRoof
 - minTargetLightLevel : Default (0) : Minimum light level in the area the target is standing in
 - maxTargetLightLevel : Default (1) : Maximum light level in the area the target is standing in
 - minBodySize : Default (0) : Minimum body size the target needs to have for the ability to be usable
 - maxBodySize : Default (999) : Maximum body size the target can be for the ability to be usable

 - targetHasAnyOfHediffs : List of HediffDefs that the target requires at least one of for the ability to be usable
 - targetHasAllOfHediffs : List of HediffDefs that the target needs to have all of for the ability to be usable
 - targetHasNoneOfHediffs : List of HediffDefs that prevent casting if the target has any of them

 - targetIsOneOfXenotype : List of XenotypeDefs that can be targeted. Doesn't work so well with the gene options due to how xenotypes are handled
 - targetIsNoneOfXenotype : List of XenotypeDefs that cannot be targeted. Ideally a specific gene would be used in place of this due to how inheritance and xenotypes are handled, but this can be used if you only want certain groups of pawns with the gene to be immune

 - targetHasAnyOfGenes : List of GeneDefs that the target requires at least one of for the ability to be usable
 - targetHasAllOfGenes : List of GeneDefs that the target needs to have all of for the ability to be usable
 - targetHasNoneOfGenes : List of GeneDefs that prevent casting if the target has any of them

 - targetCapLimiters : Special list of items that check the target's capacities
   - capacity : The PawnCapacityDef to check for
   - minCapValue : Default (0) : The minimum level required. 1 is 100%
   - maxCapValue : Default (9999) : The maximum level the cap can be at
 - targetSkillLimiters : Special list of items that check the target's skills
   - skill : The SkillDef to check for
   - minLevel : Default (0) : The lowest skill level required
   - maxLevel : Default (20) : The maximum level the skill can be at
 - targetStatLimiters : Special list of items that check the target's stats
   - stat : The StatDef to check for
   - minStatValue : Default (0) : The minimum stat value required for the ability to be usable
   - maxStatValue : Default (99999) : The maximum stat value the stat can be at
 - targetNeedLevels : Special list of items that cause the ability to only work if all needs are in their specified ranges (min 0 to max 1)
   - need : The need to check for
   - minNeedLevel : Default (0)
   - maxNeedLevel : Default (1)


- targetGroup : Restricts the ability to cover only those who fit into certain categories (usually faction based). The options are Player, NonPlayer, Hostiles, and NoFaction. Hostiles goes by Rimworld's definition, so usually it only covers opposing factions or immediate threats

- validTargetFactions : List of FactionDefs that the target must be part of. It is generally recommended to have disableGizmo and hideGizmo set to true when using this
- forrbiddenTargetFactions : List of FactionDefs that the target cannot be a part of. It is generally recommended to have disableGizmo and hideGizmo set to true when using this

---

IMPORTANT NOTE: I have yet to find a reliable way to figure out when a certain stat is disabled, so please make sure that any stat checks you do are on stats that have neverDisabled set to true. The Rimworld code is set up to just throw errors any time a disabled stat is retrieved

---

These are examples from SHG - Just the Radiomancer. The first one is impossible to cast on pawns that have the radiomancer gene (a prerequisite for the cellular destabilization gene), and the second one is impossible to cast on pawns that already have the related hediff

```
    <AbilityDef>
        <defName>SHG_Radiomancer_CellularDestabilization</defName>
        <label>cellular destabilization</label>
        <description>There was a description here.</description>
        <iconPath>Radiomancer/Decay/Gene_Radiomancer_CellularDestabilization</iconPath>
        <jobDef>CastAbilityOnThingWithoutWeaponInterruptible</jobDef>
        <aiCanUse>True</aiCanUse>
        <cooldownTicksRange>100</cooldownTicksRange>
        <hostile>true</hostile>
        <verbProperties>
            <verbClass>Verb_CastAbility</verbClass>
            <warmupTime>1</warmupTime>
            <range>10</range>
        </verbProperties>
        <comps>
            <li Class="EBSGFramework.CompProperties_AbilityAbilityValidator">
                <targetHasNoneOfGenes>
                    <li>SHG_Archetypes_Radiomancer</li>
                </targetHasNoneOfGenes>
            </li>
            <li Class="CompProperties_AbilityGiveHediff">
                <compClass>CompAbilityEffect_GiveHediff</compClass>
                <hediffDef>SHG_Radiomancer_CellularDestabilization</hediffDef>
            </li>
            <li Class="EBSGFramework.CompProperties_AbilityResourceCost">
                <resourceCost>0.20</resourceCost>
                <mainResourceGene>SHG_Archetypes_Radiomancer</mainResourceGene>
            </li>
        </comps>
    </AbilityDef>

    <AbilityDef>
        <defName>SHG_Radiomancer_LimitlessPotential</defName>
        <label>limitless potential</label>
        <description>There was a description here.</description>
        <iconPath>Radiomancer/Emission/Gene_Radiomancer_LimitlessPotential</iconPath>
        <displayGizmoWhileUndrafted>True</displayGizmoWhileUndrafted>
        <disableGizmoWhileUndrafted>False</disableGizmoWhileUndrafted>
        <jobDef>CastAbilityOnThingWithoutWeaponInterruptible</jobDef>
        <aiCanUse>True</aiCanUse>
        <cooldownTicksRange>100</cooldownTicksRange>
        <hostile>false</hostile>
        <verbProperties>
            <verbClass>Verb_CastAbility</verbClass>
            <warmupTime>1</warmupTime>
            <range>10</range>
            <targetParams>
                <canTargetSelf>True</canTargetSelf>
                <canTargetBuildings>False</canTargetBuildings>
                <canTargetMechs>False</canTargetMechs>
                <canTargetAnimals>False</canTargetAnimals>
            </targetParams>
        </verbProperties>
        <comps>
            <li Class="EBSGFramework.CompProperties_AbilityAbilityValidator">
                <targetHasNoneOfHediffs>
                    <li>SHG_Radiomancer_LimitlessPotential</li>
                </targetHasNoneOfHediffs>
            </li>
            <li Class="EBSGFramework.CompProperties_AbilityGiveMultipleHediffs">
                <hediffsToGive>
                    <li><hediffDef>SHG_Radiomancer_LimitlessPotential</hediffDef></li>
                    <li><hediffDef>SHG_EverEvolving_Enlightenment</hediffDef></li>
                </hediffsToGive>
            </li>
            <li Class="EBSGFramework.CompProperties_AbilityResourceCost">
                <resourceCost>0.1</resourceCost>
                <mainResourceGene>SHG_Archetypes_Radiomancer</mainResourceGene>
            </li>
        </comps>
    </AbilityDef>
```