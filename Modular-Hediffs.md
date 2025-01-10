This hediff comp (and optional classes) allow you to make hediffs that can be installed and uninstalled with an item, the most common example being implant hediffs like limb replacements that can be swapped at will. This module nature is all centered around one core hediff that uses the HediffCompProperties_Modular comp:

```
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_Modular">
                <slots>
                    <li>
                        <slotID>UniqueishID</slotID>
                        <slotName>Name</slotName>
                        <capacity>-1</capacity>
                    </li>
                </slots>
            </li>
        </comps>
```

When any of the ThingDefs that install parts looks for a slot, it checks the hediffs the pawn has for this modular hediff comp to install into. These are the options available within the comp:
- dropModulesOnRemoval : Default (True) : When the hediff is removed, anything currently slotted in will try to drop
- slots : A special list of items that specifies what the hediff makes available for the pawn
   - slotID : This is akin to a defName for a slot. The ThingDefs we will discuss later have a list of slotIDs that they look for, and if any of them match with this one, then the ThingDef will view this as a valid hediff
     - While these would normally need to be unique, there may be some instances where you want other mods to interact with this without making compatibility patches constantly. If the modular hediff replaces a part, make your slotID have the name of the part it's replacing followed by the word Socket. For example, if it's installed in the shoulder to replace the arm, use armSocket. For hands use handSocket, legs use legSocket, etc. 
   - slotName : This is the label associated with the slot. It's generally only shown when parts are being installed or removed
   - capacity : Default (-1) : How many parts can be installed there

---


I'll be back to finish this page, I just needed to rest.


---

This example is a slight variation of the one used by DetVisor for the stoneborn series. It has two separate arms that can be installed into the multi-arm socket. The carrier arm uses the stageOverlays method of affecting stats to provide an example of how that would look: 

```
    <HediffDef ParentName="AddedBodyPartBase">
        <defName>DV_SocketJoint_Shoulder</defName>
        <label>multi-arm socket</label>
        <labelNoun>a multi-arm socket</labelNoun>
        <description>A shoulder replacement multi-arm socket.</description>
        <defaultInstallPart>Shoulder</defaultInstallPart>
        <hediffClass>EBSGFramework.Hediff_ModularAddedPart</hediffClass>
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_Modular">
                <slots>
                    <li>
                        <slotID>armSocket</slotID>
                        <slotName>Arm Socket</slotName>
                        <capacity>1</capacity>
                    </li>
                </slots>
            </li>
        </comps>
        <addedPartProps>
            <solid>true</solid>
            <partEfficiency>1</partEfficiency>
        </addedPartProps>
    </HediffDef>

    <ThingDef Name="MultiArmBionicDwarven" ParentName="BodyPartBase" Abstract="True">
        <techLevel>Spacer</techLevel>
        <thingSetMakerTags><li>RewardStandardMidFreq</li></thingSetMakerTags>
        <comps>
            <li Class="CompProperties_Usable">
                <compClass>EBSGFramework.CompUsable_HediffModule</compClass>
                <useJob>EBSG_InstallItem</useJob>
                <useDuration>50</useDuration>
            </li>
        </comps>
        <thingCategories>
            <li>BodyPartsBionic</li>
        </thingCategories>
        <graphicData>
            <texPath>Things/Item/Health/HealthItem</texPath>
            <shaderType>CutoutComplex</shaderType>
            <graphicClass>Graphic_Single</graphicClass>
            <drawSize>0.90</drawSize>
        </graphicData>
        <tradeTags>
            <li>Bionic</li>
        </tradeTags>
        <techHediffsTags>
            <li>Advanced</li>
        </techHediffsTags>
        <statBases>
            <WorkToMake>32000</WorkToMake>
        </statBases>
        <recipeMaker>
            <displayPriority>600</displayPriority>
            <workSpeedStat>GeneralLaborSpeed</workSpeedStat>
            <workSkill>Crafting</workSkill>
            <effectWorking>Smith</effectWorking>
            <soundWorking>Recipe_Smith</soundWorking>
            <recipeUsers>
                <li>TableMachining</li>
            </recipeUsers>
            <skillRequirements>
                <Crafting>9</Crafting>
            </skillRequirements>
            <unfinishedThingDef>UnfinishedHealthItemProsthetic</unfinishedThingDef>
        </recipeMaker>
    </ThingDef>

    <ThingDef ParentName="MultiArmBionicDwarven">
        <defName>DV_CarrierArmThing</defName>
        <label>carrier multi-arm</label>
        <description>A heavy bionic multi-arm designed to be mounted on the shoulder blades to aid in various tasks, with neural conduits passing through the arm's body that let the user control its actions. This arm is designed for carrying heavy things, its hydraulic muscles and tough joints make lifting anything a piece of cake, The metal fists also make them great emergency weapons.</description>
        <comps>
            <li Class="EBSGFramework.CompProperties_UseEffectHediffModule">
                <slotIDs>
                    <li>armSocket</li>
                </slotIDs>
                <requiredCapacity>1</requiredCapacity>
                <ejectable>true</ejectable>
                <ejectSound>Metal_Drop</ejectSound>
                <hediffs>
                    <li>DV_CarrierMultiarm</li>
                </hediffs>
                <stageOverlays>
                    <li>
                        <statOffsets>
                            <CarryingCapacity>1.3</CarryingCapacity>
                        </statOffsets>
                        <capMods>
                            <li>
                                <capacity>Moving</capacity>
                                <offset>-0.1</offset>
                            </li>
                        </capMods>
                    </li>
                </stageOverlays>
            </li>
        </comps>
        <costList>
            <Plasteel>35</Plasteel>
            <Steel>50</Steel>
            <ComponentSpacer>6</ComponentSpacer>
        </costList>
    </ThingDef>

    <HediffDef ParentName="ImplantHediffBase">
        <defName>DV_CarrierMultiarm</defName>
        <label>carrier multi-arm</label>
        <labelNoun>a carrier arm</labelNoun>
        <description>A heavy bionic multi-arm designed to aid in lifting and carrying.</description>
        <defaultInstallPart>Shoulder</defaultInstallPart>
        <comps>
            <li Class="HediffCompProperties_VerbGiver">
                <tools>
                    <li>
                        <label>carrier arm</label>
                        <capacities>
                            <li>Blunt</li>
                        </capacities>
                        <power>16</power>
                        <cooldownTime>2.5</cooldownTime>
                        <alwaysTreatAsWeapon>true</alwaysTreatAsWeapon>
                        <soundMeleeHit>MeleeHit_BionicPunch</soundMeleeHit>
                        <soundMeleeMiss>MeleeMiss_BionicPunch</soundMeleeMiss>
                    </li>
                </tools>
            </li>
        </comps>
        <addedPartProps>
            <solid>true</solid>
            <partEfficiency>1.10</partEfficiency>
        </addedPartProps>
    </HediffDef>

    <ThingDef ParentName="MultiArmBionicDwarven">
        <defName>DV_AssistantArmThing</defName>
        <label>assistant multi-arm</label>
        <description>A heavy bionic multi-arm designed to be mounted on the shoulder blades to aid in various tasks, with neural conduits passing through the arm's body that let the user control its actions. This arm is designed for aiding in general labor, from crafting weapons to brewing drinks, it is versatile and quite articulated.</description>
        <comps>
        <li Class="EBSGFramework.CompProperties_UseEffectHediffModule">
            <slotIDs>
                <li>armSocket</li>
            </slotIDs>
            <requiredCapacity>1</requiredCapacity>
            <ejectable>true</ejectable>
            <installSound></installSound>
            <ejectSound>Metal_Drop</ejectSound>
            <hediffs>
                <li>DV_AssistantMultiarm</li>
            </hediffs>
        </li>
        </comps>
        <costList>
            <Plasteel>30</Plasteel>
            <Steel>30</Steel>
            <ComponentSpacer>5</ComponentSpacer>
        </costList>
    </ThingDef>

    <HediffDef ParentName="ImplantHediffBase">
        <defName>DV_AssistantMultiarm</defName>
        <label>assistant multi-arm</label>
        <labelNoun>an assistant arm</labelNoun>
        <description>A heavy bionic multi-arm designed to aid in general labor.</description>
        <defaultInstallPart>Shoulder</defaultInstallPart>
        <stages>
        <li>
            <capMods>
                <li>
                    <capacity>Moving</capacity>
                    <offset>-0.08</offset>
                </li>
                <li>
                    <capacity>Manipulation</capacity>
                    <postFactor>1.12</postFactor>
                </li>
            </capMods>
        </li>
        </stages>
        <comps>
            <li Class="HediffCompProperties_VerbGiver">
                <tools>
                    <li>
                        <label>assistant arm</label>
                        <capacities>
                        <li>Blunt</li>
                        </capacities>
                        <power>11</power>
                        <cooldownTime>2.8</cooldownTime>
                        <alwaysTreatAsWeapon>true</alwaysTreatAsWeapon>
                        <soundMeleeHit>MeleeHit_BionicPunch</soundMeleeHit>
                        <soundMeleeMiss>MeleeMiss_BionicPunch</soundMeleeMiss>
                    </li>
                </tools>
            </li>
        </comps>
        <addedPartProps>
            <solid>true</solid>
            <partEfficiency>1.10</partEfficiency>
        </addedPartProps>
    </HediffDef>
```
