This page will record the latest updates to the framework, and what said updates contain. If I'm presently working on a major update, that update will appear on the top of the list, and will expand based on what the update is almost guaranteed to contain. To make it a bit easier to read, each major update will also start a new section on this list.

---

 - Early 2024: Major update of various parts
    - New things
      - [Ingestible Dependency Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Ingestible-Dependency-Genes) : Create dependency on any ingestible things. This accepts both thing defs and thing categories, and will check ingredient lists (if enabled) to see if a meal the pawn consume happens to fit the criteria
      - [Skill Changing Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Skill-Changing-Genes) : Create genes that alter the passion and level of skills you choose, or completely random ones. This allows for skill changes to be added directly to individual genes so you don't have to rely on the template system
      - [Long Distance Teleport](https://github.com/KonradHeinser/EBSGFramework/wiki/Long-Distance-Teleport) : An upgraded version of the vanilla farskip that replaces the Royalty hard-code with more customization options, from the effecters and sounds to creating a maximum distance and navigator free teleportation

    - Updates
      - [Blood Drain](https://github.com/KonradHeinser/EBSGFramework/wiki/Blood-Drain) can be psychic. This can be added to the comp the same way it would be added to any other ability comp
      - [Dynamic Resource Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/Dynamic-Resource-Genes) gains a cost factor stat (for CompProperties_AbilityResourceCost), and a passive regeneration/drain stat (attached to the main gene)
      - [Give Multiple Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Give-Multiple-Hediffs) can be psychic. The psychic effects can be applied globally like normal ability comps, or on specific hediff sets
      - [Hediff Adder](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-Adder) is extended to include all gene classes added by the framework, including hive genes and additional fertility by age. It is built directly into those classes, so nothing new needs to occur to use the hediff adder
      - [Gene Randomizer](https://github.com/KonradHeinser/EBSGFramework/wiki/Gene-Randomizer) gains removeHediffAfterwards (Default True). When set to false, the hediff in question will try to stick around after creating genes. Should only be set to false if there are other purposes for the hediff that can't be satisfied by adding multiple hediffs
    - More stuff that can't be mentioned until I've solidified the ideas. Check back later

---

 - December 25, 2023 : [Hediff Adder](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-Adder) now can work with Hemogenic Drain genes(with a special class), and both the initial DRG gene, and any drain genes they use
 - December 21, 2023 : [Hediff While Moving](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-While-Moving) gained severity fade options
 - December 17, 2023 : [Hediff While Moving](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-While-Moving) gained severity stuff
 - December 16, 2023 : Official release