These comps allow you to create explosions in various situations. These are all turned into their own comp to allow you to combine multiple into the same hediff. All of these have the same options available to them:

 - EBSGFramework.HediffCompProperties_ExplodeOnDeath : Creates an explosion centered on the pawn when they die
 - EBSGFramework.HediffCompProperties_ExplodeWhenDamaged : Creates an explosion centered on the pawn when they receive any amount of damage
 - EBSGFramework.HediffCompProperties_ExplosiveRetaliation : Creates an explosion centered on the attacker when the pawn receives any amount of damage
 - EBSGFramework.HediffCompProperties_ExplodingAttacks : Create's an explosion centered on the pawn's target when they hit them with any attack
 - EBSGFramework.HediffCompProperties_ExplodingMeleeAttacks : Create's an explosion centered on the pawn's target when they hit them with a melee attack
 - EBSGFramework.HediffCompProperties_ExplodingRangedAttacks : Create's an explosion centered on the pawn's target when they hit them with a ranged attack

Much like [Burst Attacks](https://github.com/KonradHeinser/EBSGFramework/wiki/Burst-Attacks), these comps allow you to customize every aspect of the explosion that was available. For the main effects of the explosions, you have these options in all of the comps:

```
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_ExplodeOnDeath">
                <radius>10</radius> <!--This is separate from the ability radius, so your abilities can apply an effect in one area, and an explosion in a differently sized area-->
                <statRadius>InsertStatDefNameHere</statRadius> <!--Overrides radius with whatever stat value is found-->
                <excludeRadius>1</excludeRadius> <!--Area around the caster that should be ignored-->
                <cooldownTicks>120</cooldownTicks> <!--Default (120), it is recommended to always leave this above 60 at least to avoid performance issues-->

		<damageDef>Burn</damageDef> <!--Any DamageDef DefName should work here as long as it is different from the damage def of the attack itself-->
		<injureSelf>false</injureSelf> <!--Default (False), it is strongly recommended this one remains this way-->
		<injureAllies>true</injureAllies> <!--Default (True), when false, pawn's in the same faction are added to the ignore list-->
		<injureNonHostiles>true</injureNonHostiles> <!--Default (True), when false, only pawns Rimworld recognizes as hostile are not added to the ignore list-->
		<damageAmount>40</damageAmount>
                <applyDamageToExplosionCellsNeighbors>False</applyDamageToExplosionCellsNeighbors> <!--Default (False), and it should probably stay that way since that can increase damage more than intended-->
                <armorPenetration>0</armorPenetration><!--Default (-1) : Defaults to no penetration, so you'll need to set this manually-->
                <damageFalloff>True</damageFalloff> <!--Default (False). While true, targets further from the center are less impacted-->

                <extraGasType>None</extraGasType> <!--Creates a gas around the caster after casting. The options are None, Smoke, Tox, and Rot-->
                <chanceToStartFire>1</chanceToStartFire> <!--Chances of catching flammable things on fire-->
            </li>
        </comps>

```

These aesthetic tags (which I'm just going to be listing instead of creating full tags for), will allow you to customize the appearance, sound, and thing creation:
  - explosionSound - The sound the explosion makes
  - postExplosionThingWater : Creates thing over water when the explosion overlaps with water
  - screenShakeFactor : Default (0) : Shake that screen

  - postExplosionThing : The ThingDef that is generated after explosion
  - postExplosionThingChance : Default (0) : The chances of the thing being created, with 1 being 100%
  - postExplosionSpawnThingCount : Default (1) : Number of things created

  - preExplosionThing : The ThingDef that is generated before the explosion
  - preExplosionThingChance : Default (0) : The chances of the thing being created, with 1 being 100%
  - preExplosionSpawnThingCount : Default (1) : Number of things created

---

Example of a hediff with 3 separate explosion types, a large explosion on death, a much smaller explosion when injured, and single target explosion that occurs with any attack:

```
    <HediffDef ParentName="EBSG_TestHediffBase">
        <defName>Exploder</defName>
        <label>exploder</label>
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_ExplodeOnDeath">
                <radius>10</radius>
                <damageDef>Burn</damageDef>
                <injureSelf>false</injureSelf>
                <extraGasType>None</extraGasType>
                <explosionSound>Foam_Impact</explosionSound>
                <preExplosionThing>Filth_Fuel</preExplosionThing>
                <preExplosionThingChance>1</preExplosionThingChance>
                <chanceToStartFire>0.50</chanceToStartFire>
                <damageAmount>40</damageAmount>
            </li>
            <li Class="EBSGFramework.HediffCompProperties_ExplodeWhenDamaged">
                <radius>3</radius>
                <damageDef>Burn</damageDef>
                <injureSelf>false</injureSelf>
                <extraGasType>None</extraGasType>
                <explosionSound>Foam_Impact</explosionSound>
                <preExplosionThing>Filth_Fuel</preExplosionThing>
                <preExplosionThingChance>1</preExplosionThingChance>
                <chanceToStartFire>0.75</chanceToStartFire>
                <damageAmount>10</damageAmount>
            </li>
            <li Class="EBSGFramework.HediffCompProperties_ExplodingAttacks">
                <radius>0.5</radius>
                <damageDef>Burn</damageDef>
                <injureSelf>false</injureSelf>
                <extraGasType>None</extraGasType>
                <explosionSound>Foam_Impact</explosionSound>
                <preExplosionThing>Filth_Fuel</preExplosionThing>
                <preExplosionThingChance>1</preExplosionThingChance>
                <chanceToStartFire>1</chanceToStartFire>
                <damageAmount>10</damageAmount>
            </li>
        </comps>
    </HediffDef>
```