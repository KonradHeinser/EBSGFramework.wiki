


---

This example will make wood and either steel or plasteel every 600 ticks. When the pawn dies, or if this hediff is removed, they will drop one more wood log:

```
    <HediffDef ParentName="EBSG_TestHediffBase">
        <defName>EBSG_ThingSpawner</defName>
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_CreateItems">
                <intervalTicks>600</intervalTicks>
                <intervalThings>
                    <li>
                        <li>
                            <thing>Steel</thing>
                            <count>20</count>
                            <weight>9</weight>
                        </li>
                        <li>
                            <thing>Plasteel</thing>
                            <count>10</count>
                        </li>
                    </li>
                    <li>
                        <li><thing>WoodLog</thing></li>
                    </li>
                </intervalThings>
                <onDeathOrRemovalThings>
                    <li>
                        <li><thing>WoodLog</thing></li>
                    </li>
                </onDeathOrRemovalThings>
            </li>
        </comps>
    </HediffDef>
```