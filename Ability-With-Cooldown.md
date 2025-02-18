This comp makes the caster go into the cooldown stance for a bit after the ability is cast. This comp only has one option in it:

```
        <comps>
            <li Class="EBSGFramework.CompProperties_AbilityWithCooldown">
                <cooldownTicks>10</cooldownTicks> <!--Defaults to 10-->
            </li>
        </comps>
```

If you don't plan on changing the ticks, you can shorten the comp to:

```
            <li Class="EBSGFramework.CompProperties_AbilityWithCooldown" />
```

Code given by GoGaTio
