This gene mod extension allows for melee and ranged attacks against pawns to have a chance to multiply the damage dealt. Explosions are generally unaffected:

```
        <modExtensions>
            <li Class="EBSGFramework.CritDamageExtension">
            </li>
        </modExtensions>
```

These are the options available:
- meleeChance : [A special item that dictates the chance of success.](https://github.com/KonradHeinser/EBSGFramework/wiki/Success-Chance) If you don't add this to the extension, then it will always activate
- meleeSound : A non-sustained SoundDef played when the chance succeeds. Caution is advised with these sounds as they do not replace any other sounds, it just lets Rimworld add it to the pile
- meleeFactor : Default (2) : The amount to multiply the damage by. If a range is given, then a random value in the range will be picked

- rangedChance : [A special item that dictates the chance of success.](https://github.com/KonradHeinser/EBSGFramework/wiki/Success-Chance) If you don't add this to the extension, then it will always activate
- rangedSound : A non-sustained SoundDef played when the chance succeeds. Caution is advised with these sounds as they do not replace any other sounds, it just lets Rimworld add it to the pile
- rangedFactor : Default (2) : The amount to multiply the damage by. If a range is given, then a random value in the range will be picked


Note : Explosions can, in very rare cases, accidentally use the melee information if it comes from a non-weapon source that uses a DamageDef that doesn't have isExplosive set to True. In similarly rare circumstances, ranged attacks which don't come from a ranged weapon and don't use a DamageDef with isRanged set to True can also end up using the melee code. I have done what I can to minimize these risks, but unfortunately have not found a better way to check the source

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