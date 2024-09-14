This gene conditional stat affecter causes stat changes when a pawn's skills are at specific levels. For those familiar with the [Ability Validator](https://github.com/KonradHeinser/EBSGFramework/wiki/Ability-Validator), it uses the same method as casterSkillLimiters:

```
        <conditionalStatAffecters>	
            <li Class="EBSGFramework.ConditionalStatAffecter_Skills">
                <label>label</label>
                <statFactors>

                </statFactors>
                <statOffsets>

                </statOffsets>
                <skillLimiters>
                    <li>
                    </li>
                </skillLimiters>
            </li>
        </conditionalStatAffecters>
```

- label : A label to override the default. The default is generic, so it is recommended to include this
- skillLimiters : Special list of items that check the pawn's skills
  - skill : The SkillDef to check for
  - minLevel : Default (0) : The lowest skill level required
  - maxLevel : Default (20) : The maximum level the skill can be at