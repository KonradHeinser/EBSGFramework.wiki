





---

This example creates a shield hediff that gradually increases its maximum energy over time, but when it's shattered it is lost forever and releases an emp burst around the pawn:

```
    <HediffDef>
        <defName>EverGrowingShield</defName>
        <label>ever-growing shield</label>
        <description>This shield will keep expanding its maximum capacity, but if anything breaks it then a new one must be obtained.</description>
        <everCurableByItem>false</everCurableByItem>
        <initialSeverity>1</initialSeverity>
        <stages />
        <hediffClass>HediffWithComps</hediffClass>
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_Shield">
                <maxEnergy>2</maxEnergy>
                <multiplyMaxBySeverity>True</multiplyMaxBySeverity>
                <energyRechargeRate>0.1</energyRechargeRate>
                <energyPerDamageModifier>0.03</energyPerDamageModifier>

                <energyOnReset>1</energyOnReset>
                <removeOnBreak>True</removeOnBreak>

                <blocksMeleeDamage>false</blocksMeleeDamage>
                <blocksExplosions>true</blocksExplosions>
                <blocksRangedDamage>true</blocksRangedDamage>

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
                <gizmoTitle>Growing Shield</gizmoTitle>
                <gizmoTip>A powerful shield that increases its maximum capacity over time, but will be gone forever if shattered.</gizmoTip>

                <onlyRenderWhenDrafted>true</onlyRenderWhenDrafted>
                <minDrawSize>1.5</minDrawSize>
                <maxDrawSize>1.8</maxDrawSize>
                <scaleWithOwner>true</scaleWithOwner>
                <spinning>false</spinning>
            </li>
            <li Class="HediffCompProperties_SeverityPerDay">
                <severityPerDay>0.1</severityPerDay>
            </li>
        </comps>
    </HediffDef>
```