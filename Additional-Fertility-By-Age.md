This page is going to assume you've read [Fertility by Age](https://github.com/KonradHeinser/EBSGFramework/wiki/Fertility-By-Age), and have an understanding of how the curves are added to an extension. The main difference between this and that, is that this requires a special gene class to be checked, but every viable gene will add another multiplier to the fertility. The class and basic modExtension looks like this: 

```
        <geneClass>EBSGFramework.AdditionalFertilityByAge</geneClass>
        <modExtensions>
	    <li Class="EBSGFramework.EBSGExtension">
	    </li>
	</modExtensions>
```

In total, this extension has 15 options for messing with fertility. These options are:
 - Fertility Curves - Additional fertility mulitpliers
   - fertilityAgeAdditionalFactor
   - maleFertilityAgeAdditionalFactor
   - femaleFertilityAgeAdditionalFactor
 - Minimum Fertility Curves - Sets minimum fertility based on age. Only overridden by sterilization
   - minFertilityByAgeFactor
   - minMaleFertilityByAgeFactor
   - minFemaleFertilityByAgeFactor
 - Maximum Fertility Curves - Sets maximum fertility based on age
   - maxFertilityByAgeFactor
   - maxMaleFertilityByAgeFactor
   - maxFemaleFertilityByAgeFactor
 - Minimum Fertility - Sets static minimum fertility (float). Only overridden by sterilization
   - minFertility
   - minMaleFertility
   - minFemaleFertility
 - Maximum Fertility - Sets static maximum fertility (float)
   - maxFertility
   - maxMaleFertility
   - maxFemaleFertility
