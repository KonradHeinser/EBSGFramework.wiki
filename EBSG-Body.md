

---

This example replaces the head of the pawn based on the age of the pawn, and when they die it will use the gaunt head as a base (in reality this should use special graphics, not the standard head graphics

```
    <GeneDef>
        <defName>Jaw_ThickeningJaw</defName>
        <label>thickening jaw</label>
        <description>As carriers of this gene age, a cartilage forms at the jaw that makes it appear much thicker than the bone.</description>
        <iconPath>UI/Icons/Genes/Gene_JawBaseline</iconPath>
        <displayCategory>Cosmetic</displayCategory>
        <displayOrderInCategory>89</displayOrderInCategory>
        <geneClass>EBSGFramework.HediffAdder</geneClass> <!--This class is required for automatically refreshing the pawn's appearance as their age changes-->
        <exclusionTags>
            <li>Jaw</li>
        </exclusionTags>
        <modExtensions>
            <li Class="EBSGFramework.EBSGBodyExtension">
                <desHead>Things/Pawn/Humanlike/Heads/Genes/None_Gaunt_Average</desHead>
                <ageGraphics>
                    <li>
                        <ageRange>0~25</ageRange>
                        <head>Things/Pawn/Humanlike/Heads/Genes/None_Gaunt_Average</head>
                    </li>
                    <li>
                        <ageRange>40~9999</ageRange>
                        <head>Things/Pawn/Humanlike/Heads/Male/Male_HeavyJaw_Normal</head> <!--Any pawn that doesn't have the standard female body will use this-->
                        <femaleHead>Things/Pawn/Humanlike/Heads/Female/Female_HeavyJaw_Normal</femaleHead>
                        <!--If referenceGender is set to true, the female heavy jaw is applied to all females, regardless of body type-->
                    </li>
                </ageGraphics>
            </li>
        </modExtensions>
    </GeneDef>
```

### Head Attachment Render Node

---

This example causes pawns to have ears on their head that change based on age

```
    <GeneDef>
        <defName>Ears_ChangingEars</defName>
        <label>changing ears</label>
        <description>As carriers of this gene age, their ears gradually change form.</description>
        <iconPath>UI/Icons/Genes/Gene_EarFloppy</iconPath>
        <displayCategory>Cosmetic</displayCategory>
        <displayOrderInCategory>71</displayOrderInCategory>
        <geneClass>EBSGFramework.HediffAdder</geneClass> <!--This class is required for automatically refreshing the pawn's appearance as their age changes-->
        <renderNodeProperties>
            <li Class="EBSGFramework.PawnRenderNodeProperties_EBSG">
                <nodeClass>EBSGFramework.PawnRenderNode_EBSGAttachmentHead</nodeClass>
                <workerClass>PawnRenderNodeWorker_FlipWhenCrawling</workerClass>
                <texPath>Things/Pawn/Humanlike/HeadAttachments/FloppyEars/FloppyEars</texPath>
                <ageGraphics>
                    <li>
                        <ageRange>0~25</ageRange>
                        <graphic>Things/Pawn/Humanlike/HeadAttachments/PigEars/PigEars</graphic>
                    </li> <!--Between 25 and 30 years old the pawn has human ears-->
                    <li>
                        <ageRange>30~50</ageRange>
                        <female>Things/Pawn/Humanlike/HeadAttachments/PointedEars/PointedEars</female>
                        <graphic>Things/Pawn/Humanlike/HeadAttachments/FloppyEars/FloppyEars</graphic>
                        <referenceGender>True</referenceGender> <!--Makes the female graphic apply to all female pawns, regardless of body type-->
                    </li>
                    <li>
                        <ageRange>50~9999</ageRange>
                        <graphic>Things/Pawn/Humanlike/HeadAttachments/CatEars/CatEars</graphic>
                    </li>
                </ageGraphics>
                <colorType>Skin</colorType>
                <parentTagDef>Head</parentTagDef>
                <useSkinShader>true</useSkinShader>
                <useRottenColor>true</useRottenColor>
                <rotDrawMode>Fresh, Rotting</rotDrawMode>
                <drawData>
                    <defaultData>
                        <layer>70</layer>
                    </defaultData>
                </drawData>
            </li>
        </renderNodeProperties>
        <exclusionTags>
            <li>Ears</li>
        </exclusionTags>
    </GeneDef>
```