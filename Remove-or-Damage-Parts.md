I made this comp after learning the hard way that Rimworld really, really hates it when body parts are removed before the pawn is spawned. My solution for this was making a hediff comp that removes the part after 60 ticks. Important note, removing arms, legs, or eyes will cause the pawn to start bleeding a lot, but any tending, even by a poor doctor with no medicine, will get rid of this without any further issues. 

The comp to remove a part looks like this:

```
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_DamageBodyParts">
                <bodyPartsToRemove>
                    <li>Kidney</li> <!--This should be the defName of whatever body part you want removed-->
                </bodyPartsToRemove>
            </li>
        </comps>
```

Alternatively, you can use the same comp to create a list of bodyPartsToDamage. This can either use a static amount, or a percentage of hit points. At the moment, the only usable damage type is the genetic damage added by this framework. 

```
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_DamageBodyParts">
                <bodyPartsToDamage>
                    <li>
                        <bodyPart>Kidney</bodyPart> <!--Like with removal, this should be the defName of the desired part-->
                        <damagePercentage>0.5</damagePercentage> <!--Takes away half of the hit points-->
                    </li>
                </bodyPartsToDamage>
            </li>
        </comps>
```

```
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_DamageBodyParts">
                <bodyPartsToDamage>
                    <li>
                        <bodyPart>Kidney</bodyPart>
                        <damageAmount>5</damageAmount>
                    </li>
                </bodyPartsToDamage>
            </li>
        </comps>
```

---

Example of both removing one part and damaging another.

```
    <HediffDef ParentName="EBSG_PartRemover">
        <defName>EBSG_MissingAndDamagedKidney</defName>
        <label>removing kidney and damaging kidney</label>
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_DamageBodyParts">
                <bodyPartsToRemove>
                    <li>Kidney</li>
                </bodyPartsToRemove>
                <bodyPartsToDamage>
                    <li>
                        <bodyPart>Kidney</bodyPart>
                        <damagePercentage>0.5</damagePercentage>
                    </li>
                </bodyPartsToDamage>
            </li>
        </comps>
    </HediffDef>
```