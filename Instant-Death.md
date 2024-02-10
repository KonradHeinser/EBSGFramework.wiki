This ability comp causes the target to die instantly, and contains a couple customization options for the exact effects. The basic comp looks something like this:

```
        <comps>
            <li Class="EBSGFramework.CompProperties_InstantKill">
            </li>
        </comps>
```

The comp technically works with just that, but you have some tags that you can use for customizing the death. The available tags for this are as follows:
 - deleteCorpse : Default (True) : Removes the corpse after it's done with everything
 - damageDefToReport : Default (Vaporize/Burn) : Usually only matters when the corpse is still around, this is the damageDef that gets used as the damage source
 - explosionSound : Sound played when the pawn dies. Named as such because I assume it's going to be an explosion of some sort
 - bloodFilthToSpawnRange : Default (0~0) : The amount of blood produced from the death. Picks a random number in the range, or just the number itself if not using a range. The blood produced is based off of the race blood def
 - multiplyBloodByBodySize : Default (True) : Multiplies the bloodFilthToSpawnRange result by the body size so larger pawns create more blood

---

Example of an ability that makes the target explode into a bunch of blood. Could be combined with [blast attacks](https://github.com/KonradHeinser/EBSGFramework/wiki/Blast-Attacks) to make it an actual explosion with blood:

```
    <AbilityDef>
        <defName>Death</defName>
        <label>instant death</label>
        <iconPath>Things/Mote/SpeechSymbols/Speech</iconPath>
        <category>Psychic</category>
        <cooldownTicksRange>60</cooldownTicksRange>
        <hostile>false</hostile>
        <verbProperties>
            <verbClass>Verb_CastAbility</verbClass>
            <range>30</range>
            <warmupTime>0.5</warmupTime>
            <requireLineOfSight>False</requireLineOfSight>
            <soundCast>PiercingSpine_Launch</soundCast>
        </verbProperties>
        <comps>
            <li Class="EBSGFramework.CompProperties_InstantKill">
                <bloodFilthToSpawnRange>40</bloodFilthToSpawnRange>
                <explosionSound>BuildingDestroyed_Stone_Big</explosionSound>
            </li>
        </comps>
    </AbilityDef>
```