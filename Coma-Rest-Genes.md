Coma Rest Genes are a type of genes that act similar to Deathrest, but have a little more flexibility and usually don't require C# on your part. The most basic coma gene will include 1 GeneDef, 1 NeedDef, 3 HediffDefs (resting, interrupted, and exhausted), and a JobDef. You can also add a ThoughtDef

---

### The Gene

The gene contains almost all the information about how the basics of the coma rest function. While the EBSGFramework.Gene_Coma geneClass is a requirement, it can do all of the same things as the [Hediff Adder](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-Adder). The coma information and the hediff information will need to me in separate modExtensions (EBSGFramework.ComaExtension for coma information, and EBSGFramework.EBSGExtension for the hediff adding).

A couple other important notes, causesNeed is required to link the gene to the need, and it is strongly recommended that you use the exclusion tag EBSG_Coma to make it not compatible with Deathrest and any other Coma Gene. While it probably wouldn't break the game when a player has both on the same pawn, and I've done some work to minimize known issues, it's better to be safe and just stop players from having multiple of them on the same pawn:

```
        <geneClass>EBSGFramework.Gene_Coma</geneClass>
        <causesNeed>InsertNeedDefNameHere</causesNeed>
        <exclusionTags>
            <li>EBSG_Coma</li>
        </exclusionTags>
        <modExtensions>
            <li Class="EBSGFramework.ComaExtension">
            </li>
        </modExtensions>
```

Required ComaExtension stuff is listed below. Some of this won't have stuff to use until the next section, but it's still good to make a note:
- comaRestingHediff : The HediffDef to apply to the pawn when they start resting
- comaInterruptedHediff : The HediffDef to apply if the pawn is woken up too soon after starting their rest
- exhaustionHediff : The HediffDef to apply if the need reaches 0
- relatedJob : The JobDef to use when resting needs to start
- noun : What the rest is called. For example, Deathrest uses deathrest
- gerund : What term is used when the rest is occurring. For example, Deathrest uses deathresting

While the below things technically aren't required, it is still recommended that you set them where applicable:
- gainPerDayComatose : Default (0.2) : The rate the need is recovered while comatose. A rate of 0.2 means it takes 5 days to go from completely empty to full
- minComaTicks : Default (30000) : The minimum amount of time the pawn needs to be comatose to avoid the comaInterruptedHediff. While not enforced, this should never take longer than it would take to go from empty to full on the need 
- usesBuildings : Default (True) : If don't plan on making special buildings tied to this gene, then it is recommended you set this to False to stop the gene from trying to look for buildings and to hide the related gizmo
- baseBuildingMax : Default (1) : The base number of special buildings the pawn can have linked to them. Not checked if usesBuildings is False
- wakeCommandTexPath : Default (UI/Gizmos/Wake) : The icon used for the wake gizmo
- autoWakeTexCommandPath : Default (UI/Gizmos/DeathrestAutoWake) : The icon used for the autowake gizmo

Remaining stuff:
- needBedOutOfSunlight : Default (False) : When true, this acts similarly to Deathrest where the pawn will be woken up/can't go to sleep when 
- restingMote : Mote created while the pawn is comatose
- chamberName : Default ({noun} chamber) : Normally this throws the string that you put for noun in front of the word chamber, but you can overwrite it. This is only applicable if useBuildings is not False
- fallStat : The StatDef that multiplies how quickly the need falls
- riseStat : The StatDef that affects both how quickly the need recovers while resting and the minimum amount of time they must rest

---

# The Other Basics

At this point we need to take care of the remaining basics, starting with the need. Most of it is just standard NeedDef stuff, with the exception of the class and a modExtension that links it back to the gene. You can copy paste this example and tweak stuff to your preference:

```
    <NeedDef>
        <defName>Hibernation</defName>
        <label>hibernation</label>
        <needClass>EBSGFramework.Need_ComaGene</needClass>
        <description>.</description>
        <baseLevel>0.01</baseLevel>
        <fallPerDay>0.05</fallPerDay>
        <listPriority>600</listPriority>
        <major>true</major>
        <minIntelligence>ToolUser</minIntelligence>
        <onlyIfCausedByGene>true</onlyIfCausedByGene>
        <modExtensions>
            <li Class="EBSGFramework.ComaExtension">
                <relatedGene>Hibernation</relatedGene>
            </li>
        </modExtensions>
    </NeedDef>
```

The JobDef requires even less than the need def. The only things that are absolutely required are the driverClass and the coma extension linking to the gene. This can be copy pasted for your own use, with the defName and reportString being freely changeable

```
    <JobDef>
        <defName>Hibernate</defName>
        <driverClass>EBSGFramework.JobDriver_GeneComa</driverClass>
        <reportString>hibernating.</reportString>
        <modExtensions>
            <li Class="EBSGFramework.ComaExtension">
                <relatedGene>Hibernation</relatedGene>
            </li>
        </modExtensions>
    </JobDef>
```

For the hediff defs, I won't be making any code here because there isn't anything special with them. The gene itself keeps track of what hediffs are correct, and handles adding and removing them. Almost everything else involving the hediffs are standard hediff things though, so you can set stat offsets and comps like normal.

The only notes I have are that all three should only have 1 stage, and the comaRestingHediff should set the consciousness max to 0.1 to ensure the pawn doesn't start trying to run around. It should also have isBad and everCurableByItem set to false to be extra safe. Neither of us expect people to try to use a healer serum on a coma resting pawn, but tempting fate is ill advised.

If you want a ThoughtDef associated with exhaustion, you can use the vanilla ThoughtWorker_Hediff workerClass on a thought to link a thought to that hediff. I've added an example of this below:

```
    <ThoughtDef>
        <defName>HibernationExhaustion</defName>
        <workerClass>ThoughtWorker_Hediff</workerClass>
        <validWhileDespawned>true</validWhileDespawned>
        <hediff>HibernationExhaustion</hediff>
        <stages>
            <li>
                <label>exhaustion</label>
                <description>It's been too long since I've hibernated. I can feel my thoughts getting sluggish.</description>
                <baseMoodEffect>-10</baseMoodEffect>
            </li>
        </stages>
    </ThoughtDef>
```

---

### Basic Example

This example creates a hibernation type gene that forces a pawn to go to sleep for an entire day or two 

```
    <GeneDef>
        <defName>Hibernation</defName>
        <label>hibernation</label>
        <description>Carriers of this gene must regularly hibernate for two full days so their body's natural cycle can continue without issue.</description>
        <iconPath>UI/Icons/Genes/Gene_HairColor</iconPath>
        <displayCategory>Miscellaneous</displayCategory>
        <geneClass>EBSGFramework.Gene_Coma</geneClass>
        <causesNeed>Hibernation</causesNeed>
        <exclusionTags>
            <li>EBSG_Coma</li>
        </exclusionTags>
        <modExtensions>
            <li Class="EBSGFramework.ComaExtension">
                <relatedNeed>Hibernation</relatedNeed>
                <comaRestingHediff>Hibernation</comaRestingHediff>
                <comaInterruptedHediff>InterruptedHibernation</comaInterruptedHediff>
                <exhaustionHediff>HibernationExhaustion</exhaustionHediff>
                <gainPerDayComatose>0.5</gainPerDayComatose> <!--Takes 2 days to go from 0 to full-->
                <minComaTicks>60000</minComaTicks> <!--Must rest for at least one day or suffer the interrupted hediff-->
                <!--Because no buildings have been made for this gene, we can tell the code to ignore any building related things.
                If you do have buildings, the you won't need the usesBuildings line at all because the code assumes there are buildings by default-->
                <usesBuildings>False</usesBuildings>
                <noun>hibernation</noun> <!--What the coma state is called-->
                <gerund>hibernating</gerund> <!--Term for entering the state-->
                <relatedJob>Hibernate</relatedJob>
            </li>
        </modExtensions>
    </GeneDef>

    <NeedDef>
        <defName>Hibernation</defName>
        <label>hibernation</label>
        <needClass>EBSGFramework.Need_ComaGene</needClass>
        <description>People with the hibernation gene must hibernate every quadrum. While hibernating, the pawn will be sleeping and their wounds will heal slightly faster than they would normally.</description>
        <baseLevel>0.01</baseLevel>
        <fallPerDay>0.05</fallPerDay> <!--Requires hibernation every 20 days-->
        <listPriority>600</listPriority>
        <major>true</major>
        <minIntelligence>ToolUser</minIntelligence>
        <onlyIfCausedByGene>true</onlyIfCausedByGene>
        <modExtensions>
            <li Class="EBSGFramework.ComaExtension">
                <relatedGene>Hibernation</relatedGene>
            </li>
        </modExtensions>
    </NeedDef>

    <HediffDef>
        <defName>Hibernation</defName>
        <label>hibernating</label>
        <description>A deep coma-like sleep that lasts several days and restores the body's resources.</description>
        <everCurableByItem>false</everCurableByItem>
        <isBad>false</isBad>
        <recordDownedTale>false</recordDownedTale>
        <defaultLabelColor>(149, 189, 252)</defaultLabelColor>
        <stages>
            <li>
                <capMods>
                    <li>
                        <capacity>Consciousness</capacity>
                        <setMax>0.1</setMax>
                    </li>
                </capMods>
                <statFactors>
                    <InjuryHealingFactor>1.5</InjuryHealingFactor>
                    <ImmunityGainSpeed>1.5</ImmunityGainSpeed>
                </statFactors>
            </li>
        </stages>
    </HediffDef>
    
    <HediffDef>
        <defName>InterruptedHibernation</defName>
        <label>interrupted hibernation</label>
        <description>Hibernation was interrupted, disrupting the natural cycle of this pawn's body. They will be sick for days while it tries to recover.</description>
        <hediffClass>HediffWithComps</hediffClass>
        <makesSickThought>true</makesSickThought>
        <defaultLabelColor>(0.9, 1.0, 0.35)</defaultLabelColor>
        <initialSeverity>0.001</initialSeverity>
        <comps>
            <li Class="HediffCompProperties_Disappears">
                <disappearsAfterTicks>300000</disappearsAfterTicks>
                <showRemainingTime>true</showRemainingTime>
            </li>
        </comps>
        <stages>
            <li>
                <capMods>
                    <li>
                        <capacity>Consciousness</capacity>
                        <postFactor>0.8</postFactor>
                    </li>
                    <li>
                        <capacity>Moving</capacity>
                        <postFactor>0.9</postFactor>
                    </li>
                    <li>
                        <capacity>Manipulation</capacity>
                        <postFactor>0.9</postFactor>
                    </li>
                </capMods>
            </li>
        </stages>
      </HediffDef>
    
      <HediffDef>
        <defName>HibernationExhaustion</defName>
        <label>hibernation exhaustion</label>
        <description>This person desperately needs to hibernate so their body can recover from its fatigue.</description>
        <defaultLabelColor>(0.9, 1.0, 0.35)</defaultLabelColor>
        <stages>
            <li>
                <capMods>
                    <li>
                        <capacity>Consciousness</capacity>
                        <setMax>0.5</setMax>
                    </li>
                </capMods>
                <statFactors>
                    <InjuryHealingFactor>0.9</InjuryHealingFactor>
                </statFactors>
            </li>
        </stages>
    </HediffDef>    
    
    <JobDef>
        <defName>Hibernate</defName>
        <driverClass>EBSGFramework.JobDriver_GeneComa</driverClass>
        <reportString>hibernating.</reportString>
        <modExtensions>
            <li Class="EBSGFramework.ComaExtension">
                <relatedGene>Hibernation</relatedGene>
            </li>
        </modExtensions>
    </JobDef>

    <ThoughtDef>
        <defName>HibernationExhaustion</defName>
        <workerClass>ThoughtWorker_Hediff</workerClass>
        <validWhileDespawned>true</validWhileDespawned>
        <hediff>HibernationExhaustion</hediff>
        <stages>
            <li>
                <label>exhaustion</label>
                <description>It's been too long since I've hibernated. I can feel my thoughts getting sluggish.</description>
                <baseMoodEffect>-10</baseMoodEffect>
            </li>
        </stages>    
    </ThoughtDef>
```

---

### Buildings and Buffs