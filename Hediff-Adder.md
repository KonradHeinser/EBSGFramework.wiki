To head off any comments, I know Vanilla Expanded Framework has a hediff adding extension, which is objectively better than a class. Except, as I found out the hard way, it isn't always better if your hediffs are supposed to go away in certain conditions. I made this because the VFE hediff adder makes the hediffs pop up again if a new gene is added through any other method, like a gene randomizing hediff as a wild example. 

Here's all the options you can have from a partial example. If you want the hediff to apply to the full body instead of specific parts, all you need to do is not include the body parts tag, and the code will apply it to the full body

```
        <!--Basic gene class for genes that don't need to use another class-->
        <geneClass>EBSGFramework.HediffAdder</geneClass>

        <!--Use this in place of Gene_HemogenDrain-->
        <geneClass>EBSGFramework.Gene_HemoHediffAdder</geneClass>

<!--If you're using any other class within this framework, you don't need a special class.
The only exception is the spawn age limiter because the HediffAdder inherits from that-->

        <modExtensions>
	    <li Class="EBSGFramework.EBSGExtension">
                <hediffsToApply>
                    <li>
                        <hediff>EBSG_DamagedKidney</hediff> <!--Each hediff you want to add requires its own li-->
                        <bodyParts>
                            <li>Kidney</li>
                            <li>Kidney</li>
                        </bodyParts>
                        <onlyIfNew>true</onlyIfNew> <!--Default (false). If true, then it will replace an existing hediff when applicable, and if false it'll increase the severity if there is already a hediff there-->
                        <severity>0.5</severity> <!--This is the default value-->
                    </li>
                </hediffsToApply>
                <vanishingGene>true</vanishingGene> <!--Makes the gene go away as soon as it's done adding the hediffs-->
	    </li>
	</modExtensions>
```

Important note: If you leave onlyIfNew as false, make sure to test that the hediff itself is fine with that. If, for whatever reason, errors are thrown, let me know so I can take a look at it

Other Important Note: If you're finding that the hediffs are not being added, double-check your geneClass. If the gene class is not added, or is not one from this framework, then the hediffs won't be added. EBSGFramework.HediffAdder is usually the one you're looking for

Third Important Note: If you are using min/max age, the hediff will not be added/removed properly. This can be solved by using [Hediffs at Age](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediffs-at-Age) instead

---

Example of what the damaged kidney gene actually looks like:

```
    <GeneDef>
        <defName>EBSG_DamagedKidney</defName>
        <label>damaged kidney</label>
        <geneClass>EBSGFramework.HediffAdder</geneClass>
        <description>There was a description here.</description>
        <displayCategory>EBSG_BodyParts</displayCategory>
        <iconPath>EBSG/Gene_DamagedKidney</iconPath>
        <displayOrderInCategory>0.1</displayOrderInCategory>
        <biostatMet>1</biostatMet>
        <exclusionTags><li>EBSG_Kidney</li></exclusionTags>
        <customEffectDescriptions>
            <li>One kidney loses 50% health on spawn.</li>
        </customEffectDescriptions>
        <modExtensions>
	    <li Class="EBSGFramework.EBSGExtension">
                <hediffsToApply><li><hediff>EBSG_DamagedKidney</hediff></li></hediffsToApply>
            </li>
	</modExtensions>
    </GeneDef>
```