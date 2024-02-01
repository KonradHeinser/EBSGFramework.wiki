This thought worker seeks to make it easy for you to create genes that cause people around them to experience very particular opinions about carriers of specific genes. This allows you to create genes that everyone loves or hates, and also allows you to create genes that only like seeing one of themselves in the colony.

For the basic portions of the ThoughtDef, you'll need a special worker class, along with the EBSGExtension. If you want to check for more than one gene, add however many list items you need:

```
        <thoughtClass>Thought_SituationalSocial</thoughtClass>
        <workerClass>EBSGFramework.ThoughtWorker_Gene_GeneSocial</workerClass>
        <modExtensions>
            <li Class="EBSGFramework.EBSGExtension">
                <checkedGenes>
                    <li></li>
                </checkedGenes>
            </li>
        </modExtensions>
```

Here are all of the tags related to this worker. compoundingHatred is the only non-list tag:
 - checkedGenes : This is the only required tags, unless opinionOfAllOthers is true. The list of items is checked, and if any thought is found, then the opinion becomes active
 - opinionOfAllOthers : Default (False) : Causes the opinion to always be active, or if compounding hatred is true, to add 1 to the stage progress before checking for checkedGenes. You usually want to add a requiredGenes list if you want to make a xenophobe/phile gene
    - nullifyingGenes will check the other pawn's genes instead of checking the carrier's
    - xenophilobic : Default (True) : When deciding on opinions of all others, nullify the thought if the other is the same xenotype. This is to allow xenophiles and xenophobes to use the same gene without having it included in the nullifyingGenes list
 - nullifyingGenes : If a pawn has one of these genes, then they will not have an opinion of the checked genes, and the thought will always be inactive for them. It is important to note that if a checked gene is not on this list, then you'll create a gene that loves/hates others with their gene, or any other checked gene
 - requiredGenes : This acts as a reverse to nullifyingGenes. The pawn must have one of these genes to consider looking through the genes of the pawn they are developing an opinion of
 - compoundingHatred : Default (False) : Named as such because this was initially for negative opinions, this causes the thought stage to increase based on how many of the checked genes are present. If you only have one checkedGene, then this should remain false
    - For example, if you have a ThoughtDef with 3 stages and 5 genes to check. A target that only has 2 of those genes will activate stage 2, while a target with all 5 will activate stage 3 (the maximum stage). 
---

Example from SHG - Just the Psionist. The purpose of the universally liked gene was to increase the opinion everyone had of the Empath by 20, multiplied by whatever their psychic sensitivity is. The gene itself doesn't contain any additional things related to the opinion.

Below is an example of what a xenophile thought would look like. The xenophile gene also doesn't contain any additional things related to the opinion:

```
    <ThoughtDef>
        <defName>SHG_Psionist_UniversallyLiked</defName>
        <thoughtClass>Thought_SituationalSocial</thoughtClass>
        <workerClass>EBSGFramework.ThoughtWorker_Gene_GeneSocial</workerClass>
        <validWhileDespawned>true</validWhileDespawned>
        <effectMultiplyingStat>PsychicSensitivity</effectMultiplyingStat>
        <developmentalStageFilter>Baby, Child, Adult</developmentalStageFilter>
        <stages>
            <li>
                <label>universally liked</label>
                <baseOpinionOffset>20</baseOpinionOffset>
            </li>
        </stages>
        <modExtensions>
            <li Class="EBSGFramework.EBSGExtension">
                <checkedGenes>
                    <li>SHG_Psionist_UniversallyLiked</li>
                </checkedGenes>
            </li>
        </modExtensions>
    </ThoughtDef>

    <ThoughtDef>
        <defName>Xenophile</defName>
        <thoughtClass>Thought_SituationalSocial</thoughtClass>
        <workerClass>EBSGFramework.ThoughtWorker_Gene_GeneSocial</workerClass>
        <validWhileDespawned>true</validWhileDespawned>
        <developmentalStageFilter>Baby, Child, Adult</developmentalStageFilter>
        <requiredGenes>
            <li>Xenophile</li>
        </requiredGenes>
        <stages>
            <li>
                <label>xenophile</label>
                <baseOpinionOffset>10</baseOpinionOffset>
            </li>
        </stages>
        <modExtensions>
            <li Class="EBSGFramework.EBSGExtension">
                <opinionOfAllOthers>True</opinionOfAllOthers>
                <nullifyingGenes>
                    <li>SHG_Psionist_UniversallyLiked</li>
                </nullifyingGenes>
            </li>
        </modExtensions>
    </ThoughtDef>
```