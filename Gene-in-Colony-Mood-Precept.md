This workerClass applies one of 3 stages. In the first stage, the worker found no matches when it checked the relatedGene. The second stage is used when at least one match was found, but the leader does not meet the criteria. The third one is active when the leader does meet the criteria.

Adapted examples from Superhero Genes
``` 
    <!--Seeing if anyone has the gene-->
    <ThoughtDef>
        <defName>SHG_SuperColonist_Revered</defName>
        <thoughtClass>Thought_Situational</thoughtClass>
        <workerClass>EBSGFramework.ThoughtWorker_Precept_RelatedGeneColonist</workerClass>
        <nullifiedIfNotColonist>true</nullifiedIfNotColonist>
        <stages>
            <li>
                <label>no supers</label>
                <description>We don't have any supers here that can help us.</description>
                <baseMoodEffect>-5</baseMoodEffect>
            </li>
            <li>
                <label>no super leader</label>
                <description>Without a super leader, our colony feels incomplete and pointless. We should make a super our leader.</description>
                <baseMoodEffect>-3</baseMoodEffect>
            </li>
            <li>
                <label>super leader</label>
                <description>The super's presence is a great honor. May they live forever.</description>
                <baseMoodEffect>5</baseMoodEffect>
            </li>
        </stages>
        <modExtensions>
            <li Class="EBSGFramework.EBSGExtension">
                <relatedGene>SuperHeroBase</relatedGene> <!--Only checks colonists. Slaves and Prisoners are ignored-->
            </li>
        </modExtensions>
    </ThoughtDef>

    <!--Seeing if the gene is not present on someone-->
    <ThoughtDef>
        <defName>SHG_SuperColonist_Supremacy</defName>
        <thoughtClass>Thought_Situational</thoughtClass>
        <workerClass>EBSGFramework.ThoughtWorker_Precept_RelatedGeneColonist</workerClass>
        <nullifiedIfNotColonist>true</nullifiedIfNotColonist>
        <stages>
            <li>
                <label>no non-supers</label> <!--Nobody is missing the Superhero Gene-->
                <description>We don't have any non-supers tainting our colony.</description>
                <baseMoodEffect>10</baseMoodEffect>
            </li>
            <li>
                <label>Non-supers</label> <!--At least one person is missing the Superhero Gene-->
                <description>We have a non-super colonist in our midst. Maybe we should send them to the front lines.</description>
                <baseMoodEffect>-10</baseMoodEffect>
            </li>
            <li>
                <label>non-super leader</label> <!--The leader is missing the Superhero Gene-->
                <description>A non-super leader!? This must be rectified by any means.</description>
                <baseMoodEffect>-20</baseMoodEffect>
            </li>
        </stages>
        <modExtensions>
            <li Class="EBSGFramework.EBSGExtension">
                <relatedGene>SuperHeroBase</relatedGene>
                <checkNotPresent>True</checkNotPresent> <!--Only checks colonists. Slaves and Prisoners are ignored-->
            </li>                                       <!--Iguanas are ignored too-->
        </modExtensions>
    </ThoughtDef>
```