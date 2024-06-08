The Gatherer Spot comp (not to be confused with vanilla's Gather Spot comp), allows a spot to be designated which colonists can use as a central point for looking around the area to magically find the things you specify. These spots also have special placeworkers available to restrict where they can be placed, if so desired.

I had to put this page on a temporary hold due to IRL stuff. I'll be putting more explanations here when I get back to it. For now, the examples are all I have.

### Basic Options and Work Giving

### Giving Options Conditions

### Conditions for Building Placement

---

These two example contain most of the things available with this comp. If you plan on using them as a more direct reference for your own spots, please remember that these ones are only set up to check for vanilla terrains, so you may need to make additional compatibility patches.

The first example is a "gold panning spot", which must be placed next to any water's edge that is not an ocean, and must be placed on or next to soil, rich soil, or sand. After spending some time wandering around in the nearby water, the pawn has a 10% chance to find 1-10 gold.

The second example showcases a more complex gatherer's spot, where the spot is placed on a "beach" of some sort (by the ocean, on a river bank, or the "beach" of a pond/lake) and the available finds become based on what terrain is nearby. If close to both an ocean and a river, all of them become available, thus increasing the chance of finding some wood. This also contains an example of the other way to make a chance for "failure", as wood found by the non-oceanic water has a 50% chance of picking a number below 1, which results in nothing being made.

Both examples also include their work givers, both in this case using the "crafting" work type, and job defs that dictate what string is displayed on the pawn's info card. Remember that the JobDef is optional, as this framework will just default to its own JobDef if a specific one is not referenced in the work giver.

```
    <ThingDef ParentName="BuildingBase">
        <defName>EBSG_GoldPanningSpot</defName>
        <label>gold panning spot</label>
        <description>Designates a spot for panning gold. The spot in question needs to be a location adjacent to shallow moving water, and must be placed on or next to soil/sand that can be used to easily embed tools with minimal risk of losing them.</description>
        <graphicData>
            <texPath>Things/Building/Production/CraftingSpot</texPath>
            <graphicClass>Graphic_Single</graphicClass>
        </graphicData>
        <altitudeLayer>FloorEmplacement</altitudeLayer>
        <statBases>
            <WorkToBuild>0</WorkToBuild>
        </statBases>
        <rotatable>false</rotatable>
        <scatterableOnMapGen>false</scatterableOnMapGen>
        <useHitPoints>False</useHitPoints>
        <designationCategory>Production</designationCategory>
        <passability>Standable</passability>
        <placeWorkers>
            <li>EBSGFramework.PlaceWorker_GathererTerrain</li>
        </placeWorkers>
        <comps>
            <li Class="CompProperties_Forbiddable" />
            <li Class="EBSGFramework.CompProperties_GathererSpot">
                <nearbyWaterTilesNeeded>2</nearbyWaterTilesNeeded>
                <focusWanderInWater>True</focusWanderInWater>
                <nearbyTerrainsNeeded>
                    <li>
                        <li> <!--Can't be near an ocean-->
                            <terrain>WaterOceanShallow</terrain>
                            <count>0</count>
                            <maxDistance>5</maxDistance>
                        </li>
                    </li>
                    <li> <!--Needs to be on or next to certain types of terrain-->
                        <li>
                            <terrain>Soil</terrain>
                            <count>1</count>
                            <maxDistance>0.9</maxDistance>
                        </li>
                        <li>
                            <terrain>SoilRich</terrain>
                            <count>1</count>
                            <maxDistance>0.9</maxDistance>
                        </li>
                        <li>
                            <terrain>Sand</terrain>
                            <count>1</count>
                            <maxDistance>0.9</maxDistance>
                        </li>
                    </li>
                </nearbyTerrainsNeeded>
                <options> <!--Has a 10% chance to find 1-10 gold-->
                    <li>
                        <weight>9</weight>
                    </li>
                    <li>
                        <thing>Gold</thing>
                        <amountOnFind>1~10</amountOnFind>
                    </li>
                </options>
            </li>
        </comps>
        <building>
            <sowTag>SupportPlantsOnly</sowTag>
            <canPlaceOverImpassablePlant>false</canPlaceOverImpassablePlant>
            <ai_chillDestination>false</ai_chillDestination>
            <artificialForMeditationPurposes>false</artificialForMeditationPurposes>
        </building>
        <designationHotKey>Misc11</designationHotKey>
    </ThingDef>

    <JobDef>
        <defName>EBSG_GoldPanning</defName>
        <driverClass>EBSGFramework.JobDriver_Gatherer</driverClass>
        <reportString>Panning for goooolllddd</reportString>
        <allowOpportunisticPrefix>true</allowOpportunisticPrefix>
    </JobDef>

    <WorkGiverDef>
        <defName>EBSG_GoldPanning</defName>
        <label>pan at gold panning spot</label>
        <giverClass>EBSGFramework.WorkGiver_Gatherer</giverClass>
        <workType>Crafting</workType>
        <priorityInType>200</priorityInType>
        <verb>pan</verb>
        <gerund>panning at</gerund>
        <requiredCapacities>
            <li>Manipulation</li>
        </requiredCapacities>
        <prioritizeSustains>true</prioritizeSustains>
        <modExtensions>
            <li Class="EBSGFramework.EBSGExtension">
                <relatedThing>EBSG_GoldPanningSpot</relatedThing>
                <relatedJob>EBSG_GoldPanning</relatedJob>
            </li>
        </modExtensions>
    </WorkGiverDef>
```

```
    <ThingDef ParentName="BuildingBase">
        <defName>BeachForagingSpot</defName>
        <label>beach foraging spot</label>
        <description>Designates a spot for foraging along the beachside, finding random materials as the pawn goes along.</description>
        <graphicData>
            <texPath>Things/Building/Production/CraftingSpot</texPath>
            <graphicClass>Graphic_Single</graphicClass>
        </graphicData>
        <altitudeLayer>FloorEmplacement</altitudeLayer>
        <statBases>
            <WorkToBuild>0</WorkToBuild>
        </statBases>
        <rotatable>false</rotatable>
        <scatterableOnMapGen>false</scatterableOnMapGen>
        <useHitPoints>False</useHitPoints>
        <designationCategory>Production</designationCategory>
        <passability>Standable</passability>
        <placeWorkers>
            <li>EBSGFramework.PlaceWorker_GathererTerrain</li>
        </placeWorkers>
        <comps>
            <li Class="CompProperties_Forbiddable" />
            <li Class="EBSGFramework.CompProperties_GathererSpot">
                <nearbyWaterTilesNeeded>3</nearbyWaterTilesNeeded> <!--Used in addition to the below water requirement to minimize the chance that it's not just one randomly generated bit of water-->
                <maxWaterDistance>5</maxWaterDistance>
                <gatherRadius>5</gatherRadius>
                <nearbyTerrainsNeeded> <!--A list of options that are required.-->
                    <li>
                        <li> <!--Designates type of terrain it needs to be in. This is picking between one of the types of sand.-->
                            <terrain>Sand</terrain>
                            <count>1</count>
                            <maxDistance>0</maxDistance>
                        </li>
                        <li>
                            <terrain>SoftSand</terrain>
                            <count>1</count>
                            <maxDistance>0</maxDistance>
                        </li>
                    </li>
                    <li> <!--This requires specific types of nearby water to ensure something can be gathered-->
                        <li>
                            <terrain>WaterOceanShallow</terrain>
                            <count>1</count>
                            <maxDistance>5</maxDistance>
                        </li>
                        <li>
                            <terrain>WaterShallow</terrain>
                            <count>1</count>
                            <maxDistance>5</maxDistance>
                        </li>
                        <li>
                            <terrain>WaterMovingShallow</terrain>
                            <count>1</count>
                            <maxDistance>5</maxDistance>
                        </li>
                    </li>
                </nearbyTerrainsNeeded>
                <options>
                     <!--nearbyTerrainsNeeded on the options is still in relation to the building itself, these just allow for more specific situations involving specific types of water or the specific terrain the thing is sitting near.-->
                    <li>
                        <amountOnFind>1~2</amountOnFind> <!--Always finds at least 1-->
                        <thing>WoodLog</thing>
                        <nearbyTerrainsNeeded>
                            <li>
                                <li> <!--Only findable near an ocean-->
                                    <terrain>WaterOceanShallow</terrain>
                                    <count>1</count>
                                    <maxDistance>5</maxDistance>
                                </li>
                            </li>
                        </nearbyTerrainsNeeded>
                    </li>
                    <li>
                        <amountOnFind>1</amountOnFind> <!--Unlike the driftwood, this always succeeds-->
                        <thing>Steel</thing>
                        <nearbyTerrainsNeeded>
                            <li>
                                <li> <!--Only findable near ponds and rivers-->
                                    <terrain>WaterShallow</terrain>
                                    <count>1</count>
                                    <maxDistance>5</maxDistance>
                                </li>
                                <li>
                                    <terrain>WaterMovingShallow</terrain>
                                    <count>1</count>
                                    <maxDistance>5</maxDistance>
                                </li>
                            </li>
                        </nearbyTerrainsNeeded>
                    </li>
                    <li>
                        <amountOnFind>-1~2</amountOnFind><!--How many to generate, with values zero and below being duds. In this case, there's only a 50% chance to find something when this is picked-->
                        <thing>WoodLog</thing>
                        <nearbyTerrainsNeeded>
                            <li>
                                <li> <!--Only findable near ponds and rivers-->
                                    <terrain>WaterShallow</terrain>
                                    <count>1</count>
                                    <maxDistance>5</maxDistance>
                                </li>
                                <li>
                                    <terrain>WaterMovingShallow</terrain>
                                    <count>1</count>
                                    <maxDistance>5</maxDistance>
                                </li>
                            </li>
                        </nearbyTerrainsNeeded>
                    </li>
                </options>
            </li>
        </comps>
        <building>
            <sowTag>SupportPlantsOnly</sowTag>
            <canPlaceOverImpassablePlant>false</canPlaceOverImpassablePlant>
            <ai_chillDestination>false</ai_chillDestination>
            <artificialForMeditationPurposes>false</artificialForMeditationPurposes>
        </building>
        <designationHotKey>Misc11</designationHotKey>
    </ThingDef>

    <JobDef>
        <defName>ShoreForaging</defName>
        <driverClass>EBSGFramework.JobDriver_Gatherer</driverClass>
        <reportString>Foraging around TargetA.</reportString>
        <allowOpportunisticPrefix>true</allowOpportunisticPrefix>
    </JobDef>

    <WorkGiverDef>
        <defName>ShoreForaging</defName>
        <label>forage at beach foraging spot</label>
        <giverClass>EBSGFramework.WorkGiver_Gatherer</giverClass>
        <workType>Crafting</workType>
        <priorityInType>200</priorityInType>
        <verb>gorage</verb>
        <gerund>foraging at</gerund>
        <requiredCapacities>
            <li>Manipulation</li>
        </requiredCapacities>
        <prioritizeSustains>true</prioritizeSustains>
        <modExtensions>
            <li Class="EBSGFramework.EBSGExtension">
                <relatedThing>BeachForagingSpot</relatedThing>
                <relatedJob>ShoreForaging</relatedJob>
            </li>
        </modExtensions>
    </WorkGiverDef>
```