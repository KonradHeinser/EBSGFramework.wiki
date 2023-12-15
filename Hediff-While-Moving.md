This hediff comp applies other hediffs based on whether the pawn is or is not moving. The four tags for specifying hediffs are hediffWhileMoving, hediffsWhileMoving, hediffWhileNotMoving, and hediffsWhileNotMoving. Because I'm not inventive with these names, they are for exactly what their name says. No s means it accepts one hediffDef, and an s means it accepts a list of hediffDefs. 

Example of a really basic hediff that applies hediffs based on movement:

```
    <HediffDef>
        <defName>EBSG_CheckingMovement</defName>
        <label>checking movement</label>
        <description>This hediff is looking for movement.</description>
        <hediffClass>HediffWithComps</hediffClass>
	<scenarioCanAdd>false</scenarioCanAdd>
	<maxSeverity>1.0</maxSeverity>
	<isBad>false</isBad>
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_HediffWhileMoving">
                <hediffWhileMoving>EBSG_Moving</hediffWhileMoving> <!--No s, so it's alone-->
                <hediffsWhileNotMoving> <!--s, so it's list-->
                    <li>EBSG_Standing</li>
                </hediffsWhileNotMoving>
            </li>
        </comps>
    </HediffDef>

    <HediffDef ParentName="EBSG_HiveMindHediffBase">
        <defName>EBSG_Moving</defName>
        <label>we are moving!</label>
        <description>This hediff says we are moving right now.</description>
    </HediffDef>

    <HediffDef>
        <defName>EBSG_Standing</defName>
        <label>we are standing</label>
        <description>This hediff says we are standing still.</description>
    </HediffDef>

```