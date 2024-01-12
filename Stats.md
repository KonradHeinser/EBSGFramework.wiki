These are just generic stats created within the framework that can be attached anywhere that would normally mess with stats, from traits to hediffs to genes to some other stuff I'm sure. There's nothing special to do to use them. Stats with a minimum value that get a statFactor of 0 will only bring it as close to 0 as the minimum allows.

 - EBSG_DeathrestEfficiency : Default (1) : Min (0.001) : Deathrest efficiency alters how long it takes a pawn to finish deathresting. The higher the efficiency, the faster the resting.
 - EBSG_PawnGestationSpeed : Default (1) : Min (0.001) : Changes how quickly a pawn's pregnancy progresses. The higher this value, the less time a pregnancy lasts. A pregnancy speed of 1 is normal speed, while a speed of 10 would cause the pregnancy to progress 10 times faster.
 - EBSG_BloodlossRecoveryBonus : Default (0) : Min (-1) : Alters how quickly pawns recover from bloodloss. At 0%, the pawn recovers blood at the normal rate, while at 100% the pawn recovers from bloodloss twice as fast as normal. It is recommended to only use offsets for this.

---

Example of one of the stats in use. This doesn't really require extra work on your part, so I didn't provide examples of all of them:

```
    <GeneDef ParentName="EBSG_DeathrestSpeedBase">
        <defName>EBSG_AbysmalDeathrestSpeed</defName>
        <label>abysmal deathrest speed</label>
        <description>Carriers of this gene require 5 times as much time to complete a period of deathresting.</description>
        <iconPath>EBSG/Gene_AbysmalDeathrestSpeed</iconPath>
        <displayOrderInCategory>666.1</displayOrderInCategory>
        <biostatMet>4</biostatMet>
        <biostatCpx>2</biostatCpx>
        <statFactors>
            <EBSG_DeathrestEfficiency>0.20</EBSG_DeathrestEfficiency>
        </statFactors>
    </GeneDef>
```