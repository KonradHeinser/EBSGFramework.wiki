This gene mod extension allows for melee and ranged attacks against pawns to have a chance to multiply the damage dealt. Explosions are generally unaffected:

```

```



---

This example gives a small chance to deal 2-3 times as much damage to their target. This 5% chance can be changed by the caster's melee damage factor (meaning pawns with the strong melee damage gene will have a higher chance) and the target's incoming damage factor (meaning targets with the robust gene will lower the chance). When the carrier uses a ranged attack, they have a flat 50% chance to deal anywhere from 50% to 150% damage:

```
    <GeneDef>
        <defName>SmackAttack</defName>
        <label>smack</label>
        <description>It's wack.</description>
        <iconPath>UI/Icons/Genes/Gene_HairColor</iconPath>
        <displayCategory>Violence</displayCategory>
        <modExtensions>
            <li Class="EBSGFramework.CritDamageExtension">
                <meleeChance>
                    <baseSuccessChance>0.05</baseSuccessChance>
                    <casterStatChance>MeleeDamageFactor</casterStatChance>
                    <targetStatChance>IncomingDamageFactor</targetStatChance>
                    <targetStatEffect>Multiply</targetStatEffect>
                </meleeChance>
                <meleeSound>Explosion_Bomb</meleeSound>
                <meleeFactor>2~3</meleeFactor>
                <rangedChance>
                    <baseSuccessChance>0.5</baseSuccessChance>
                </rangedChance>
                <rangedFactor>0.5~1.5</rangedFactor>
            </li>
        </modExtensions>
    </GeneDef>
```