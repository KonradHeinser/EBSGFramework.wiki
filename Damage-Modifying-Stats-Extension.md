

---

This example creates a variation of the revolver that gains some bonus damage based on the wielder's psychic sensitivity, but its damage is also inversely impacted by the victim's psychic sensitivity:

```
    <ThingDef ParentName="BaseHumanMakeableGun">
        <defName>Gun_PsyRevolver</defName>
        <label>psy-revolver</label>
        <description>An ancient pattern double-action revolver. It's not very powerful, but has a decent range for a pistol and is quick on the draw.\n\nThis particular variant can supercharge its bullets by using the wielder's psychic sensitivity, but the bullets will always be weaker against targets that have heightened psychic sensitivity.</description>
        <possessionCount>1</possessionCount>
        <graphicData>
            <texPath>Things/Item/Equipment/WeaponRanged/Revolver</texPath>
            <graphicClass>Graphic_Single</graphicClass>
        </graphicData>
        <uiIconScale>1.4</uiIconScale>
        <soundInteract>Interact_Revolver</soundInteract>
        <statBases>
            <WorkToMake>4000</WorkToMake>
            <Mass>1.4</Mass>
            <AccuracyTouch>0.80</AccuracyTouch>
            <AccuracyShort>0.75</AccuracyShort>
            <AccuracyMedium>0.45</AccuracyMedium>
            <AccuracyLong>0.35</AccuracyLong>
            <RangedWeapon_Cooldown>1.6</RangedWeapon_Cooldown>
        </statBases>
        <weaponTags>
            <li>SimpleGun</li>
            <li>Revolver</li>
        </weaponTags>
        <weaponClasses>
            <li>RangedLight</li>
        </weaponClasses>
        <costList>
            <Steel>30</Steel>
            <ComponentIndustrial>2</ComponentIndustrial>
        </costList>
        <recipeMaker>
            <skillRequirements>
                <Crafting>3</Crafting>
            </skillRequirements>
            <displayPriority>400</displayPriority>
        </recipeMaker>
        <verbs>
            <li>
                <verbClass>Verb_Shoot</verbClass>
                <hasStandardCommand>true</hasStandardCommand>
                <defaultProjectile>Bullet_Revolver</defaultProjectile>
                <warmupTime>0.3</warmupTime>
                <range>25.9</range>
                <soundCast>Shot_Revolver</soundCast>
                <soundCastTail>GunTail_Light</soundCastTail>
                <muzzleFlashScale>9</muzzleFlashScale>
            </li>
        </verbs>
        <tools>
            <li>
                <label>grip</label>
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
        <modExtensions>
            <li Class="EBSGFramework.DamageModifyingStatsExtension">
                <!--
                This will add more damage to the bullet based on psychic sensitivity without making it mandatory for the wielder to have some
                At base damage (12) and base psychic sensitivity (1), this causes the average damage to increase to 15~16 
                12 base + (12 * 1 * 0.3)
                If psychic sensitivity is doubled, the average damage increases to 19~20 (12 + (12 * 2 * 0.3))
                The aforementioned averages are excluding the various other factors that influence damage, so results will vary
                -->
                <outgoingAttackerModifiers> 
                    <PsychicSensitivity>0.3</PsychicSensitivity>
                </outgoingAttackerModifiers>
                <outgoingTargetDivisors>
                <!--Divisors means higher psychic sensitivity means lower damage. Factors is the reverse-->
                    <li>PsychicSensitivity</li>
                </outgoingTargetDivisors>
                <outTargetDivReq>Humanlike</outTargetDivReq> 
                <!--Non-humanlikes generally don't have psychic sensitivity, so restricting this avoids making the weapon too strong-->
                <maxOutRemaining>30</maxOutRemaining> 
                <!--Because PsychicSensitivity can reach 0, a maximum needs to be set to avoid extreme damage amounts-->
            </li>
        </modExtensions>
    </ThingDef>
```