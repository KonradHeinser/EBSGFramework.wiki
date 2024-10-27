

```
        <comps>
            <li Class="EBSGFramework.CompProperties_AbilityStopMentalNoPsychic">
                <exceptions><li>Jailbreaker</li></exceptions>
            </li>
        </comps>
```

---

This example from Expanded Biotech Style Abilities would "shoot" a needle that would end almost any mental break with a 100% success rate. mustHaveMentalState was set to False for it because it had other benefits that it would provide, which were cut for this example:

```
    <AbilityDef>
        <defName>EBSA_PacifyingNeedle</defName>
        <label>pacifying needle</label>
        <description>.</description>
        <casterMustBeCapableOfViolence>False</casterMustBeCapableOfViolence>
        <iconPath>EBSA/Gene_FireSpray</iconPath>
        <aiCanUse>False</aiCanUse>
        <hostile>False</hostile>
        <charges>6</charges>
        <cooldownPerCharge>True</cooldownPerCharge>
        <cooldownTicksRange>120000</cooldownTicksRange>
        <verbProperties>
            <verbClass>Verb_CastAbility</verbClass>
            <warmupTime>1</warmupTime>
            <range>19.9</range>
            <targetParams>
                <canTargetSelf>False</canTargetSelf>
                <canTargetMechs>False</canTargetMechs>
            </targetParams>
        </verbProperties>
        <statBases>
            <Ability_Duration>1000</Ability_Duration>
        </statBases>
        <comps>
            <li Class="EBSGFramework.CompProperties_AbilityStopMentalNoPsychic">
                <exceptions><li>Jailbreaker</li></exceptions>
                <mustHaveMentalState>False</mustHaveMentalState>
                <majorChance>1</majorChance>
                <extremeChance>1</extremeChance>
            </li>
        </comps>
    </AbilityDef>
```