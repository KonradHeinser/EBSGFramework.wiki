This ability comp changes various properties of most things, like their hp, biocoding, quality, or stuffing:

```
        <comps>
            <li Class="EBSGFramework.CompProperties_AbilityAlterItem">
            </li>
        </comps>
```

These are the options available:



---

These are examples from [Superhero Genes](https://steamcommunity.com/sharedfiles/filedetails/?id=2980061828) which use most of the options available, with the first one being the base they all use to decrease the amount of code and the last one being a mash-up of all of them:

```
    <AbilityDef Name="SHG_RePowerBase" Abstract="True">
        <cooldownTicksRange>60000</cooldownTicksRange>
        <casterMustBeCapableOfViolence>False</casterMustBeCapableOfViolence>
        <aiCanUse>False</aiCanUse>
        <verbProperties>
            <requireLineOfSight>false</requireLineOfSight>
            <range>4.9</range>
            <drawAimPie>false</drawAimPie>
            <targetParams>
                <verbClass>Verb_CastAbility</verbClass>
                <warmupTime>1</warmupTime>
                <canTargetPawns>False</canTargetPawns>
                <canTargetItems>True</canTargetItems>
                <thingCategory>Item</thingCategory>
                <mapObjectTargetsMustBeAutoAttackable>False</mapObjectTargetsMustBeAutoAttackable>
            </targetParams>
        </verbProperties>
    </AbilityDef>
```

```
    <AbilityDef ParentName="SHG_RePowerBase">
        <defName>SHG_Refine</defName>
        <label>refine</label>
        <description>Improve the quality of a nearby item.</description>
        <comps>
            <li Class="EBSGFramework.CompProperties_AbilityAlterItem">
                <increaseQuality>True</increaseQuality>
                <requireQuality>True</requireQuality>
            </li>
        </comps>
    </AbilityDef>
```

```
    <AbilityDef ParentName="SHG_RePowerBase">
        <defName>SHG_Refurbish</defName>
        <label>refurbish</label>
        <description>Remove tainting and/or biocoding from a nearby item.</description>
        <verbProperties>
            <targetParams>
                <canTargetBuildings>False</canTargetBuildings>
            </targetParams>
        </verbProperties>
        <comps>
            <li Class="EBSGFramework.CompProperties_AbilityAlterItem">
                <requireAny>True</requireAny>
                <uncode>True</uncode>
                <untaint>True</untaint>
            </li>
        </comps>
    </AbilityDef>
```

```
    <AbilityDef ParentName="SHG_RePowerBase">
        <defName>SHG_Repair</defName>
        <label>repair</label>
        <description>Remove all damage on an item.</description>
        <verbProperties>
            <targetParams>
                <onlyTargetDamagedThings>True</onlyTargetDamagedThings>
                <canTargetBuildings>False</canTargetBuildings>
            </targetParams>
        </verbProperties>
        <comps>
            <li Class="EBSGFramework.CompProperties_AbilityAlterItem">
                <maxHPPercentRestore>1</maxHPPercentRestore>
                <requireHitPoints>True</requireHitPoints>
            </li>
        </comps>
    </AbilityDef>
```

Note for reforge, the may require could be moved to obsidian specifically if the player should still be able to go from slate blocks to plasteel. 
Another thing note, if a mod adds a steel alternative that needs to be added to this list, a new section would be added that would include that alternative and plasteel. If added to the existing list (i.e. Steel > Alternative Steel > Plasteel), then steel items would turn into the alternative, then the alternative to plasteel

```
    <AbilityDef ParentName="SHG_RePowerBase">
        <defName>SHG_Reforge</defName>
        <label>reforge</label>
        <description>Replace the metals used for the item with stuff of a better quality.</description>
        <comps>
            <li Class="EBSGFramework.CompProperties_AbilityAlterItem">
                <requireStuffing>True</requireStuffing>
                <stuffingChange>
                    <li>
                        <li>Steel</li>
                        <li>Plasteel</li>
                    </li>
                    <li>
                        <li>Silver</li>
                        <li>Gold</li>
                    </li>
                    <li MayRequire="Ludeon.Rimworld.Odyssey">
                        <li>BlocksSlate</li>
                        <li>Obsidian</li>
                        <li>Plasteel</li>
                    </li>
                </stuffingChange>
            </li>
        </comps>
    </AbilityDef>
```

```
    <AbilityDef ParentName="SHG_RePowerBase">
        <defName>SHG_Revitalizer</defName>
        <label>revitalize</label>
        <description>Restore all lost hit points, purify tainting, remove biocoding, upgrade quality, and improve materials all at the same time.</description>
        <comps>
            <li Class="EBSGFramework.CompProperties_AbilityAlterItem">
                <requireAny>True</requireAny>
                <maxHPPercentRestore>1</maxHPPercentRestore>
                <uncode>True</uncode>
                <untaint>True</untaint>
                <increaseQuality>True</increaseQuality>
                <stuffingChange>
                    <li>
                        <li>Steel</li>
                        <li>Plasteel</li>
                    </li>
                    <li>
                        <li>Silver</li>
                        <li>Gold</li>
                    </li>
                    <li MayRequire="Ludeon.Rimworld.Odyssey">
                        <li>BlocksSlate</li>
                        <li>Obsidian</li>
                        <li>Plasteel</li>
                    </li>
                </stuffingChange>
            </li>
        </comps>
    </AbilityDef>
```