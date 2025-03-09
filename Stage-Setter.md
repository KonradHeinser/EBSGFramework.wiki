


---

This simplistic example has 6 stages that the player can switch through. Stages 1, 2, 5, and 6 don't have anything special about them, and can be switched to freely. Stage 3 is labeled as potato in the drop down, changes the icon to a potato, and stuns the pawn for 10 seconds. Stage 4 can only be switched to if the pawn is not suffering from any blood loss:

```
    <HediffDef>
        <defName>StageSetter</defName>
        <label>stage setter</label>
        <description>This is an example.</description>
        <hediffClass>HediffWithComps</hediffClass>
        <stages>
            <li>
                <minSeverity>0.0001</minSeverity>
                <label>Stage 1</label>
            </li>
            <li>
                <minSeverity>1</minSeverity>
                <label>Stage 2</label>
            </li>
            <li>
                <minSeverity>2</minSeverity>
                <label>Stage 3</label>
            </li>
            <li>
                <minSeverity>3</minSeverity>
                <label>Stage 4</label>
            </li>
            <li>
                <minSeverity>4</minSeverity>
                <label>Stage 5</label>
            </li>
            <li>
                <minSeverity>5</minSeverity>
                <label>Stage 6</label>
            </li>
        </stages>
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_StageSetter">
                <iconPath>UI/Icons/Genes/Gene_HairColor</iconPath> <!--Using a generic icon that's I know will be there-->
                <sets>
                    <li />
                    <li />
                    <li>
                        <label>Potato</label>
                        <iconPath>Things/Item/Resource/PlantFoodRaw/Potatoes</iconPath>
                        <ticks>600</ticks>
                    </li>
                    <li>
                        <prerequisites>
                            <hasNoneOfHediffs>
                                <li>BloodLoss</li>
                            </hasNoneOfHediffs>
                        </prerequisites>
                    </li>
                </sets>
            </li>
        </comps>
    </HediffDef>
```