This hediff comp takes the results of HediffCompProperties_SeverityPerDay, and multiplies it by a stat value:

```
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_SeverityPerDayByStat">
            </li>
        </comps>
```

All of the options in this are the same as HediffCompProperties_SeverityPerDay, but with two new additions, stat and limits:
- severityPerDay : Default (0) : The base severity change over the span of a day
- severityPerDayRange : Default (0~0) : A range of values to pick from when deciding the base severity. This is added to the severityPerDay if both are used
- mechanitorFactor : Default (0) : A multiplier on the severity change when Biotech is active and the pawn is a mechanitor
- showDaysToRecover : Default (False) : Shows an approximation of how many days it will take to recover, assuming the rate doesn't change, in the tooltip
- showHoursToRecover : Default (False) : Shows an approximation of how many hours it will take to recover, assuming the rate doesn't change, in the label
- minAge : Default (0) : The minimum age the pawn must be for the severity to change
- stat : The StatDef to multiply the severity change by
- limits : Default (-9999999~9999999) : The limits on how much the final severity can change

---

This example causes the pawn to heal slower. Their recovery speed is based on injury healing factor, with the slowest recovery rate at 50% or lower injury healing factor, and the fastest recovery being essentially limitless:

```
    <HediffDef>
        <defName>HealthDrain</defName>
        <label>health drain</label>
        <description>.</description>
        <hediffClass>HediffWithComps</hediffClass>
        <stages>
            <li>
                <statFactors>
                    <InjuryHealingFactor>0.95</InjuryHealingFactor>
                    <ImmunityGainSpeed>0.95</ImmunityGainSpeed>
                </statFactors>
                <multiplyStatChangesBySeverity>True</multiplyStatChangesBySeverity>
            </li>
        </stages>
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_SeverityPerDayByStat">
                <severityPerDay>-1</severityPerDay>
                <showDaysToRecover>True</showDaysToRecover>
                <stat>InjuryHealingFactor</stat>
                <limits>-999999~-0.5</limits>
            </li>
        </comps>
    </HediffDef>
```