Sleep caskets are a variation of the cryptosleep casket code that allows for a bit more flexibility in how what it does. For the most part, the xml is set up the exact same as the cryptosleep casket (I personally just copy pasted that to simplify the process of making my own tests), with only the main differences mentioned below. If any part of it doesn't make sense and isn't mentioned here, take a look at the vanilla cryptosleep casket as a reference

First up is the class, which is non-negotiable, and the extension, which is conditionally negotiable:

```
        <thingClass>EBSGFramework.Building_SleepCasket</thingClass>

        <modExtensions>
            <li Class="EBSGFramework.EBSGExtension">
            </li>
        </modExtensions>
```



---

This example creates a variation of the cryptosleep casket that generates power when a pawn with psychic sensitivity is inside, and requires regular food deliveries to keep the pawn suspended:

```
    <ThingDef ParentName="BuildingBase">
        <defName>EBSG_SleepCasket</defName>
        <label>sleep casket</label>
        <description>A self-powered casket designed to keep a person in a state of suspended animation as long as nutrtition is supplied periodically. Generates electricity based on the psychic sensitivity of the occupant.</description>
        <thingClass>EBSGFramework.Building_SleepCasket</thingClass>
        <containedPawnsSelectable>true</containedPawnsSelectable>
        <drawerType>MapMeshAndRealTime</drawerType>
        <graphicData>
            <texPath>Things/Building/Ship/ShipCryptosleepCasket</texPath>
            <graphicClass>Graphic_Multi</graphicClass>
            <drawSize>(1, 2)</drawSize>
            <shadowData>
                <volume>(0.83, 0.3, 1.7)</volume>
            </shadowData>
        </graphicData>
        <researchPrerequisites><li>Cryptosleep</li></researchPrerequisites>
        <altitudeLayer>Building</altitudeLayer>
        <passability>PassThroughOnly</passability>
        <pathCost>42</pathCost>
        <blockWind>true</blockWind>
        <fillPercent>0.5</fillPercent>
        <canOverlapZones>false</canOverlapZones>
        <statBases>
            <WorkToBuild>3200</WorkToBuild>
            <MaxHitPoints>250</MaxHitPoints>
            <Flammability>0.5</Flammability>
        </statBases>
        <tickerType>Normal</tickerType>
        <size>(1,2)</size>
        <designationCategory>Misc</designationCategory>
        <uiOrder>2050</uiOrder>
        <hasInteractionCell>true</hasInteractionCell>
        <interactionCellOffset>(1,0,0)</interactionCellOffset>
        <defaultPlacingRot>South</defaultPlacingRot>
        <building>
            <ai_chillDestination>false</ai_chillDestination>
            <destroySound>BuildingDestroyed_Metal_Small</destroySound>
            <fixedStorageSettings>
                <filter>
                    <categories>
                        <li>Foods</li>
                    </categories>
                    <specialFiltersToDisallow>
                        <li>AllowPlantFood</li>
                    </specialFiltersToDisallow>
                </filter>
            </fixedStorageSettings>
            <defaultStorageSettings>
                <filter>
                    <categories>
                        <li>Foods</li>
                    </categories>
                    <disallowedCategories>
                        <li>EggsFertilized</li>
                    </disallowedCategories>
                    <disallowedThingDefs>
                        <li>MealLavish</li>
                        <li>MealLavish_Veg</li>
                        <li>MealLavish_Meat</li>
                        <li>HemogenPack</li>
                        <li>Chocolate</li>
                    </disallowedThingDefs>
                </filter>
            </defaultStorageSettings>
        </building>
        <costList>
            <Steel>180</Steel>
            <Uranium>5</Uranium>
            <ComponentIndustrial>4</ComponentIndustrial>
            <ComponentSpacer>1</ComponentSpacer>
        </costList>
        <comps>
            <li Class="CompProperties_Explosive">
                <explosiveRadius>2.66</explosiveRadius>
                <explosiveDamageType>Flame</explosiveDamageType>
            </li>
            <li Class="CompProperties_EmptyStateGraphic">
                <graphicData>
                <texPath>Things/Building/Ship/ShipCryptosleepCasketOpenDoor</texPath>
                <graphicClass>Graphic_Multi</graphicClass>
                <drawSize>(1, 2)</drawSize>
                </graphicData>
            </li>
            <li Class="EBSGFramework.CompProperties_SleepCasketPower">
                <basePowerConsumption>-1000</basePowerConsumption>
                <transmitsPower>true</transmitsPower>
                <statFactors>
                    <li>PsychicSensitivity</li>
                </statFactors>
            </li>
        </comps>
        <placeWorkers>
            <li>PlaceWorker_PreventInteractionSpotOverlap</li>
        </placeWorkers>
        <inspectorTabs>
            <li>ITab_BiosculpterNutritionStorage</li>
            <li>ITab_ContentsCasket</li>
        </inspectorTabs>
        <terrainAffordanceNeeded>Medium</terrainAffordanceNeeded>
        <constructionSkillPrerequisite>8</constructionSkillPrerequisite>
    </ThingDef>

    <WorkGiverDef>
        <defName>EBSG_HaulToSleepCasket</defName>
        <label>resupply sleep casket</label>
        <giverClass>EBSGFramework.WorkGiver_HaulNutritionToFoodCasket</giverClass>
        <workType>Hauling</workType>
        <verb>resupply</verb>
        <gerund>resupplying</gerund>
        <priorityInType>109</priorityInType>
        <requiredCapacities>
            <li>Manipulation</li>
        </requiredCapacities>
        <modExtensions>
            <li Class="EBSGFramework.EBSGExtension">
                <relatedThing>EBSG_SleepCasket</relatedThing>
            </li>
        </modExtensions>
    </WorkGiverDef>
```