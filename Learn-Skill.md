This ability comp allows you to change the amount of experience a pawn has in various skills. While the increases are affected by passion levels, experience gained through this comp is not added to the daily total. The basic ability comp should look like this:

```
        <comps>
            <li Class="EBSGFramework.CompProperties_AbilityLearnSkill">
            </li>
        </comps>
```

This comp gives three lists that you can use to increase skills. Each item in these lists contain two items, a skill (leave blank for a random skill), and the experience change amount. For examples of how these look in the comp, check the abilities at the bottom of this page
  - skillsToGiveXP : This is the list applied to both, or just the caster if the target is the caster
  - casterskillsToGiveXP : This list is always applied to the caster
  - targetSkillsToGiveXP : This list is always applied to the target, even if the target is the caster
  - preventRepeatsForRandoms : Default (True) : If there are random skills to select, this makes it avoid picking skills that it's previously picked. It will not check for future items on the lists, so try to organize them accordingly

---

Generic examples of a skill stealer (target loses xp while the caster gains xp) and a combat leveler (the caster gains xp in shooting and melee, but loses xp in a random other skill). The parents contain nothing relevant beyond basic things to make the abilities cast:

```
    <AbilityDef>
        <defName>CombatSkillStealer</defName>
        <label>combat skill stealer</label>
        <description>.</description>
        <iconPath>Things/Mote/SpeechSymbols/Speech</iconPath>
        <cooldownTicksRange>60</cooldownTicksRange>
        <hostile>false</hostile>
        <verbProperties>
            <verbClass>Verb_CastAbility</verbClass>
            <range>30</range>
            <warmupTime>0.5</warmupTime>
            <requireLineOfSight>False</requireLineOfSight>
        </verbProperties>
        <comps>
            <li Class="EBSGFramework.CompProperties_AbilityLearnSkill">
                <casterskillsToGiveXP>
                    <li>
                        <skill>Shooting</skill>
                        <experience>10000</experience>
                    </li>
                    <li>
                        <skill>Melee</skill>
                        <experience>10000</experience>
                    </li>
                </casterskillsToGiveXP>
                <targetSkillsToGiveXP>
                    <li>
                        <skill>Shooting</skill>
                        <experience>-10000</experience>
                    </li>
                    <li>
                        <skill>Melee</skill>
                        <experience>-10000</experience>
                    </li>
                </targetSkillsToGiveXP>
            </li>
        </comps>
    </AbilityDef>

    <AbilityDef ParentName="EBSG_TestSelfCastBase">
        <defName>CombatLeveler</defName>
        <label>combat leveler</label>
        <description>.</description>
        <iconPath>Things/Mote/SpeechSymbols/Speech</iconPath>
        <cooldownTicksRange>60</cooldownTicksRange>
        <hostile>false</hostile>
        <targetRequired>False</targetRequired>
        <verbProperties>
            <verbClass>Verb_CastAbility</verbClass>
            <range>0.9</range>
            <warmupTime>0.5</warmupTime>
            <requireLineOfSight>False</requireLineOfSight>
            <targetParams>
                <canTargetSelf>True</canTargetSelf>
            </targetParams>
        </verbProperties>
        <comps>
            <li Class="EBSGFramework.CompProperties_AbilityLearnSkill">
                <skillsToGiveXP>
                    <li>
                        <skill>Shooting</skill>
                        <experience>10000</experience>
                    </li>
                    <li>
                        <skill>Melee</skill>
                        <experience>10000</experience>
                    </li>
                    <li>
                        <experience>-10000</experience>
                    </li>
                </skillsToGiveXP>
            </li>
        </comps>
    </AbilityDef>
```