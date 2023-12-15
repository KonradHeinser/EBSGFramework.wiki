This is a more advanced version of Rimworld's HediffCompProperties_GiveAbility. Instead of constantly having the active abilities, you can set up a hediff that grants abilities based on the hediff's severity. You set up all the threshold within a abilitiesAtSeverities tag, and each threshold contains abilities and min/max severities for those abilities to be given. I've made a sample comp below that can be used as a starter for your hediff, and a full example at the bottom.

Generic example

```
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_GiveAbilityAtSeverity">
                <abilitiesAtSeverities>
                    <li>
                        <abilityDef>AbilityDefNameHere</abilityDef> 
                        <abilityDefs>
                            <li>AnotherAbilityDefNameHere</li>
                        </abilityDefs> 
                        <minSeverity>0</minSeverity> <!--This is the default-->
                        <maxSeverity>1</maxSeverity> <!--This is the default-->
                    </li>
                </abilitiesAtSeverities>
            </li>
        </comps>
```

Note that the abilities this hediff applies shouldn't be obtainable from other sources as they will likely end up disappearing due to this hediff. This was to avoid some weird situations from popping up.

---

Adapted example of the Hemoshifter from Superhero Genes. The hediff severity was set by a series of abilities that used Rimworld's CompProperties_AbilityGiveHediff, and never changed beyond what those abilities did.

```
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_GiveAbilityAtSeverity">
                <abilitiesAtSeverities>
                    <li>
                        <abilityDef>SHG_Hemomancer_ShiftNormal</abilityDef> 
                        <maxSeverity>99</maxSeverity> <!--Always active-->
                    </li>
                    <li>
                        <abilityDef>SHG_Hemomancer_ShiftSnakeBolt</abilityDef>
                        <minSeverity>4.0</minSeverity>
                        <maxSeverity>4.9</maxSeverity> 
<!--If using a hediff that gradually gains/loses severity, the Snake's max should be same as Starfish's min to avoid having a gap-->
                    </li>
                    <li>
                        <abilityDef>SHG_Hemomancer_ShiftStarfishStartSplitting</abilityDef>
                        <minSeverity>5.0</minSeverity>
                        <maxSeverity>5.9</maxSeverity>
                    </li>
                    <li>
                        <abilityDef>SHG_Hemomancer_ShiftBearHibernation</abilityDef>
                        <minSeverity>6.0</minSeverity>
                        <maxSeverity>6.9</maxSeverity>
                    </li>
                    <li>
                        <abilityDef>SHG_Hemomancer_ShiftChameleonInvisibility</abilityDef>
                        <minSeverity>7.0</minSeverity>
                        <maxSeverity>7.9</maxSeverity>
                    </li>
                </abilitiesAtSeverities>
            </li>
        </comps>
```