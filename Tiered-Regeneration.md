This comp heals the pawn's injuries and regrows lost parts based on the regenSets you set. Parts regrow instantly when the timer runs out, but if they are interrupted, then the progress is lost. By default, the healing will choose between regrowing and healing, and prioritize regrowing (if permitted by set). These are handled by the tags healWhileRegrowing and prioritizeHeal. This is what the hediffComp looks like with all the default values:

```
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_TieredRegeneration">
                <healWhileRegrowing>false</healWhileRegrowing> <!--If true, all of the sets will try to keep both regrowth and healing active-->
                <prioritizeHeal>false</prioritizeHeal> <!--If true, all of the sets will try to heal and injury before regrowing a part-->
                <regenSets>
                    <li>
                        <ticksToRegrowPart>0</ticksToRegrowPart> <!--Disabled by default, any value over 0 enables it-->
                        <ticksToHealInterval>100</ticksToHealInterval>

 <!--If either ticks per tick are used, their relevant intervals probably shouldn't change much. 
These can be used to change how much impact going to a new set has on heals started before the shift-->
                        <regrowTicksPerTick>1</regrowTicksPerTick>
                        <healTicksPerTick>1</healTicksPerTick>

                        <repeatHealCount>1</repeatHealCount> <!--Number of times to randomly choose a wound-->
                        <healAmount>0.1</healAmount> <!--Severity change on wounds-->
                        <maxSeverity>0</maxSeverity> <!--Hediff exists-->
                        <maxSeverity>999.9</maxSeverity> <!--Probably an unreachable value unless you have a really weird hediff-->
                    </li>
                </regenSets>
            </li>
        </comps>
```

Important Notes: Only the first matching set is used, so set overlap won't cause double-healing or something similar. When entering a new set, regrowth and healing are only interrupted if the new regeneration set does not allow for regrowth/healing. Also, the process will still have the same time remaining unless the TicksPerTicks values are different.

---

Adapted code of the Superhero Genes ability, Regenesis. This ability applied a hediff that kept gaining severity over time, increasing healing as it goes. These are the hediff comps it used:

```
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_TieredRegeneration">
                <regenSets>
                    <li>
                        <repeatHealCount>1</repeatHealCount>
                        <healAmount>0.1</healAmount>
                        <maxSeverity>1</maxSeverity>
                    </li>
                    <li>
                        <repeatHealCount>10</repeatHealCount>
                        <healAmount>0.1</healAmount>
                        <minSeverity>1.001</minSeverity>
                        <maxSeverity>2</maxSeverity>
                    </li>
                    <li>
                        <ticksToRegrowPart>300000</ticksToRegrowPart>
                        <repeatHealCount>10</repeatHealCount>
                        <healAmount>0.1</healAmount>
                        <minSeverity>2.001</minSeverity>
                        <maxSeverity>3</maxSeverity>
                    </li>
                    <li>
                        <ticksToRegrowPart>120000</ticksToRegrowPart>
                        <repeatHealCount>10</repeatHealCount>
                        <healAmount>0.3</healAmount>
                        <minSeverity>3.001</minSeverity>
                    </li>
                </regenSets>
            </li>
            <li Class="HediffCompProperties_SeverityPerDay">
                <severityPerDay>0.2</severityPerDay>
            </li>
        </comps>
```