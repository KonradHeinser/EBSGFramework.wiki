Things listed on this page are alterations to basic xml stuff that will be triggered by a new version of Rimworld, but are too numerous to list in the updates page. Unless otherwise indicated, these changes may be made in the current version of Rimworld to make updating your mod take less work later on.

---

# Changes for 1.6

[Hediffs at Age](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediffs-at-Age) replaces the minAge and maxAge with a singular validAges. For example, a 0 min 40 max becomes 0~40 in validAges

```
<validAges>0~40</validAges>
```

---

Most explosions in the framework will switch from using a bool system to get exclusions to using an enumerable system. To update yours, delete injureSelf, injureAllies, and injureNonHostiles, and replace them with exclusions. The options for exclusions is None, Self, Allies, and NonHostiles. If you are using the defaults for the comp, then you do not need to do anything. These are the things that will be affected by the change:
   - [Blast Attacks](https://github.com/KonradHeinser/EBSGFramework/wiki/Blast-Attacks)
   - [Burst Attacks](https://github.com/KonradHeinser/EBSGFramework/wiki/Burst-Attacks)
   - [Various Explosion Hediff Comps](https://github.com/KonradHeinser/EBSGFramework/wiki/Various-Explosion-Hediff-Comps)

```
<exclusions>NonHostiles</exclusions>
```