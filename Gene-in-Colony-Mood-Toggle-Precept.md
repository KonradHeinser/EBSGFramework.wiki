This thought precept acts mostly the same as the full colony mood thought, but only has one stage. If anyone in the colony meets the criteria, the stage is active. This also accepts the checkNotPresent tag, it just isn't demonstrated in the adapted example.

```
    <ThoughtDef>
        <defName>SHG_SuperColonist_Loved</defName>
        <thoughtClass>Thought_Situational</thoughtClass>
        <workerClass>EBSGFramework.ThoughtWorker_Precept_RelatedGenePresent</workerClass>
        <nullifiedIfNotColonist>true</nullifiedIfNotColonist>
        <stages>
            <li>
                <label>super among us</label>
                <description>There is a super in our group. Things are looking up for us!</description>
                <baseMoodEffect>2</baseMoodEffect>
            </li>
        </stages>
        <modExtensions>
            <li Class="EBSGFramework.EBSGExtension">
                <relatedGene>SuperHeroBase</relatedGene>
            </li>
        </modExtensions>
    </ThoughtDef>
```