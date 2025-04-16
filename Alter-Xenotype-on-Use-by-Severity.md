I'll be back


---

This example turns the user into a sanguophage. On the first use, the pawn becomes a bloodfeeder without ageless and deathless, but the next two uses give those genes to the pawn:

```
    <ThingDef ParentName="ResourceBase">
        <defName>SanguophageEvolution</defName>
        <label>sanguophage evolution</label>
        <description>A serum that turns the pawn into a sanguophage, with some genes missing until more are used.</description>
        <stackLimit>10</stackLimit>
        <graphicData>
            <texPath>Things/Item/Resource/DeathrestCapacitySerum</texPath>
            <graphicClass>Graphic_Single</graphicClass>
        </graphicData>
        <statBases>
            <MaxHitPoints>60</MaxHitPoints>
            <MarketValue>1000</MarketValue>
            <DeteriorationRate>5</DeteriorationRate>
            <Mass>0.50</Mass>
            <Flammability>0.7</Flammability>
        </statBases>
        <thingCategories>
            <li>Drugs</li>
        </thingCategories>
        <comps>
            <li Class="CompProperties_Usable">
                <useJob>UseArtifact</useJob>
                <useLabel>Use {0_label}</useLabel>
                <showUseGizmo>true</showUseGizmo>
            </li>
            <li Class="EBSGFramework.CompProperties_UseEffectAlterXenotypeByHediffSeverity">
                <hediff>SanguophageEvolution</hediff>
                <sendMessage>False</sendMessage>
                <prerequisites>
                    <hasNoneOfGenes> 
                        <!--All deathless pawns, sanguophage and non-sanguophage alike, can't use this item-->
                        <li>Deathless</li>
                    </hasNoneOfGenes>
                </prerequisites>
                <xenotypes>
                    <li>
                        <severity>1</severity>
                        <xenotype>Sanguophage</xenotype>
                        <removeGenes>
                            <li>Ageless</li>
                            <li>Deathless</li>
                        </removeGenes>
                        <!--Overrides the pawn's genes to be those of a sanguophage, then -->
                    </li>
                    <li>
                        <severity>2</severity>
                        <addGenes>
                            <li>Ageless</li>
                        </addGenes>
                        <!--Because this only adds a gene, gene changes from other sources will persist-->
                    </li>
                    <li>
                        <severity>3</severity>
                        <xenotype>Sanguophage</xenotype>
                        <!--Ensures the pawn is a true sanguophage
                        If other sources altered the pawn's genes between the 1st and 3rd use, those changes are overriden-->
                    </li>
                </xenotypes>
            </li>
            <li Class="CompProperties_UseEffectDestroySelf" />
        </comps>
        <thingSetMakerTags>
            <li>RewardStandardHighFreq</li>
        </thingSetMakerTags>
    </ThingDef>

    <HediffDef>
        <defName>SanguophageEvolution</defName>
        <label>sanguophage evolution</label>
        <description>This pawn is becoming closer to what a true sanguophage should be.</description>
        <everCurableByItem>false</everCurableByItem>
        <initialSeverity>1</initialSeverity>
        <hediffClass>HediffWithComps</hediffClass>
        <scenarioCanAdd>false</scenarioCanAdd>
        <stages>
            <li>
                <label>Bloodfeeder</label>
                <becomeVisible>false</becomeVisible>
            </li>
            <li>
                <minSeverity>2</minSeverity>
                <label>Bloodfeeder</label>
                <becomeVisible>false</becomeVisible>
            </li>
        </stages>
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_RemoveAtSeverities">
                <severity>3</severity>
            </li>
        </comps>
    </HediffDef>
```