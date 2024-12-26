This mod page is dedicated to just giving the quick version of how you update your mods from Athena Framework to this one. Many of the updates will just involve changing your AthenaFramework to say EBSGFramework, but some of them may be more involved, either through changes in how the xml is set up or through more options available to you. Most of the changes in question not related to the namespace change are just changes to the labels into something I thought made more sense.

If a comp/extension is not listed below, then it was not integrated due to either it not being something I'm interested in, or I did not find the code in question reliable enough to want to consider adding to the framework. If a part of a comp or extension isn't listed below, that means there was no change to that part that requires you change something:

---

[Reloadable Abilities](https://github.com/KonradHeinser/EBSGFramework/wiki/Reloadable-Abilities)

Changes:
- AthenaFramework.CompProperties_AbilityReloadable => EBSGFramework.CompProperties_AbilityReloadable

New Stuff
- disableAutoSearch : Default (False) : Prevents the job from making pawns automatically reload this ability. Generally only recommended if the ammoDef is something rare or valuable that has other purposes beyond reloading abilities
- remainingCharges : Default (ChargesRemaining) : The string used to tell the user how many charges remain

---

[Equippable Ability](https://github.com/KonradHeinser/EBSGFramework/wiki/Equippable-Ability)

Changes:
- AthenaFramework.CompProperties_EquippableAbility => EBSGFramework.CompProperties_EquippableAbility

New Stuff:
- saveCooldown : Default (True) : While True, the comp will try to ensure that the cooldown of the ability is not reset when the equipment is put down and picked back up. You can set this to False if you do intend for the cooldown to reset each time
- saveCharges : Default (True) : While True, the comp will try to ensure that the ability given to the pawn has the same number of charges as when it was dropped. This does NOT work with the charges in [Reloadable Abilities](https://github.com/KonradHeinser/EBSGFramework/wiki/Reloadable-Abilities), so if you're looking for refuelable charges in your equipment's ability, I recommend sticking with vanilla's CompProperties_EquippableAbilityReloadable

---

[Projectile Impact Effects](https://github.com/KonradHeinser/EBSGFramework/wiki/Projectile-Impact-Effects)

Changes:
- AthenaFramework.CompProperties_ProjectileImpactEffect => EBSGFramework.CompProperties_ProjectileImpactEffect

---

Shockwave Ability

This comp was not transferred because this framework has more advanced versions of the same concept already available for use, though switching to those probably requires editing some tags:
- [Blast Attacks](https://github.com/KonradHeinser/EBSGFramework/wiki/Blast-Attacks) cause an explosion at the target
- [Burst Attacks](https://github.com/KonradHeinser/EBSGFramework/wiki/Burst-Attacks) causes an explosion around the caster regardless of target
- [Spew](https://github.com/KonradHeinser/EBSGFramework/wiki/Spew) creates a cone effect similar to fire spew with a customizable angle

---

[Stats](https://github.com/KonradHeinser/EBSGFramework/wiki/Stats)

Changes:
- Athena_Metabolism => EBSG_HungerRateFactor
- Athena_SkillLoss => EBSG_SkillLossRate

---

[Hediff on Damage](https://github.com/KonradHeinser/EBSGFramework/wiki/Hediff-on-Damage)

Changes:
- AthenaFramework.CompProperties_HediffOnDamage => EBSGFramework.CompProperties_HediffOnDamage
- whitelistedDamageDefs => validDamageDefs
- blacklistedDamageDefs => ignoredDamageDefs

New Stuff:
- initialSeverity : Default (1) : The initial severity of the hediff that is added. If severityPerDamage is used, this will be ignored
- severityIncrease : Default (1) : The severity to add to an existing hediff. If severityPerDamage is used, this will be ignored

---

[Explode on Removal](https://github.com/KonradHeinser/EBSGFramework/wiki/Various-Explosion-Hediff-Comps) (Replaces [Bomb Hediff Comp](https://github.com/SmArtKar/AthenaFramework/wiki/Bomb-Hediff-Comp))

Changes:
- AthenaFramework.HediffCompProperties_Bomb => EBSGFramework.HediffCompProperties_ExplodeOnRemoval
- explodeOnDeath => allowDead
- gasType => extraGasType
  - BlindSmoke => Smoke
  - ToxGas => Tox
  - RotStink => Rot

Removed:
- explodeOnRemoval (If you only wanted to have it activate on death, switch your comp properties to EBSGFramework.HediffCompProperties_ExplodeOnDeath)
- gasExplosion : The GasType is handled differently, removing the need for this