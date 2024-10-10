This comp allows you to make a weapon that gives an ability when equipped that has a limited number of uses. It is important to note that if you are inheriting from a basic equipment parent, you will need to stop comps from inheriting from the parent because this is a replacement for CompEquippable. This also means you will need to add things like forbiddable, biocodeable, styleable, etc:

```
        <comps Inherit="False">
            <li Class="EBSGFramework.CompProperties_EquippableAbilityLimitedCharges">
                <abilityDef>InsertAbilityDefNameHere</abilityDef>
            </li>
        </comps>
```

These are the options available within the comp:
- maxCharges : Default (1) : How many charges to give the equipment
- destroyAfterLast : Default (True) : Destroys the item as soon as the last charge is gone
- spawnOnFinalUse : A ThingDef to spawn when the final charge is used
- spawnCount : Default (1) : How many of the spawnOnFinalUse to spawn
- effecterOnFinalUse : An EffecterDef to create when the final charge is used
- effecterTicks : Default (0) : If greater than 0, sets the effecter to last this many ticks
- filthOnFinalUse : Filth to create below/around the pawn when the final charge is used
- filthCount : Default (1) : How many of the filth to try to make
- chargeNoun : Default (charge) : The label for the charges

---

This example is a cheap variation of the Anomaly Hellcat Rifle. Much like the normal hellcat rifle, it can spew fire, but after 3 uses it turns to ash. Not that because it is inheriting from a gun parent, it needs to have  Inherit="False" on its comps so it can set a new equippable comp (this one)

```
    <ThingDef ParentName="BaseHumanMakeableGun">
        <defName>Gun_UnstableHellcatRifle</defName>
        <label>unstable hellcat rifle</label>
        <description>A variation of the hellcat rifle that turns to ash when its burner is used three times, and has far worse accuracy than the original.</description>
        <graphicData>
          <texPath>Things/Item/Equipment/WeaponRanged/HellcatRifle</texPath>
          <graphicClass>Graphic_Single</graphicClass>
        </graphicData>
        <soundInteract>Interact_Rifle</soundInteract>
        <recipeMaker>
          <researchPrerequisite>BioferriteIgnition</researchPrerequisite>
          <skillRequirements>
            <Crafting>6</Crafting>
          </skillRequirements>
          <displayPriority>60</displayPriority>
          <recipeUsers Inherit="false">
            <li>BioferriteShaper</li>
          </recipeUsers>
        </recipeMaker>
        <thingSetMakerTags><li>RewardStandardQualitySuper</li></thingSetMakerTags>
        <statBases>
          <WorkToMake>40000</WorkToMake>
          <Mass>3.5</Mass>
          <AccuracyTouch>0.40</AccuracyTouch>
          <AccuracyShort>0.50</AccuracyShort>
          <AccuracyMedium>0.55</AccuracyMedium>
          <AccuracyLong>0.50</AccuracyLong>
          <RangedWeapon_Cooldown>1.70</RangedWeapon_Cooldown>
          <Flammability>0.7</Flammability>
        </statBases>
        <costList>
          <Steel>60</Steel>
          <Bioferrite>5</Bioferrite>
          <ComponentIndustrial>3</ComponentIndustrial>
        </costList>
        <verbs>
          <li>
            <verbClass>Verb_Shoot</verbClass>
            <hasStandardCommand>true</hasStandardCommand>
            <defaultProjectile>Bullet_HellcatRifle</defaultProjectile>
            <warmupTime>1.1</warmupTime>
            <range>26.9</range>
            <burstShotCount>3</burstShotCount>
            <ticksBetweenBurstShots>10</ticksBetweenBurstShots>
            <soundCast>Shot_AssaultRifle</soundCast>
            <soundCastTail>GunTail_Medium</soundCastTail>
            <muzzleFlashScale>9</muzzleFlashScale>
          </li>
        </verbs>
        <weaponTags>
          <li>IndustrialGunAdvanced</li>
          <li>AssaultRifle</li>
        </weaponTags>
        <tools>
          <li>
            <label>stock</label>
            <capacities>
              <li>Blunt</li>
            </capacities>
            <power>9</power>
            <cooldownTime>2</cooldownTime>
          </li>
          <li>
            <label>barrel</label>
            <capacities>
              <li>Blunt</li>
              <li>Poke</li>
            </capacities>
            <power>9</power>
            <cooldownTime>2</cooldownTime>
          </li>
        </tools>
        <comps Inherit="False">
            <li Class="EBSGFramework.CompProperties_EquippableAbilityLimitedCharges">
                <abilityDef>HellcatBurner</abilityDef>
                <maxCharges>3</maxCharges>
                <chargeNoun>burner charge</chargeNoun>
                <filthOnFinalUse>Filth_Ash</filthOnFinalUse>
                <filthCount>3</filthCount>
              </li>
          <li Class="CompProperties_Forbiddable"/>
          <li Class="CompProperties_Styleable"/>
          <li Class="CompProperties_Biocodable"/>
          <li>
            <compClass>CompQuality</compClass>
          </li>
          <li Class="CompProperties_Art">
            <nameMaker>NamerArtWeaponGun</nameMaker>
            <descriptionMaker>ArtDescription_WeaponGun</descriptionMaker>
            <minQualityForArtistic>Excellent</minQualityForArtistic>
          </li>
        </comps>
    </ThingDef>
```