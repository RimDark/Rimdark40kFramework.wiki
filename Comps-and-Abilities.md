# Comps and Abilities

A grab-bag of reusable `ThingComp`, `CompAbilityEffect`, `HediffComp`, and VEF `Ability` classes.
Each is a `compClass`/`geneClass`/`abilityClass`-style plug-in — drop the XML block on your own
def, no C# needed.

## Ability effects

These go under an `AbilityDef`'s `<comps>` (standard `CompAbilityEffect` extension point) unless
noted otherwise.

### `CompAbilityEffect_AoeHit` (`CompProperties_AbilityAoeHit`)

Deals flat or stat-scaled damage to the ability's target pawn, with optional flecks on the target
and/or the cast location.

```xml
<li Class="Core40k.CompProperties_AbilityAoeHit">
  <damageDef>Bullet</damageDef>
  <damageAmount>10</damageAmount>
  <scaleStat>ShootingAccuracyPawn</scaleStat> <!-- optional: damageAmount *= caster's stat value * scaleFactor -->
  <scaleFactor>1</scaleFactor>
  <fleckDefTarget>Fleck_Something</fleckDefTarget>
  <fleckDefLocation>Fleck_SomethingElse</fleckDefLocation>
</li>
```

### `CompAbilityEffect_GiveHediffAndMentalBreak` (`CompProperties_AbilityGiveHediffAndMental`)

Extends vanilla's own `CompAbilityEffect_GiveHediff` (so all its fields — `hediffDef`, `severity`,
etc. — apply) and additionally force-starts a `MentalStateDef` on the target.

```xml
<li Class="Core40k.CompProperties_AbilityGiveHediffAndMental">
  <hediffDef>BEWH_Hediff_Berserk</hediffDef>
  <mentalStateDef>Berserk</mentalStateDef>
</li>
```

### `CompAbilityEffect_HealAndTend` (`CompProperties_AbilityHealAndTend`)

Heals every injury on a downed/bedridden target pawn by a random amount and tends them at a
quality derived from the caster's `MedicalTendQuality` (plus the target's bed, if any). Requires
the target be `Downed` or `InBed`.

```xml
<li Class="Core40k.CompProperties_AbilityHealAndTend">
  <healAmount>(5,15)</healAmount>
  <maxTendValue>1</maxTendValue>
</li>
```

### `CompAbilityEffect_MustHaveGene` (`CompProperties_MustHaveGene`, C# class `CompAbilityEffect_MustHaveGeneTraitOrHediff.cs`)

A pure validity gate — the ability can't be cast on a target lacking the given active gene. Note
the XML `Class=` you actually use is `Core40k.CompProperties_MustHaveGene` (the source file is
named `...GeneTraitOrHediff` but currently only implements the gene check).

```xml
<li Class="Core40k.CompProperties_MustHaveGene">
  <geneDef>BEWH_Gene_Astartes</geneDef>
</li>
```

### `CompAbilityEffect_RequireRank` (`CompProperties_AbilityRequireRank`)

Gates an ability on the **caster's** current ranks (see [Rank System](Rank-System#gating-abilities-on-ranks)).
The gizmo is shown but disabled with a "Requires rank: …" reason while the caster does not qualify,
and `Valid` also fails so the cast cannot be started any other way. The check is live — a pawn who
loses the rank (e.g. via `CompAbilityEffect_ResetRanks`) loses access on the spot, which makes this
the right gate for abilities granted by equipment rather than by the rank itself.

Both lists are optional and can be combined: the caster must hold **every** rank in
`requiredRanksAll` and **at least one** rank in `requiredRanksOneAmong`. A pawn without a
`CompRankInfo` only passes when both lists are empty.

```xml
<li Class="Core40k.CompProperties_AbilityRequireRank">
  <requiredRanksOneAmong>
    <li>BEWH_AstartesRankJudiciar</li>
    <li>BEWH_AstartesRankChaplain</li>
  </requiredRanksOneAmong>
  <!-- <requiredRanksAll> ... </requiredRanksAll> -->
</li>
```

The check itself is exposed as `CompAbilityEffect_RequireRank.MeetsRequirement(Pawn, CompProperties_AbilityRequireRank)`
for reuse from C#. The reason string is the keyed
`BEWH.Framework.Comp.CasterMissingRequiredRank` (`{0}` = the rank labels).

### `CompAbilityEffect_ResetRanks` (`CompProperties_ResetRanks`)

Calls `CompRankInfo.ResetRanks` on the target (see
[Rank System](Rank-System#resetting-ranks)). Only castable on a pawn that has `CompRankInfo`,
holds at least one rank, holds a rank in the given category, and whose highest rank in that
category is at or below the allowed demotion tier.

```xml
<li Class="Core40k.CompProperties_ResetRanks">
  <rankCategoryDef>BEWH_RankCategory_Astartes</rankCategoryDef>
  <canDemoteToTierInclusive>2</canDemoteToTierInclusive>
  <ownRankAsTier>false</ownRankAsTier> <!-- true: use the CASTER's own highest rank as the ceiling instead -->
</li>
```

### `CompAbilityEffect_WaveAttack` (`CompProperties_AbilityWaveAttack`)

A cone/line AoE that stuns and/or applies a hediff to every pawn caught in the shape — the effect
behind things like a shockwave or breath weapon.

| Field | Meaning |
|---|---|
| `range` | Length of the shape |
| `lineWidthEnd` | Cone width at max range |
| `stunTicks` | Stun applied to each pawn hit |
| `hediffDef` | Hediff applied to each pawn hit, with `severity`, `replaceExisting`, and `onlyBrain` to force it onto the brain specifically |
| `effecterDef` | Visual, spawned via a pre-cast action 17 ticks before impact |

### `CompAbilityEffect_ShieldBash` (`CompProperties_AbilityShieldBash`)

A melee-range shield slam: damage (optionally scaled by a caster stat), a straight-line knockback
and a stun. Needs a worn, active physical shield. Use it with the abstract `BEWH_ShieldBashBase`
def. See [Shields](Shields#shield-slam-ability).

### `Comp_DisableIfApparelCovers` (`CompProperties_DisableIfApparelCovers`)

Disables the ability's gizmo (with an explanatory reason) if the pawn is wearing apparel covering
any of the listed `BodyPartGroupDef`s — e.g. a helmet-dependent ability that shouldn't work with a
helmet-covering hat equipped instead.

```xml
<li Class="Core40k.CompProperties_DisableIfApparelCovers">
  <disabledIfCovered><li>FullHead</li></disabledIfCovered>
</li>
```

### `Comp_DisableInactiveGene` (`CompProperties_DisableInactiveGene`)

Hides the ability's gizmo entirely (not just disables it) unless the pawn has the given gene
active.

```xml
<li Class="Core40k.CompProperties_DisableInactiveGene">
  <geneDef>BEWH_Gene_Astartes</geneDef>
</li>
```

## General `ThingComp`s

### `Comp_Aura` (`CompProperties_Aura`)

Every ~8 in-game hours (`IsHashIntervalTick(500)`), refreshes a self-refreshing hediff on every
player-faction pawn within `range` of the parent thing. Draws its radius as a green field outline
while selected.

```xml
<comps>
  <li Class="Core40k.CompProperties_Aura">
    <givesHediff>BEWH_Hediff_UnderStandardBanner</givesHediff>
    <range>10</range>
    <durationOutsideRange>250</durationOutsideRange> <!-- ticks the hediff lingers once out of range -->
  </li>
</comps>
```

### `Comp_ConversionField` (`CompProperties_ConversionField`)

A `CompShield` subclass for apparel that should be able to carry a shield field without always
having one. The field is dormant while the item's `EnergyShieldEnergyMax` is `0` — no absorption, no
bubble, no gizmo — and switches on as soon as something raises that stat, typically a fitted
decoration's `statOffsets`.

- **The source has to be the item itself:** either a positive `EnergyShieldEnergyMax` in the
  ThingDef's own `statBases`, or a positive offset on a decoration fitted to it. The stat has no
  `defaultBaseValue`, so the comp does not treat an unset stat as a field.
- **Switching:** fitting or removing a decoration switches the field at once; any other change to
  the stat is picked up within 250 ticks (1.7).
- **Shooting:** `blocksRangedWeapons` defaults to `false`, so the wearer shoots out of it.
- **Bubble size:** a little larger than a shield belt's (`minDrawSize` 1.35, `maxDrawSize` 1.75).
  With `scaleWithVisualSize` (default `true`) it is multiplied by the wearer's drawn size from VEF's
  render cache, so `VEF_BodySize_*` and `VEF_CosmeticBodySize_*` grow it along with the pawn; the
  hit flash and break burst scale the same way.

Everything else (energy loss per damage, reset delay, the status gizmo) is vanilla
`CompProperties_Shield`.

```xml
<comps>
  <li Class="Core40k.CompProperties_ConversionField">
    <startingTicksToReset>3200</startingTicksToReset>
    <energyLossPerDamage>0.033</energyLossPerDamage>
    <scaleWithVisualSize>true</scaleWithVisualSize>
  </li>
</comps>
```

### `Comp_DeteriorateOutsideBuilding` (`CompProperties_DeteriorateOutsideBuilding`)

Marks an item as deteriorating unless it's stored inside one of `antiDeteriorateContainers` (and,
if that container has `CompPowerTrader`, only while powered) — reused from Vanilla Expanded's
ancient-item deterioration pattern.

```xml
<li Class="Core40k.CompProperties_DeteriorateOutsideBuilding">
  <antiDeteriorateContainers><li>BEWH_Building_StasisCase</li></antiDeteriorateContainers>
  <deteriorationRateOutside>2</deteriorationRateOutside>
</li>
```

### `Comp_ForceWeapon` (`CompProperties_ForceWeapon`)

Adds a scaling extra melee damage instance (tagged `"Custom extra damage"`, replacing any previous
instance it added) to every `Tool` on the weapon whose capacities intersect
`capacitiesToApplyOn`, recalculated whenever the wielder's `scalingStat` changes — the pattern
behind a psychically-charged force weapon.

```xml
<li Class="Core40k.CompProperties_ForceWeapon">
  <damageDef>Stun</damageDef>
  <capacitiesToApplyOn><li>Blunt</li></capacitiesToApplyOn>
  <scalingStat>PsychicSensitivity</scalingStat>
  <damageScalingFactor>10</damageScalingFactor>
  <minValueToWork>0.5</minValueToWork>
  <scalesPen>false</scalesPen>
  <flatPen>0.2</flatPen>
</li>
```

### `Comp_GivesAbility` (`CompProperties_GivesAbility`)

Grants a single vanilla `AbilityDef` while the item is equipped, removed on unequip.

```xml
<li Class="Core40k.CompProperties_GivesAbility">
  <ability>BEWH_Ability_SomeItemGranted</ability>
</li>
```

## Hediff comps

### `Hediff_SendLetterAtSeverity` (`HediffCompProperties_SendLetterAtSeverity`)

Sends a letter the first time (or every time, if `onlySendOnce: false`) the hediff's severity
reaches `severitySendAt`.

```xml
<comps>
  <li Class="Core40k.HediffCompProperties_SendLetterAtSeverity">
    <severitySendAt>1</severitySendAt>
    <onlySendOnce>true</onlySendOnce>
    <letter>Rite Complete</letter>
    <message>The ritual has taken hold.</message>
    <letterDef>PositiveEvent</letterDef>
  </li>
</comps>
```

### `Hediff_RemoveMentalStateOnHediffEnd` (`HediffCompProperties_RemoveMentalStateOnHediffEnd`)

Ends the pawn's current mental state when this hediff is removed — optionally restricted to one
specific `MentalStateDef` (`specificMentalState`); leave unset to clear whatever mental state the
pawn happens to be in.

### `HediffComp_AutoInjector` (`HediffCompProperties_AutoInjector`)

Applies `hediffToApply` the first time the carrier is downed (`triggerOnDowned`) or passes
`triggerOnBloodLoss` severity, then waits `rearmDelayTicks` before it can fire again.

- Set `triggerOnBloodLoss` negative to trigger on downing alone.
- `ignoreDownedWhileAnesthetized` (default `true`) stops the downed trigger while the carrier has
  the anesthetic hediff, so surgery does not set it off; the blood loss trigger still works.
- `triggeredMessage` is an optional translation key, sent for player pawns only.

## Map-wide hediff ability

`Ability_MapWideHediff` (a `VEF.Abilities.Ability` subclass, so it's used as an
`<abilityClass>` in a VEF ability def, not a vanilla `AbilityDef`) applies a hediff to every
qualifying pawn on the caster's map on cast.

```xml
<modExtensions>
  <li Class="Core40k.DefModExtension_MapWideHediff">
    <hediffDef>BEWH_Hediff_Inspired</hediffDef>
    <affectPlayerColonists>true</affectPlayerColonists>
    <affectEnemies>false</affectEnemies>
    <affectCaster>true</affectCaster>
  </li>
</modExtensions>
```

The hediff's duration (if it has a `HediffComp_Disappears`) is set from the ability def's own
`durationTime`.

## Charged abilities

`Ability_ShootProjectileWithCharges` (a `VEF.Abilities.Ability_ShootProjectile` subclass, used as
the `<abilityClass>` of a VEF ability def) turns a single-shot ability into one that holds several
casts at once. Instead of going on cooldown after every cast, the ability spends one charge per
cast and regains one charge per cooldown length; it reads as ready for as long as any charge is
left, and as recharging once the last one is spent.

```xml
<VEF.Abilities.AbilityDef>
  <defName>BEWH_Ability_SomeChargedShot</defName>
  <abilityClass>Core40k.Ability_ShootProjectileWithCharges</abilityClass>
  <!-- projectile, targeting, cooldown etc. as on any VEF Ability_ShootProjectile -->
  <modExtensions>
    <li Class="Core40k.DefModExtension_AbilityCharges">
      <maxCharges>3</maxCharges>
    </li>
  </modExtensions>
</VEF.Abilities.AbilityDef>
```

- `maxCharges` defaults to `1`, and without the extension the ability behaves exactly like the
  plain VEF one — so the class is safe to use on an ability that does not (yet) grant charges.
- One charge is refilled every `GetCooldownForPawn()` ticks, i.e. the ability's own cooldown for
  that pawn, so anything that shortens the cooldown also shortens the recharge.
- The recharge timer starts on the first cast and keeps running until the pawn is back at full
  charges; time spent at full charges is not banked.
- While `maxCharges` is above 1, the ability's description gains a
  `Charges: {0} / {1}` line (keyed `BEWH.Framework.Ability.Charges`).
- Charge count and the next-charge tick are saved per ability instance; an ability that existed
  before the extension was added loads at full charges.
