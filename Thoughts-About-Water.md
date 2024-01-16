This workerClass allows you to create traits and genes that create moods effects based on the water around them while they are on a map. Th first step is to make a thought that uses the class and has at least 2 stages, the first for no water, and every stage after for varying levels of water. You can make the basic no water/water stages turn the thought inactive (nothing appears on needs page) by making the baseMoodEffect to 0:

```
    <ThoughtDef>
        <defName>WaterLover</defName>
        <workerClass>EBSGFramework.ThoughtWorker_NearWater</workerClass>
        <stages>
            <li>
                <label>no water</label>
                <description>There isn't any water nearby.</description>
                <baseMoodEffect>-10</baseMoodEffect>
            </li>
            <li>
                <label>water</label>
                <description>There's some water nearby.</description>
                <baseMoodEffect>10</baseMoodEffect>
            </li>
        </stages>
    </ThoughtDef>
```

In the above state, the thought will toggle between the two thoughts depending on if the pawn is standing in water at that moment. It will also be active for every single pawn unless some limiters are added, either using the vanilla requiredTraits or requiredGenes, or using the EBSG Extension's relatedGenes if you want multiple genes to have access to the thought individually

```
        <requiredTraits>
            <li>InsertDefNameHere</li>
        </requiredTraits>

        <requiredGenes>
            <li>InsertDefNameHere</li>
        </requiredGenes>

        <modExtensions>
            <li Class="EBSGFramework.EBSGExtension">
                <relatedGenes>
                    <li>InsertDefNameHere</li>
                </relatedGenes>
            </li>
        </modExtensions>

```

Any customization beyond this point will require the EBSGExtension, so if you want to increase the check distance or want to create multiple stages of water liking, make sure your ThoughtDef has the extension attached to it with whatever distance you desire set inside it:

```
        <modExtensions>
            <li Class="EBSGFramework.EBSGExtension">
                <maxWaterDistance>5</maxWaterDistance> <!--Extends what the pawn considers to be in water to include water within 5 tiles-->
            </li>
        </modExtensions>
```

You can make the thought use multiple levels by adding a list of thresholds in the extension. These thresholds are the number of water tiles within your set radius, and each threshold requires its own stage. If your thought is using thresholds, setting baseMoodEffect to 0 only makes the no water stage turn the thought inactive:

```
        <modExtensions>
            <li Class="EBSGFramework.EBSGExtension">
                <maxWaterDistance>5</maxWaterDistance> <!--Extends what the pawn considers to be in water to include water within 5 tiles-->
                <thresholds>
                    <li>1</li>
                    <li>3</li>
                    <li>5</li>
                    <li>10</li>
                </thresholds>
            </li>
        </modExtensions>
```

---

Example of a thought that provides increased mood the more water is nearby, up to 40 if there are 10 water tiles within a radius of 5

```
    <ThoughtDef>
        <defName>WaterLover</defName>
        <workerClass>EBSGFramework.ThoughtWorker_NearWater</workerClass>
        <validWhileDespawned>false</validWhileDespawned>
        <developmentalStageFilter>Baby, Child, Adult</developmentalStageFilter>
        <requiredTraits>
            <li>WaterLover</li>
        </requiredTraits>
        <stages>
            <li>
                <label>no water</label>
                <description>There isn't any water nearby.</description>
                <baseMoodEffect>-10</baseMoodEffect>
            </li>
            <li>
                <label>water</label>
                <description>There's some water nearby.</description>
                <baseMoodEffect>10</baseMoodEffect>
            </li>
            <li>
                <label>water</label>
                <description>There's plenty of water nearby.</description>
                <baseMoodEffect>20</baseMoodEffect>
            </li>
            <li>
                <label>water</label>
                <description>There's a whole bunch of water nearby!</description>
                <baseMoodEffect>30</baseMoodEffect>
            </li>
            <li>
                <label>water!</label>
                <description>I'm surrounded by water!</description>
                <baseMoodEffect>40</baseMoodEffect>
            </li>
        </stages>
        <modExtensions>
            <li Class="EBSGFramework.EBSGExtension">
                <maxWaterDistance>5</maxWaterDistance>
                <thresholds>
                    <li>1</li>
                    <li>3</li>
                    <li>5</li>
                    <li>10</li>
                </thresholds>
            </li>
        </modExtensions>
    </ThoughtDef>
```