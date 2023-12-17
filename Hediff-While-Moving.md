This hediff comp applies other hediffs based on whether the pawn is or is not moving. Because I'm not inventive with these names, they are for exactly what their name says. No s means it accepts one hediffDef, and an s means it accepts a list of hediffDefs. The full list of options are:

Moving
 - hediffWhileMoving : Singular hediff to apply while moving
 - hediffsWhileMoving : List of hediffs to apply while moving
 - initialMovingSeverity : Default (1) : Initial severity for all moving hediffs
 - movingSeverityPerHour : Default (0) : Severity increase for all hediffs for every hour of moving. If your hediff's max severity is greater than 1, this is probably going to be really high

Not moving
 - hediffWhileNotMoving : Singular hediff to apply while not moving
 - hediffsWhileNotMoving : List of hediffs to apply while not moving
 - initialNotMovingSeverity : Default (1) : Initial severity for all not moving hediffs
 - notMovingSeverityPerHour : Default (0) : Severity increase for all hediffs for every hour of not moving. If your hediff's max severity is greater than 1, this is probably going to be really high

---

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
                <movingSeverityPerHour>1</movingSeverityPerHour> <!--When using this, you should probably have 1 be a really high severity to the hediff as the pawn won't be moving a lot, and making maxSeverity on the hediff in question too high will probably just complicate things-->
                <hediffsWhileNotMoving> <!--s, so it's list-->
                    <li>EBSG_Standing</li>
                </hediffsWhileNotMoving>
                <initialNotMovingSeverity>2</initialNotMovingSeverity> <!--Not moving now starts at 2, but due to a lack of severity/hour, doesn't move-->
            </li>
        </comps>
    </HediffDef>

    <HediffDef>
        <defName>EBSG_Moving</defName>
        <label>we are moving!</label>
        <description>This hediff says we are moving right now.</description>
        <maxSeverity>2.0</maxSeverity>
    </HediffDef>

    <HediffDef>
        <defName>EBSG_Standing</defName>
        <label>we are standing</label>
        <description>This hediff says we are standing still.</description>
        <maxSeverity>2.0</maxSeverity>
    </HediffDef>
```