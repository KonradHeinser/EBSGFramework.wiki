

---

This example creates a special type of tree that starts uncontrollably creating a bunch of hussar babies shortly after it finishes growing completely, and a related ability that spawns said tree:

```
    <ThingDef ParentName="DeciduousTreeBase">
        <defName>EBSG_HussarTree</defName>
        <label>hussar tree</label>
        <description>A hardwood tree. Oaks take a long time to grow, but their wood is so strong that 'oak' is used as a metaphor for strength across many cultures.</description>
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
```