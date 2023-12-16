This comp creates other hediffs when thresholds are passed, and if they exist it will change their severity based on the set's severityPerDay. The first part to set up is the list of hediffSets.

```
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_CreateOtherHediffs">
                <hediffSets>
                    <li> <!--Depending on the number of sets, you may need a lot more of these-->
                    </li>
                </hediffSets>
            </li>
        </comps>
```

The options you can add to each set are:
 - hediffDefs : A list of hediff defs
 - hediffDef : A specific hediff def
 - bodyPart : A chosen part to target. If null, it will apply to whole body
 - initialSeverity : Default (1) : If the hediff doesn't exist already, it's applied at this severity
 - severityPerDay : Default (0) : If the hediff does exist already, change it's value based on this
 - minSeverity : Default (0) : Only active if this comp's hediff has a severity above this threshold
 - maxSeverity : Default (9999) : Only active if this comp's hediff has a severity below this threshold

At this point in time, there is not a full example to provide