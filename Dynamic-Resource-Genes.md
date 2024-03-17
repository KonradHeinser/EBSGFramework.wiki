If you've look at, or even created, resource genes, you know that the process is a sprawling mess of C# with utilities you can't even use. Dynamic Resource Genes(DRGs) seeks to simplify the process of creating new resource genes a lot by turning all of that stuff into something achievable with just xml. This was accomplished by first making me contemplate murder as I double the work normally involved in making a resource gene, then refining whatever that process made into one DRGExtension and many comps.

Just to be clear, don't expect to make weird resource genes like Alpha Gene's metal eaters, because, at least as of time of writing, this doesn't add crazy comps that allow eating non-digestible items or anything else that outlandish. The current system can't do much beyond what hemogen allows, though due to there being a lot of ability comps available in Vanilla code and other frameworks, you can still accomplish a lot.

Now for minor caveats. Interacting with other resources is limited. There is an ability to convert from one DRG to another, but that cannot convert with Hemogen, any SHG resource, or any resource added by a mod that isn't a DRG, unless you use the standard individual cost comps. You also won't get a special alert for your resource, just a generic "low on a resource". There isn't a way to specify what resource, so I left it generic. Additionally, pawns with large amounts of genes on themselves, DRGs or normal, will usually take longer to process.

Enough rambling though, let's get into coding the Resource Gene. If you're just starting, these are in the order you are most likely to need them. For a more complete example of this in use, see [SHG - Just the Radiomancer](https://github.com/KonradHeinser/SHGJustTheRadiomancer).

Basic Mod Extension for genes
```
	<modExtensions>
            <li Class="EBSGFramework.DRGExtension">
            </li>
	</modExtensions>
```

 - [The Genes](https://github.com/KonradHeinser/EBSGFramework/wiki/The-Genes) : Set up the main resource gene and drain/regen genes
 - [Resource Packs](https://github.com/KonradHeinser/EBSGFramework/wiki/Resource-Packs) : Add a special ingestion outcome doer that alters the resource
 - [Craving and Overcharge Hediffs](https://github.com/KonradHeinser/EBSGFramework/wiki/Craving-and-Overcharge-Hediffs) : Hediffs that appear when the resource runs out or sits at the maximum for extended periods of time
 - [Resource Using Abilities](https://github.com/KonradHeinser/EBSGFramework/wiki/Resource-Using-Abilities) : Make abilities that use(or give) the resource
 - [Converting Resources](https://github.com/KonradHeinser/EBSGFramework/wiki/Converting-Resources) : Make abilities that convert one DRG resource into another
 - [Special DRG Abilities](https://github.com/KonradHeinser/EBSGFramework/wiki/DRG-Abilities) : Make abilities similar to non-DRG ones that scale based on a variable amount of the consumed resource
