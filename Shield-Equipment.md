




---

This example creates a variant of the vanilla shield belt that creates an EMP explosion any time it is shattered. It creates the same visual and auditory effects as the vanilla shield belt due to those fields being specified in the xml below with the same values as what the vanilla hard codes:

```
    <ThingDef ParentName="ApparelBase">
        <defName>Apparel_BigShieldBelt</defName>
        <label>big shield belt</label>
        <description>This shield belt blocks more damage and generates an emp explosion when the shield is shattered.</description>
        <thingClass>Apparel</thingClass>
        <graphicData>
            <texPath>Things/Pawn/Humanlike/Apparel/ShieldBelt/ShieldBelt</texPath>
            <graphicClass>Graphic_Single</graphicClass>
        </graphicData>
        <tickerType>Normal</tickerType>
        <techLevel>Spacer</techLevel>
        <statBases>
            <Mass>3</Mass>
            <Flammability>0</Flammability>
            <EquipDelay>2.5</EquipDelay>
            <EnergyShieldRechargeRate>0.03</EnergyShieldRechargeRate>
            <EnergyShieldEnergyMax>2.5</EnergyShieldEnergyMax>
        </statBases>
        <thingSetMakerTags>
            <li>RewardStandardQualitySuper</li>
        </thingSetMakerTags>
        <costList>
            <ComponentIndustrial>5</ComponentIndustrial>
            <Steel>75</Steel>
            <Plasteel>30</Plasteel>
        </costList>
        <recipeMaker>
            <unfinishedThingDef>UnfinishedBelt</unfinishedThingDef>
            <researchPrerequisite>ShieldBelt</researchPrerequisite>
            <workSpeedStat>GeneralLaborSpeed</workSpeedStat>
            <workSkill>Crafting</workSkill>
            <effectWorking>Smith</effectWorking>
            <soundWorking>Recipe_Machining</soundWorking>
            <recipeUsers>
                <li>TableMachining</li>
            </recipeUsers>
            <useIngredientsForColor>false</useIngredientsForColor>
            <skillRequirements>
                <Crafting>6</Crafting>
            </skillRequirements>
            <displayPriority>300</displayPriority>
        </recipeMaker>
        <thingCategories>
            <li>ApparelUtility</li>
        </thingCategories>
        <apparel>
            <countsAsClothingForNudity>false</countsAsClothingForNudity>
            <careIfWornByCorpse>false</careIfWornByCorpse>
            <careIfDamaged>false</careIfDamaged>
            <wearPerDay>0</wearPerDay>
            <bodyPartGroups>
                <li>Waist</li>
            </bodyPartGroups>
            <layers>
                <li>Belt</li>
            </layers>
            <tags>
                <li>BeltDefense</li>
            </tags>
            <developmentalStageFilter>Child, Adult</developmentalStageFilter>
        </apparel>
        <colorGenerator Class="ColorGenerator_Options">
            <options>
                <li>
                    <weight>10</weight>
                    <only>(0.33,0.33,0.33,1)</only>
                </li>
                <li>
                    <weight>10</weight>
                    <only>(0.65,0.65,0.65,1)</only>
                </li>
                <li>
                    <weight>6</weight>
                    <min>(0.3,0.3,0.3,1)</min>
                    <max>(0.5,0.5,0.5,1)</max>
                </li>
                <li>
                    <weight>10</weight>
                    <only>(0.9,0.9,0.9,1)</only>
                </li>
            </options>
        </colorGenerator>
        <comps>
            <li Class="EBSGFramework.CompProperties_ShieldEquipment">
                <energyPerDamageModifier>0.03</energyPerDamageModifier>
                <resetDelay>3200</resetDelay>

                <blocksMeleeDamage>false</blocksMeleeDamage>
                <blocksExplosions>true</blocksExplosions>
                <blocksRangedDamage>true</blocksRangedDamage>

                <reduceDamagePostDestroy>True</reduceDamagePostDestroy>

                <shatterOn>
                    <li>EMP</li>
                </shatterOn>

                <shieldBreakExplosion>
                    <damageDef>EMP</damageDef>
                    <radius>3.9</radius>
                </shieldBreakExplosion>

                <absorbFleck>ExplosionFlash</absorbFleck>
                <breakFleck>ExplosionFlash</breakFleck>
                <shieldBreakEffecter>Shield_Break</shieldBreakEffecter>

                <absorbSound>EnergyShield_AbsorbDamage</absorbSound>
                <resetSound>EnergyShield_Reset</resetSound>

                <displayGizmo>true</displayGizmo>
                <gizmoTitle>Big Shield</gizmoTitle>
                <gizmoTip>A powerful shield belt that can absorb up to 250 damage, or more.</gizmoTip>

                <onlyRenderWhenDrafted>true</onlyRenderWhenDrafted>
                <minDrawSize>1.5</minDrawSize>
                <maxDrawSize>1.8</maxDrawSize>
                <scaleWithOwner>true</scaleWithOwner>
                <spinning>false</spinning>
            </li>
        </comps>  
        <allowedArchonexusCount>1</allowedArchonexusCount>
        <tradeTags>
            <li>Armor</li>
        </tradeTags>
    </ThingDef>
```