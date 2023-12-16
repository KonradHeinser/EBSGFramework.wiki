By this point I am going to assume that you have gone through the considerable work of setting up all your basic resource gene stuff, and now you're looking for something like the hemogen pack to give the pawn a resource, or remove it if having too much is a bad thing. Well, first you're going to want to get an ingestible item set up. This could even be a copy of the hemogen pack if you really wanted, as long as the outcome doer is removed. Now, add all this code inside your ingestible tag.

```
            <outcomeDoers>
                <li Class="EBSGFramework.IngestionOutcomeDoer_OffsetResource">
                    <offset>0.2</offset>
                    <mainResourceGene>InsertResourceDefNameHere</mainResourceGene>
                </li>
            </outcomeDoers>
```

Now that I think about it, that doesn't have as much impact when I'm not dramatically switching slides or turning a camera. 

All that separates a resource pack from any other food item is those 6 lines of code, 4 if you already have another ingestion outcome. If you want pawns to look for this item whenever they are low on resource (doesn't currently work for automatically trying to lower the resource), make sure to add the Thing's DefName to the resource packs list on your main resource gene.

Full adapted code of example radiation pack for Superhero Genes
```
    <ThingDef>
        <defName>SHG_RadiationPack</defName>
        <label>radiation pack</label>
        <description>A package of unstable energetic materials in a specialized container that prevents spoilage.</description>
        <category>Item</category>
        <thingClass>ThingWithComps</thingClass>
        <drawerType>MapMeshOnly</drawerType>
        <useHitPoints>true</useHitPoints>
        <healthAffectsPrice>false</healthAffectsPrice>
        <selectable>true</selectable>
        <stackLimit>10</stackLimit>
        <tickerType>Rare</tickerType>
        <possessionCount>5</possessionCount>
        <socialPropernessMatters>true</socialPropernessMatters>
        <alwaysHaulable>true</alwaysHaulable>
        <pathCost>14</pathCost>
        <allowedArchonexusCount>-1</allowedArchonexusCount>
        <resourceReadoutPriority>Last</resourceReadoutPriority>
        <drawGUIOverlay>true</drawGUIOverlay>
        <graphicData>
            <texPath>Things/Item/Resource/HemogenPack</texPath>
            <graphicClass>Graphic_StackCount</graphicClass>
            <drawSize>0.85</drawSize>
        </graphicData>
        <statBases>
            <MaxHitPoints>60</MaxHitPoints>
            <DeteriorationRate>5</DeteriorationRate>
            <Mass>0.50</Mass>
            <Flammability>0.7</Flammability>
            <Nutrition>0.1</Nutrition>
            <Beauty>0</Beauty>
            <MarketValue>5</MarketValue>
        </statBases>
        <thingCategories>
            <li>Drugs</li>
        </thingCategories>
        <ingestible>
            <foodType>Fluid</foodType>
            <preferability>DesperateOnly</preferability>
            <canAutoSelectAsFoodForCaravan>false</canAutoSelectAsFoodForCaravan>
            <ingestSound>HemogenPack_Consume</ingestSound>
            <outcomeDoers>
                <li Class="SuperHeroGenesBase.IngestionOutcomeDoer_OffsetResource">
                    <offset>0.2</offset>
                    <mainResourceGene>SHG_Archetypes_Radiomancer</mainResourceGene>
                </li>
            </outcomeDoers>
        </ingestible>
        <comps>
            <li Class="CompProperties_Forbiddable"/>
        </comps>
    </ThingDef>
```