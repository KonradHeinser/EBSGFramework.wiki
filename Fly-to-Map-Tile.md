This ability comp allow the pawn to "fly" to another world tile. Unfortunately, there are currently some notable limitations on this ability, which will be covered shortly. First, the ability comp looks like this:

```
        <comps>
            <li Class="EBSGFramework.CompProperties_Launch">
            </li>
        </comps>
```

The comp has 3 options available:
 - maxDistance : Default (10) : The maximum number of world tiles that can be traveled
 - skyfallerLeaving : Default (DropPodLeaving) : The ThingDef that determines the visuals and sounds related to the pawn leaving. Must be a skyfaller. One of the limitations previously mentioned are that the pawn's graphics themselves can't be used (due to how rimworld would try to handle the textures), but a generic pawn shape in a glowing aura could be used.
 - worldObject : Default (TravelingTransportPods) : The WorldObjectDef used to determine visuals and speed. Two of the three limitations are related to this, namely that the visual is static like with skyfallerLeaving, and the speed is determined by the worldObjectClass, which won't be customizable without a custom worldObjectClass. If/When one is added to the framework those words will link to it
 - noMapTravelWhenTooMuchMass : Default (True) : If this is true and the pawn uses this while in a caravan, the total mass of everything, including animals and other pawns, is compared to the caster's carry capacity. If the pawn doesn't have enough carry capacity, then they can't use the ability unless the caravan is split. This usually results in a pawn being unable to transport anything other than itself and a few other things
 - noMapTravelWhileImobilized : Default (True) : If noMapTravelWhenTooMuchMass is false, then this will only stop the caster from transporting the caravan if it is immobilized due to mass. If both this and noMapTravelWhenTooMuchMass are false, then there are no limitations on when the caster can move the caravan

Note 1: As you can probably tell from the descriptions, the main limitations are the fact that visuals are a statically set texture, meaning they can't use something dynamic like the pawn's image/body. To handle this issue, I recommend using more generic visuals for skyfallerLeaving that make it less obtrusive for players, and using a symbol of some sort for worldObject

Note 2: Note 1 is not applicable if the pawn is supposed to be entering or transforming into something. For example, if the pawn is supposed to turn into a blue shell from Mario Kart, then you don't need generic glows and symbols, you need a blue shell

---

This example causes the pawn to fly over to another map tile, with their take off graphic being a generic looking cloud and the world map visual being the mechanoid drop pod visual


```
    <AbilityDef>
        <defName>Launch</defName>
        <label>go launch yourself</label>
        <description>Fly to another world tile.</description>
        <iconPath>Things/Mote/SpeechSymbols/Speech</iconPath>
        <targetWorldCell>True</targetWorldCell>
        <displayGizmoWhileUndrafted>true</displayGizmoWhileUndrafted>
        <disableGizmoWhileUndrafted>false</disableGizmoWhileUndrafted>
        <category>Psychic</category>
        <cooldownTicksRange>60</cooldownTicksRange>
        <hostile>false</hostile>
        <verbProperties>
            <verbClass>Verb_CastAbility</verbClass>
            <range>0.9</range>
            <warmupTime>0.5</warmupTime>
            <requireLineOfSight>False</requireLineOfSight>
        </verbProperties>
        <comps>
            <li Class="EBSGFramework.CompProperties_Launch">
                <maxDistance>30</maxDistance>
                <skyfallerLeaving>PawnLeaving</skyfallerLeaving>
                <worldObject>PawnFlying</worldObject>
            </li>
        </comps>
    </AbilityDef>

    <WorldObjectDef>
        <defName>PawnFlying</defName>
        <label>pawn flying</label>
        <description>Pawn in flight.</description>
        <worldObjectClass>TravelingTransportPods</worldObjectClass>
        <texture>Things/Special/DropPodMechanoid</texture>
        <useDynamicDrawer>true</useDynamicDrawer>
        <expandingIcon>true</expandingIcon>
        <expandingIconTexture>Things/Special/DropPodMechanoid</expandingIconTexture>
        <expandingIconPriority>60</expandingIconPriority>
        <expandMore>true</expandMore>
        <allowCaravanIncidentsWhichGenerateMap>false</allowCaravanIncidentsWhichGenerateMap>
    </WorldObjectDef>

    <ThingDef ParentName="SkyfallerBase">
        <defName>PawnLeaving</defName>
        <label>pawn (leaving)</label>
        <thingClass>FlyShipLeaving</thingClass>
        <graphicData>
            <texPath>Things/Mote/SparkFlash</texPath>
            <graphicClass>Graphic_Single</graphicClass>
          <shaderType>CutoutFlying</shaderType>
          <drawSize>10</drawSize>
        </graphicData>
        <skyfaller>
          <movementType>Decelerate</movementType>
          <reversed>true</reversed>
          <shadow>Things/Skyfaller/SkyfallerShadowDropPod</shadow>
          <shadowSize>(1, 1)</shadowSize>
          <anticipationSound>DropPod_Leaving</anticipationSound>
          <anticipationSoundTicks>-10</anticipationSoundTicks>
          <ticksToImpactRange><min>-40</min><max>-15</max></ticksToImpactRange>
        </skyfaller>
    </ThingDef>
```