I'd like to start by explaining what brought this around, since I like to think it helps with understand what this comp's purpose is. This started due to an issue I had with Superhero Genes growing far more than initially planned. The Villains and Stereotypes add-on sought to add a powerful enemy faction that used super genes, which required a bunch of xenotypes. Then I started making super powers, and the number of xenotypes I would have had to make increased even more, which would flood the xenotype list. 7 Basic supers, 7 combative mancers, 6 support xenotypes, and so on. The solution was to make something that would add a whole list of genes randomly chosen from one of my lists. Thus was born the GainRandomGeneSet comp.

In short, this can be used to add a bunch of genes to a pawn post spawn with just one hediff. It was set up to create a random "xenotype", but I've also used it to add singular genes with items, which looked kinda like this.

```
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_GainRandomGeneSet">
                <alwaysAddedGenes>
                    <li>SuperHeroBase</li>
                </alwaysAddedGenes>
            </li>
        </comps>
```

---

These are all the tags that can be added to the comp:
 - removeGenesFromOtherLists : Default (true) : While true, when a random set is selected it will remove the genes from all the other sets that are on the pawn. Individual sets can choose to ignore this
 - inheritable : Default (true) : Dictates if the genes created are inherited. Individual sets can override this
 - delayTicks : Default (10) : If this is just something you want the pawn to use when spawned, the default is good. Otherwise, you can create a delay for activation. The minimum is 10
 - minSeverity : Default (0) : Causes the comp to only activate if the hediff's severity is over this value
 - maxSeverity : Default (999) : See above, but below this value
 - alwaysAddedGenes : Regardless of chosen set, genes on this list are always added. This is the first step of the gene changing process
 - alwaysRemovedGenes : List of genes to always remove. Removing these genes is the last step
 - geneSets : This is the list of gene lists. The simple appearance of it looks similar to this
 - removeHediffAfterwards : Default (True) : If you can't apply multiple hediffs for some reason and need this hediff to do more, set this to false

```
                <geneSets>
                    <li> <!--Basic-->
                        <geneSet />
                    </li>
                    <li> <!--Brainiac-->
                        <geneSet>
                            <li>SuperIntelligence</li>
                            <li>SuperPerception</li>
                            <li>UnsuperHealing</li>
                            <li>AntisuperHealing</li>
                            <li>Body_Thin</li>
                        </geneSet>
                    </li>
                    <li> <!--Influencer-->
                        <geneSet>
                            <li>SuperPerception</li>
                            <li>UnsuperDurability</li>
                            <li>UnsuperPrecision</li>
                            <li>UnsuperStrength</li>
                            <li>AntisuperStrength</li>
                            <li>SuperPersuasion</li>
                            <li>Body_Thin</li>
                        </geneSet>
                    </li>
                </geneSets>
```

The more "advanced" options that can be included in each set (within the li, not the gene list) are:
 - weightOfGeneSet : Default (1) : Alters how likely it is that this item will be chosen using a weighted average
 - reverseInheritence : Default (false) : This set does the reverse of what the inheritable tag says
 - alwaysRemoveGenes : Default (false) : If true, the geneSet will be removed even if removeGenesFromOtherLists is false

---

Adapted example from Superhero Genes - Villains and Stereotypes, specifically the gene randomizer for combative mancers.

```
    <HediffDef ParentName="SHG_XenotypeRandomizerHediff">
        <defName>SHG_RandomMundaneMancer</defName>       
        <comps>
            <li Class="EBSGFramework.HediffCompProperties_GainRandomGeneSet">
                <alwaysRemovedGenes>
                    <li>SHG_RandomMundaneMancer</li>
                </alwaysRemovedGenes>
                <geneSets>
                    <li> <!--Electromancer-->
                        <geneSet>
                            <li>SHG_Archetypes_Electromancer</li>
                            <li>UnsuperIntelligence</li>
                            <li>AntisuperIntelligence</li>
                            <li>SuperSpeed</li>
                            <li>UnsuperStrength</li>
                            <li>AntisuperStrength</li>
                        </geneSet>
                    </li>
                    <li> <!--Petrimancer-->
                        <geneSet>
                            <li>SHG_Archetypes_Petrimancer</li>
                            <li>SuperDurability</li>
                            <li>UnsuperHealing</li>
                            <li>AntisuperHealing</li>
                        </geneSet>
                    </li>
                    <li> <!--Pyromancer-->
                        <geneSet>
                            <li>SHG_Archetypes_Pyromancer</li>
                            <li>UnsuperIntelligence</li>
                            <li>SuperPerception</li>
                            <li>UnsuperPersuasion</li>
                            <li>AntisuperPersuasion</li>
                            <li>UnsuperStrength</li>
                        </geneSet>
                    </li>
                    <li> <!--Cryomancer-->
                        <geneSet>
                            <li>SHG_Archetypes_Cryomancer</li>
                            <li>SuperDurability</li>
                            <li>UnsuperHealing</li>
                            <li>AntisuperHealing</li>
                            <li>SuperPerception</li>
                            <li>UnsuperSpeed</li>
                            <li>AntisuperSpeed</li>
                        </geneSet>
                    </li>
                    <li> <!--Caustimancer-->
                        <geneSet>
                            <li>SHG_Archetypes_Caustimancer</li>
                            <li>SuperIntelligence</li>
                            <li>UnsuperPersuasion</li>
                            <li>AntisuperPersuasion</li>
                            <li>UnsuperSpeed</li>
                        </geneSet>
                    </li>
                    <li> <!--Toximancer-->
                        <geneSet>
                            <li>SHG_Archetypes_Toximancer</li>
                            <li>SuperHealing</li>
                            <li>UnsuperPrecision</li>
                            <li>AntisuperPrecision</li>
                        </geneSet>
                    </li>
                    <li> <!--Hydromancer-->
                        <geneSet>
                            <li>SHG_Archetypes_Hydromancer</li>
                            <li>UnsuperDurability</li>
                            <li>UnsuperHealing</li>
                            <li>AntisuperHealing</li>
                            <li>SuperPrecision</li>
                            <li>UnsuperStrength</li>
                        </geneSet>
                    </li>
                </geneSets>
            </li>
        </comps>
    </HediffDef>
```