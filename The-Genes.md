The most important portion of the DRG system is the Resource Gene itself. This is the gene referenced by all other parts of the system, and handles the bars, the hediffs, and even the primary resource packs pawns look for. A lot of this system is handled by the normal GeneDef stuff, meaning all DRGs should have this stuff within the GeneDef itself:

```
        <geneClass>EBSGFramework.ResourceGene</geneClass>
        <resourceGizmoThresholds>
            <li>0.25</li>
            <li>0.5</li>
            <li>0.75</li>
        </resourceGizmoThresholds>
        <resourceGizmoType>EBSGFramework.GeneGizmo_ResourceGene</resourceGizmoType> <!--If you have a GeneGizmo_Resource error, it's because you forgot this-->
        <showGizmoOnWorldView>false</showGizmoOnWorldView>
        <showGizmoWhenDrafted>true</showGizmoWhenDrafted>
        <resourceDescription>Insert resource description here.</resourceDescription>
        <resourceLabel>insert resource label here</resourceLabel>
```


Adapted Superhero Genes resource for Radiomancers, a type of superhero that uses a specialized form of radiation.
```
    <GeneDef ParentName="SHG_ArchetypeBase">
        <defName>SHG_Archetypes_Radiomancer</defName>
        <label>radiomancer</label>
        <description>Radiomancers constantly generate massive amounts of energy in their body. This was achieved by splicing specific portions of a Superhero Gene, then recombining them into something that makes the pawn in question a biological reactor.</description>
        <iconPath>Archetypes/Gene_Radiomancer</iconPath>
        <prerequisite />
        <geneClass>EBSGFramework.ResourceGene</geneClass>
        <resourceGizmoThresholds>
            <li>0.25</li>
            <li>0.5</li>
            <li>0.75</li>
        </resourceGizmoThresholds>
        <resourceGizmoType>EBSGFramework.GeneGizmo_ResourceGene</resourceGizmoType>
        <showGizmoOnWorldView>false</showGizmoOnWorldView>
        <showGizmoWhenDrafted>true</showGizmoWhenDrafted>
        <resourceDescription>A special form of radiation that supheroes constantly generate within their body using large amounts of excess life force granted by fragments of the Superhero Gene that were spliced into the parent gene(s).</resourceDescription>
        <resourceLabel>radiation</resourceLabel>
        <biostatArc>1</biostatArc>
        <resourceLossPerDay>-0.1</resourceLossPerDay>
        <displayOrderInCategory>-0.8</displayOrderInCategory>
	<modExtensions>
            <li Class="EBSGFramework.DRGExtension">
		<isMainGene>True</isMainGene>
                <maximum>1</maximum>
                <barColor>(255, 255, 0)</barColor>
                <barHighlightColor>(205, 205, 50)</barHighlightColor>
                <iconThing>Uranium</iconThing>
                <cravingHediff>SHG_RadiomancerDrained</cravingHediff>
                <overchargeHediff>SHG_RadiomancerOvercharge</overchargeHediff>
                <resourcePacks>
                    <li>SHG_RadiationPack</li>
                </resourcePacks>
            </li>
	</modExtensions>
    </GeneDef>

    <GeneDef>
        <defName>SHG_RadiomancerDrain</defName>
        <label>radiomancer drain</label>
        <labelShortAdj>draining</labelShortAdj>
        <description>Carriers lose 10 radiation per day from entropy.</description>
        <resourceLabel>radiation</resourceLabel>
        <geneClass>EBSGFramework.ResourceDrainGene</geneClass>
        <iconPath>UI/Icons/Genes/Gene_HemogenDrain</iconPath>
        <prerequisite>SHG_Archetypes_Radiomancer</prerequisite>
        <resourceLossPerDay>0.1</resourceLossPerDay>
        <displayCategory>SHG_Radiomancer_Entropy</displayCategory>
        <displayOrderInCategory>1</displayOrderInCategory>
        <minAgeActive>3</minAgeActive>
        <biostatCpx>1</biostatCpx>
        <biostatMet>6</biostatMet>
        <modExtensions>
	    <li Class="EBSGFramework.DRGExtension">
                <mainResourceGene>SHG_Archetypes_Radiomancer</mainResourceGene>
	    </li>
	</modExtensions>
    </GeneDef>

```