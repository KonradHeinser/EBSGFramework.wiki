This hediff comp adds other hediffs to the pawn while the hediff is at certain severity levels. Unlike [Create Other Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Create-Other-Hediffs), added hediffs are deleted the moment this one's severity leave the severity range. The basic comp looks like this:


```
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_HediffWhileInSeverityRange">
                <hediffsAtSeverities>
                    <li>
                        <hediff>InsertHediffDefNameHere</hediff>
                    </li>
                </hediffsAtSeverities>
            </li>
        </comps>
```

hediffsAtSeverities is a list of items that will require a new item for each hediff you want to add. Any number of new li's can be added to accomplish your goal. Each of the li's has the following options:
 - hediff : The HediffDef to check for
 - minSeverity : Default (0) : The minimum severity this hediff can have to be able add new hediff
 - maxSeverity : Default (9999) : The maximum severity this hediff can have to be able add new hediff

---

Very simplistic example which just gives the low hediff after HighAndLow is added, then replaces it with the high hediff not long after due to severity per day being so high

```
    <HediffDef ParentName="EBSG_TestHediffBase">
        <defName>HighAndLow</defName>
        <label>high and low</label>
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_HediffWhileInSeverityRange">
                <hediffsAtSeverities>
                    <li>
                        <hediff>Low</hediff>
                        <maxSeverity>1.999</maxSeverity>
                    </li>
                    <li>
                        <hediff>High</hediff>
                        <minSeverity>2</minSeverity>
                    </li>
                </hediffsAtSeverities>
            </li>
            <li Class="HediffCompProperties_SeverityPerDay">
                <severityPerDay>10</severityPerDay>
            </li>
        </comps>
    </HediffDef>

    <HediffDef>
        <defName>High</defName>
        <label>high</label>
        <description>high</description>
    </HediffDef>

    <HediffDef>
        <defName>Low</defName>
        <label>low</label>
        <description>low</description>
    </HediffDef>
```