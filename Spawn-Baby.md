This page is currently a work-in-progress. 

---

This example creates a special type of tree that starts uncontrollably creating a bunch of hussar babies shortly after it finishes growing completely, and a related ability that spawns said tree:

```
    <ThingDef ParentName="DeciduousTreeBase">
        <defName>EBSG_HussarTree</defName>
        <label>hussar tree</label>
        <description>Murder tree.</description>
        <tickerType>Normal</tickerType>
        <graphicData>
          <texPath>Things/Plant/TreeOak</texPath>
          <graphicClass>Graphic_Random</graphicClass>
          <shadowData>
            <volume>(0.2, 0.35, 0.13)</volume>
            <offset>(-0.03,0,-0.44)</offset>
          </shadowData>
        </graphicData>
        <statBases>
          <Beauty>2</Beauty>
          <BeautyOutdoors>2</BeautyOutdoors>
        </statBases>
        <plant>
          <growDays>30</growDays>
          <leaflessGraphicPath>Things/Plant/TreeOak_Leafless</leaflessGraphicPath>
          <immatureGraphicPath>Things/Plant/TreeOak_Immature</immatureGraphicPath>
          <harvestWork>1400</harvestWork>
          <harvestTag />
          <harvestYield>40</harvestYield>
          <wildClusterWeight>0</wildClusterWeight>
        </plant>
        <comps>
            <li Class="EBSGFramework.CompProperties_SpawnBaby">
                <completionTicks>100</completionTicks>
                <maxTotalSpawn>10</maxTotalSpawn>
                <spawnPerCompletion>1~3</spawnPerCompletion>
                <staticXenotype>Hussar</staticXenotype>
            </li>
        </comps>
    </ThingDef>

    <AbilityDef>
        <defName>EBSG_MakeHussarTree</defName>
        <label>make hussar tree</label>
        <description>There was a description here.</description>
        <iconPath>UI/Abilities/Resurrect</iconPath>
        <aiCanUse>False</aiCanUse>
        <jobDef>CastAbilityOnThingWithoutWeaponInterruptible</jobDef>
        <cooldownTicksRange>100</cooldownTicksRange>
        <canUseAoeToGetTargets>False</canUseAoeToGetTargets>
        <displayGizmoWhileUndrafted>True</displayGizmoWhileUndrafted>
        <disableGizmoWhileUndrafted>False</disableGizmoWhileUndrafted>
        <hostile>false</hostile>
        <verbProperties>
            <verbClass>Verb_CastAbility</verbClass>
            <warmupTime>1</warmupTime>
            <range>24.9</range>
            <targetParams>
                <canTargetPawns>False</canTargetPawns>
                <canTargetBuildings>False</canTargetBuildings>
                <canTargetLocations>True</canTargetLocations>
                <canTargetPlants>False</canTargetPlants>
            </targetParams>
        </verbProperties>
        <comps>
            <li Class="EBSGFramework.CompProperties_AbilityCreateItems">
                <thingPattern>
                    <li>
                        <thing>EBSG_HussarTree</thing>
                        <count>1</count>
                    </li>
                </thingPattern>
            </li>
        </comps>
    </AbilityDef>
```