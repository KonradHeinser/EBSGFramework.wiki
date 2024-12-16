




---

In this example, whenever two pawns with the WeirdLovinNonsense gene engage in lovin' if at least one of them is a male, they will have a psychic bond created between them, and some things will be made. The male will also gain 10% bloodloss. If both people are male, then both of them will try to create items, and will lose some blood

```
    <GeneDef>
        <defName>WeirdLovinNonsense</defName>
        <label>stuff happens</label>
        <description>.</description>
        <iconPath>UI/Icons/Genes/Gene_HairColor</iconPath> <!--Using a generic icon that's I know will be there-->
        <displayCategory>Reproduction</displayCategory>
        <modExtensions>
            <li Class="EBSGFramework.PostLovinThingsExtension">
                <partnerRequiresOneOf>
                    <li>WeirdLovinNonsense</li>
                </partnerRequiresOneOf>
                <gender>Male</gender>
                <hediffsToApplySelf>
                    <li>
                        <hediff>PsychicBond</hediff>
                    </li>
                    <li>
                        <hediff>BloodLoss</hediff>
                        <severity>0.1</severity>
                    </li>
                </hediffsToApplySelf>
                <hediffsToApplyPartner>
                    <li>
                        <hediff>PsychicBond</hediff>
                    </li>
                </hediffsToApplyPartner>
                <spawnThings>
                    <Steel> <!--Creates 10 steel-->
                        <count>10</count>
                    </Steel>
                    <WoodLog /> <!--Creates one log-->
                    <Plasteel> <!--50% chance of getting 1 plasteel-->
                        <chance>0.5</chance>
                    </Plasteel>
                </spawnThings>
                <filth>Filth_Blood</filth>
            </li>
        </modExtensions>
    </GeneDef>
```