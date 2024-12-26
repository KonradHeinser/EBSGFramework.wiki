


---



```
    <ThingDef ParentName="BaseMeleeWeapon_Sharp_Quality">
        <defName>MeleeWeapon_FlamingLongSword</defName>
        <label>flaming longsword</label>
        <description>.</description>
        <possessionCount>1</possessionCount>
        <graphicData>
            <texPath>Things/Item/Equipment/WeaponMelee/LongSword</texPath>
            <graphicClass>Graphic_Single</graphicClass>
        </graphicData>
        <techLevel>Medieval</techLevel>
        <weaponTags>
            <li>MedievalMeleeAdvanced</li>
            <li>LongSword</li>
        </weaponTags>
        <costStuffCount>100</costStuffCount>
        <thingSetMakerTags><li>RewardStandardQualitySuper</li></thingSetMakerTags>
        <statBases>
            <WorkToMake>18000</WorkToMake>
            <Mass>2</Mass>
        </statBases>
        <relicChance>2</relicChance>
        <equippedAngleOffset>-65</equippedAngleOffset>
        <stuffCategories>
            <li>Metallic</li>
        </stuffCategories>
        <tools>
            <li>
                <label>handle</label>
                <capacities>
                    <li>Blunt</li>
                </capacities>
                <power>9</power>
                <cooldownTime>2</cooldownTime>
            </li>
            <li>
                <label>edge</label>
                <capacities>
                    <li>Cut</li>
                </capacities>
                <power>23</power>
                <cooldownTime>2.6</cooldownTime>
            </li>
        </tools>
        <recipeMaker>
            <researchPrerequisite>LongBlades</researchPrerequisite>
            <skillRequirements>
                <Crafting>5</Crafting>
            </skillRequirements>
            <displayPriority>420</displayPriority>
        </recipeMaker>
        <comps>
            <li Class="EBSGFramework.CompProperties_EquippableAbility">
                <ability>FireSpew</ability>
            </li>
        </comps>
    </ThingDef>
```