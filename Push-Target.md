This ability comp combines the targeting system of teleportation with the movement of longjump to allow you to make abilities that throw pawns around. This is what the basic comp with the required fields looks like:

```
        <comps>
            <li Class="EBSGFramework.CompProperties_AbilityPushTarget">
                <range>10</range>
                <destination>Selected</destination>
            </li>
        </comps>
```

Required:
 - range : This is the maximum distance the target can be moved from their current location. This is separate from the range listed in the verb properties
 - destination : Determines how the destination is decided. It is recommended to leave this on Selected, but it can also be changed to Caster or RandomInRange

Optional:
- maxBodySize : Default (999) : The maximum size the target can have before it become impossible to move
- soundLanding : The SoundDef played upon landing
- flightEffecterDef : The EffecterDef used for flight
- flyWithCarriedThing : Default (True) : Determines if the pawn will be forced to drop stuff when pushed
- successChance : [A special item that dictates the chance of success.](https://github.com/KonradHeinser/EBSGFramework/wiki/Success-Chance) If you don't add this to the comp, then it will always work

---

This simplistic example allows for throwing a pawn that is within a range of 30 up to 10 tiles away from its present location with a 90% chance of success

```
    <AbilityDef>
        <defName>TossAround</defName>
        <label>you tosser</label>
        <description>.</description>
        <iconPath>Things/Mote/SpeechSymbols/Speech</iconPath>
        <cooldownTicksRange>60</cooldownTicksRange>
        <hostile>true</hostile>
        <verbProperties>
            <verbClass>Verb_CastAbility</verbClass>
            <range>30</range>
            <warmupTime>0.5</warmupTime>
            <requireLineOfSight>False</requireLineOfSight>
            <soundCast>Longjump_Jump</soundCast>
            <targetParams>
                <canTargetSelf>False</canTargetSelf>
                <canTargetBuildings>False</canTargetBuildings>
            </targetParams>
        </verbProperties>
        <comps>
            <li Class="EBSGFramework.CompProperties_AbilityPushTarget">
                <range>10</range>
                <soundLanding>Longjump_Land</soundLanding>
                <flyWithCarriedThing>false</flyWithCarriedThing>
                <destination>Selected</destination>
                <successChance>
                    <baseSuccessChance>0.9</baseSuccessChance>
                </successChance>
            </li>
        </comps>
    </AbilityDef>
```