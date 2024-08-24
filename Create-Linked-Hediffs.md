This ability comp allows you to create linked hediffs between pawns that don't require special gene classes. Linked hediffs, or HediffWithTarget for the proper hediffClass, are hediffs with a target pawn on the other end, and in the event that one of them dies, the hediff automatically goes away. The Word of Love Psycast is an example of this, as it creates a psychic love hediff with a target pawn to love. The basic comp looks like this:

```
        <comps>
            <li Class="EBSGFramework.CompProperties_CreateLinkedHediff">
            </li>
        </comps>
```

These are the tags available for use:

 - hediffOnCaster : Hediff applied to the caster. Technically not required if you want to make an ability that only applies a hediff to the target while the caster is alive
 - casterHediffOnBrain : Default (False) : Apply the hediff to the brain instead of the full body
 - hediffOnTarget : Hediff applied to the target. Technically not required if you want to make an ability that only applies a hediff to the caster while the target is alive
 - targetHediffOnBrain : Default (False) : Apply the hediff to the brain instead of the full body


It is important to note that while I keep saying "until x dies", these hediffs follow standard hediff rules, so things like HediffCompProperties_Disappears will function as normal. The hediffs themselves aren't linked, so it is possible to have the target's hediff go away before the casters, or the reverse. The death of one of the pawns is just another way of causing 

---

This example from SHG - Just the Radiomancer would create a link between the radiomancer and an enemy. While both were still alive, the enemy would have a constant debuff, and the Radiomancer would gain resource regen using DRG's [conditional draining / regeneration](https://github.com/KonradHeinser/EBSGFramework/wiki/The-Genes#conditional-draining--regeneration). The ability parent just specifies what pawns can be targeted: 

```
    <AbilityDef ParentName="SHG_Radiomancer_DrainLinkAbility">
        <defName>SHG_Radiomancer_DrainEnergy</defName>
        <label>drain energy</label>
        <description>Create a link between this radiomancer and another pawn to begin draining some of that pawn's energy in exchange for increasing the radiomancer's radiation regeneration. If the target survives for the entire duration, this ability will produce a total of 40 radiocative energy.</description>
        <iconPath>Radiomancer/Decay/Gene_Radiomancer_DrainEnergy</iconPath>
        <cooldownTicksRange>10000</cooldownTicksRange>
        <statBases>
            <Ability_Duration>168</Ability_Duration>
        </statBases>
        <comps>
            <li Class="EBSGFramework.CompProperties_CreateLinkedHediff">
                <hediffOnCaster>SHG_Radiomancer_DrainEnergy</hediffOnCaster>
                <hediffOnTarget>SHG_Radiomancer_DrainEnergy_Debuff</hediffOnTarget>
            </li>
        </comps>
    </AbilityDef>

    <HediffDef Name="SHG_Radiomancer_DecayLink" Abstract="True">
        <everCurableByItem>false</everCurableByItem>
        <initialSeverity>1</initialSeverity>
        <hediffClass>HediffWithTarget</hediffClass>
        <scenarioCanAdd>false</scenarioCanAdd>
        <maxSeverity>1.0</maxSeverity>
        <comps>
            <li Class="HediffCompProperties_Disappears">
                <disappearsAfterTicks>10000</disappearsAfterTicks>
                <showRemainingTime>true</showRemainingTime>
            </li>
            <li Class="HediffCompProperties_DisappearsOnDeath"/>
        </comps>
    </HediffDef>

    <HediffDef ParentName="SHG_Radiomancer_DecayLink">
        <defName>SHG_Radiomancer_DrainEnergy_Debuff</defName>
        <label>drain energy</label>
        <description>There was a description here.</description>
        <stages>
            <li>
                <hungerRateFactorOffset>2</hungerRateFactorOffset>
                <statFactors>
                    <RestFallRateFactor>2</RestFallRateFactor>
                </statFactors>
            </li>
        </stages>
    </HediffDef>

    <HediffDef ParentName="SHG_Radiomancer_DecayLink">
        <defName>SHG_Radiomancer_DrainEnergy</defName>
        <label>drain energy</label>
        <description>There was a description here.</description>
        <stages />
    </HediffDef>
```