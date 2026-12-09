This addition to the EBSG Extension causes genes to do the reverse of disabledWorkTags, and force the work type to always be enabled regardless of what backstories, traits, hediffs, or genes the pawn may have:

```
        <modExtensions>
            <li Class="EBSGFramework.EBSGExtension">
                <enabledWorkTags>
                </enabledWorkTags>
            </li>
        </modExtensions>
```

---

This example just does the reverse of ViolenceDisabled, and does what it can to ensure that the pawn will be capable of violent work types:

```
    <GeneDef>
        <defName>ViolenceEnabled</defName>
        <label>violence</label>
        <description>I want to solve this problem the only way I know how. With more violence!</description>
        <iconPath>UI/Icons/Genes/Gene_HairColor</iconPath>
        <displayCategory>Violence</displayCategory>
        <biostatMet>1</biostatMet>
        <exclusionTags>
            <li>Aggressive</li>
        </exclusionTags>
        <customEffectDescriptions>
            <li>Enables violence and hunting</li>
        </customEffectDescriptions>
        <modExtensions>
            <li Class="EBSGFramework.EBSGExtension">
                <enabledWorkTags>
                    <li>Violent</li>
                </enabledWorkTags>
            </li>
        </modExtensions>
    </GeneDef>
```