# DefModExtension Reference

Small, single-purpose `DefModExtension`s that don't belong to one of the bigger systems
documented elsewhere. Each is driven by a small, targeted Harmony patch — check before writing
your own equivalent.

## On a weapon (`ThingDef.modExtensions`, read from `DamageInfo.Weapon`)

### `DefModExtension_CriticalHit`

```xml
<li Class="Core40k.DefModExtension_CriticalHit">
  <criticalHitChance>0.1</criticalHitChance>          <!-- 0-1 -->
  <criticalHitDamageMultiplier>1.5</criticalHitDamageMultiplier>
</li>
```
Prefixes `Thing.TakeDamage`: each hit from this weapon has `criticalHitChance` to have its damage
amount multiplied before anything else processes it.

### `DefModExtension_BeheadingCut`

```xml
<li Class="Core40k.DefModExtension_BeheadingCut">
  <neckTargetingChance>1</neckTargetingChance> <!-- 0-1 -->
</li>
```
Postfixes both `DamageWorker_Cut.ChooseHitPart` and `DamageWorker_AddInjury.ChooseHitPart`: when
the weapon dealing damage carries this extension, re-rolls the hit location onto the neck with
the given chance (unless it already landed there) — the mechanism behind "this weapon can
behead."

### `DefModExtension_TargetBodyParts`

Works on a **`DamageDef`** or on a weapon `ThingDef` (the `DamageDef`'s extension wins if both are
present).

```xml
<li Class="Core40k.DefModExtension_TargetBodyParts">
  <bodyParts>                 <!-- BodyPartDefs, optional -->
    <li>Jaw</li>
  </bodyParts>
  <bodyPartGroups>            <!-- BodyPartGroupDefs, optional -->
    <li>Legs</li>
  </bodyPartGroups>
  <chance>1</chance>          <!-- 0-1, default 1 -->
  <weightByCoverage>false</weightByCoverage>
</li>
```

Prefixes `Thing.TakeDamage`: when a pawn takes damage whose `DamageDef` (or weapon) carries this
extension, the hit location is forced onto one of the pawn's not-missing parts that matches any
listed `bodyParts` entry or belongs to any listed `bodyPartGroups` entry. If several parts match
(both hands, both legs, …) one is picked at random — uniformly, or by part coverage when
`weightByCoverage` is `true`. `chance` rolls once per hit; on a miss the hit lands wherever it
normally would.

Because it sets `DamageInfo.HitPart` *before* the damage worker runs, every injury worker skips its
own `ChooseHitPart` and honours it: vanilla Blunt/Cut/Stab/Bite/Scratch/Flame/Frostbite/…, your own
`DamageWorker_AddInjury` subclasses, and damage from any source (projectiles, melee, abilities,
explosions). Nothing else changes — armor, helmet coverage, headshots and damage propagation all
run afterwards on the forced part. Damage that already has a hit part set (surgery failures, other
mods) is left alone, and if none of the configured parts exist on the target (a mechanoid with no
jaw, a pawn whose legs are gone) nothing is forced and the worker picks a part as normal, so the
same def is safe against any race.

Use this instead of overriding `ChooseHitPart` on a custom `DamageWorker` — it needs no code and
works with whichever `workerClass` the `DamageDef` already has.

### `DefModExtension_HybridWeapon`

Read from the wielder's primary equipment, not `DamageInfo.Weapon`.

```xml
<li Class="Core40k.DefModExtension_HybridWeapon">
  <meleeOrderedTargetWhenAdjacent>true</meleeOrderedTargetWhenAdjacent>
  <meleeAdjacentThreatsFirst>true</meleeAdjacentThreatsFirst>
</li>
```
For a ranged weapon that also has strong `tools`. Vanilla already melees adjacent enemies with a
gun's tools while a pawn stands in combat; this extension extends that to explicit attack orders.
Prefixes `Pawn.TryStartAttack`: if an active hostile pawn is adjacent (`meleeAdjacentThreatsFirst`,
preferring the ordered target) or the ordered target is within melee reach
(`meleeOrderedTargetWhenAdjacent`), the pawn swings with its melee verbs instead of shooting. The
order is kept and shooting resumes once nothing is in reach. The `tools` are the melee stats.

### `DefModExtension_StatDamageScaling`

Works on a weapon `ThingDef` and/or a **`DamageDef`**. If both carry one, both apply (weapon first,
then damage def).

```xml
<li Class="Core40k.DefModExtension_StatDamageScaling">
  <scalings>
    <li>
      <stat>PsychicSensitivity</stat>
      <source>Wielder</source>   <!-- Wielder (DamageInfo.Instigator) or Target (the thing hit) -->
      <mode>Factor</mode>        <!-- Factor = multiplier, Offset = flat damage -->
      <baseline>1</baseline>     <!-- linear form: Factor 1 + (stat - baseline) * perPoint, Offset (stat - baseline) * perPoint -->
      <perPoint>0.25</perPoint>
      <pawnsOnly>true</pawnsOnly> <!-- skip this entry when its source isn't a pawn (turrets, walls, ...) -->
    </li>
    <li>
      <stat>ArmorRating_Sharp</stat>
      <source>Target</source>
      <pawnsOnly>false</pawnsOnly>
      <curve>                    <!-- curve form: stat value -> multiplier (Factor) or flat damage (Offset) -->
        <points>
          <li>(0, 1)</li>
          <li>(1, 1.5)</li>
          <li>(2, 2)</li>
        </points>
      </curve>
    </li>
  </scalings>
  <damageDefs>               <!-- optional: only scale hits of these damage types -->
    <li>Cut</li>
  </damageDefs>
  <minFactor>0</minFactor>   <!-- final damage is clamped to [base * minFactor, base * maxFactor] -->
  <maxFactor>10</maxFactor>
</li>
```
Prefixes `Thing.TakeDamage` (before `DefModExtension_CriticalHit`, so crits multiply the scaled hit):
each hit's damage becomes `(base + sum of Offsets) * product of Factors`, clamped, before armor.
Works for melee, ranged and explosions; explosions read the target stat per thing hit. Wielder is
`DamageInfo.Instigator`, so ranged weapons use the shooter. A weapon's info card gets a
"Damage scaling" entry listing each scaling and, when equipped, the current wielder multiplier.
Different from `Comp_ForceWeapon`, which adds a separate melee-only extra damage instance.

## On an apparel (`ThingDef.modExtensions`)

### `DefModExtension_ExclusiveApparel`

```xml
<li Class="Core40k.DefModExtension_ExclusiveApparel">
  <requiredGene>BEWH_Gene_Astartes</requiredGene>
</li>
```
Put on the **apparel's** `ThingDef` (despite the gene-sounding name, this one lives on the item,
not the gene) — postfixes `EquipmentUtility.CanEquip` so only pawns with the active gene can wear
or wield it, with a translated refusal reason.

### `DefModExtension_HidesHead`

```xml
<li Class="Core40k.DefModExtension_HidesHead">
  <rotations>        <!-- optional; leave out to hide the head on every facing -->
    <li>East</li>
    <li>West</li>
  </rotations>
</li>
```
Hides the wearer's head (and head tattoo) on the listed facings while the apparel is worn,
like `hideBodyGraphic` on `DefModExtension_ForcesBodyType` does for the body. Postfixes
`PawnRenderNodeWorker.GetGraphic` and swaps the head graphic for an empty one, so the head node
still draws and everything attached to it (helmets, head decorations, hair and beard rules) keeps
working. On headgear it only applies while headgear is visible, so the head comes back in beds or
with hats hidden. Use it when a helmet is offset away from the head and the head would show around it.

## On anything made from stuff (`ThingDef` / `TerrainDef` `modExtensions`)

### `DefModExtension_IgnoreStuffColor`

(1.6 and 1.7, since 1.2.124)

```xml
<li Class="Core40k.DefModExtension_IgnoreStuffColor" />
```
Things made from stuff normally take the stuff's colour (steel turns them grey, gold yellow). A def
with this extension is drawn untinted with every material it can be made from, including materials
added by other mods. Use it on stuffable apparel, weapons or buildings whose textures are already
painted.

No Harmony patch: once at startup, the framework adds a white `colorPerStuff` entry for every stuff in
`GenStuff.AllowedStuffsFor(def)` and refreshes the def's `uiIconColor`. `colorPerStuff` entries the def
sets itself are kept, so you can still give a specific stuff its own colour. It has no effect on defs
that aren't made from stuff. Items with `CompMultiColor` and a `defaultPrimaryColor` already ignore
the stuff colour for their paint; this covers the rest (plain `Cutout` textures, icons, ground graphics).

### `DefModExtension_FixedGenerationStuff`

(1.6 and 1.7, since 1.2.124)

```xml
<li Class="Core40k.DefModExtension_FixedGenerationStuff" />   <!-- uses the def's defaultStuff -->

<li Class="Core40k.DefModExtension_FixedGenerationStuff">
  <stuff>Plasteel</stuff>                                      <!-- or a specific stuff -->
</li>
```
For stuffable apparel and weapons. Generated pawns (raiders, faction and quest pawns, pawnkind
`apparelRequired`, `specificApparelRequirements`, role apparel, pawnkind `weaponTags`) always get the
item in this one stuff instead of a random one. Players can still craft it from any stuff it allows.
Use it when the item's stats are balanced around its default material and NPCs should keep using
exactly that.

Postfixes on `PawnApparelGenerator.Reset` and `PawnWeaponGenerator.Reset` remove the def's other
(thing, stuff) pairs from the lists pawn generation picks from. The remaining pair gets the def's whole
`generateCommonality`, so the item shows up as often as before. If `stuff` isn't one the def can be made
from, an error is logged and the def stays random. A pawnkind's `weaponStuffOverride` that isn't the
fixed stuff rules the weapon out for that pawnkind. Trader stock and quest reward items are not
affected. Pairs with [`DefModExtension_IgnoreStuffColor`](#defmodextension_ignorestuffcolor) on
painted, stuffable items.

### Making an existing item stuffable

(1.6 and 1.7, since 1.2.124; no extension needed)

Bills saved before an item became stuffable keep an ingredient filter that allows no stuff, so they
never start and no material can be picked. When a save loads, the framework gives every bill whose
recipe takes a stuff but allows none of it the recipe's default ingredient filter, and logs a message
per bill. A content mod that patches existing items into stuffable ones needs no save-compat work
for bills. Items already in the save get the def's default stuff from vanilla, which logs one
"made from stuff but has no stuff set" error per item on the first load.

## On a gene (`GeneDef.modExtensions`)

### `DefModExtension_GenderDistribution`

```xml
<li Class="Core40k.DefModExtension_GenderDistribution">
  <female>50</female>
  <male>50</male> <!-- the two should sum to 100 -->
</li>
```
Postfixes `PawnGenerator.GenerateGenes`: if the pawn ends up with an active gene carrying this
extension, rerolls `pawn.gender` using the given split — skipped entirely if any active gene on
the pawn carries VEF's own `GeneExtension.forceFemale`/`forceMale` (that takes precedence).

### `DefModExtension_BoostQualityCreatedByPawn`

```xml
<li Class="Core40k.DefModExtension_BoostQualityCreatedByPawn">
  <qualityBoostLevel>
    <Crafting>1</Crafting> <!-- SkillDef -> QualityCategory steps to add -->
  </qualityBoostLevel>
</li>
```
Postfixes `QualityUtility.GenerateQualityCreatedByPawn`: if the pawn has an active gene carrying
this extension whose `qualityBoostLevel` mentions the relevant skill, bumps the rolled
`QualityCategory` up by that many steps (summed across every qualifying gene), capped at Legendary.

### `DefModExtension_GeneExtension`

```xml
<li Class="Core40k.DefModExtension_GeneExtension">
  <addedWorldCarryCapacity>10</addedWorldCarryCapacity>
</li>
```
Flat bonus to world-map caravan carry capacity for pawns with the active gene
(`HarmonyPatch_AddedWorldCarryCapacityPatch`). Not to be confused with VEF's own
`VEF.Genes.GeneExtension` (a different type, from a different mod) referenced above.

### `DefModExtension_InheritableArchite`

```xml
<li Class="Core40k.DefModExtension_InheritableArchite">
  <presentOnBothParentsRequired>true</presentOnBothParentsRequired>
</li>
```
Controls whether this archite gene needs to be present on **both** biological parents to be
inheritable by their child, rather than vanilla's usual one-parent-suffices archite inheritance
(`HarmonyPatch_SpecificInheritableArchiteGenes`).

### `DefModExtension_IgnoreMovespeedDecrease`

```xml
<!-- on the GeneDef -->
<li Class="Core40k.DefModExtension_IgnoreMovespeedDecrease" />
```
A pawn with an active gene carrying this extension ignores the **negative** `MoveSpeed`
`equippedStatOffsets` of everything it wears - the mechanism behind "power armour does not slow
this one down." A transpiler in `StatWorker.StatOffsetFromGear` replaces the penalty with `0`
(`HarmonyPatch_IgnoreMovespeedDecrease`); positive offsets, and offsets contributed by decorations
or other comps, are untouched.

The same extension may optionally be put on an **apparel's** `ThingDef` to choose what the penalty
is replaced with instead of `0`:

```xml
<!-- on the apparel's ThingDef -->
<li Class="Core40k.DefModExtension_IgnoreMovespeedDecrease">
  <newMoveSpeedOffset>-0.05</newMoveSpeedOffset>
</li>
```

Once a penalty has been negated to nothing, the item stops being listed under Move Speed
altogether - no `+0` row in the item's "Equipped stat offsets" card, and no line (or hyperlink, or
"Relevant gear" header) on the pawn's Move Speed stat card. An item whose net offset is still
non-zero keeps its real line. The item's card outside a wearer's context still shows the honest
penalty, since it applies to anyone without the gene.

### `DefModExtension_GeneDisabledBy`

See [Gene System](Gene-System#gene_disabledby) — pairs with `Gene_DisabledBy`.

### `DefModExtension_CustomizableGene`

```xml
<li Class="Core40k.DefModExtension_CustomizableGene">
  <category>BEWH_GeneSlot_Head</category>
  <slotLabel>horns</slotLabel>
  <allowNone>true</allowNone>
  <!-- mustHaveRank / mustHaveGene / mustHaveTrait / mustHaveHediff / mustHaveResearch -->
</li>
```
Marks the gene as a customization slot that `GeneVariantDef`s can fill. See
[Gene Customization](Gene-Customization#marking-a-gene-as-a-slot).

## On a recipe (`RecipeDef.modExtensions`)

### `DefModExtension_RequiresGene` / `DefModExtension_RequiresHediff`

```xml
<li Class="Core40k.DefModExtension_RequiresGene"><geneDef>BEWH_Gene_Astartes</geneDef></li>
<li Class="Core40k.DefModExtension_RequiresHediff"><hediffDef>BEWH_Hediff_Implanted</hediffDef></li>
```
Consumed by `Recipe_InstallImplantRequiringGene`/`Recipe_InstallImplantRequiringHediff` — see
[Damage and Recipes](Damage-and-Recipes#implant-recipes).

### `DefModExtension_DontPlaceProduct`

```xml
<li Class="Core40k.DefModExtension_DontPlaceProduct" />
```
Marker extension (no fields). Prefixes `GenRecipe.MakeRecipeProducts` to return an empty result
instead of spawning the recipe's normal product — for a recipe whose only purpose is its side
effects (installing a hediff, consuming ingredients) with nothing that should land on the floor.

### `DefModExtension_LockedByResearch`

```xml
<li Class="Core40k.DefModExtension_LockedByResearch">
  <researchs>
    <li>BEWH_Research_ImprovedTechnique</li>
  </researchs>
</li>
```
Prefixes `RecipeDef.AvailableNow`: **retires** this recipe — makes it unavailable — once *any*
listed research is finished. This is the opposite of a normal research lock: it's for a recipe
that should disappear once a better one has been unlocked, not one gated behind research.

## On genes/pawns for slavery, recruitment, and trading

### `DefModExtension_SlaveabilityRecruitability`

```xml
<li Class="Core40k.DefModExtension_SlaveabilityRecruitability">
  <canBeEnslaved>false</canBeEnslaved>
  <canBeRecruited>false</canBeRecruited>
</li>
```
On a `GeneDef`. Prefixes `InteractionWorker_EnslaveAttempt.Interacted`/
`InteractionWorker_RecruitAttempt.Interacted`: blocks the attempt outright (with a translated
letter) for any non-player-faction pawn carrying an active gene that sets the relevant flag false.
Player-faction pawns are never affected (you can't attempt to enslave/recruit your own colonist
anyway).

### `DefModExtension_UntradeablePawn`

```xml
<li Class="Core40k.DefModExtension_UntradeablePawn" />
```
Marker extension, put on a **`XenotypeDef`** (not the pawn/gene). Postfixes
`StockGenerator_Slaves.GenerateThings` to filter any pawn of that xenotype out of slave-trader
stock.

### `DefModExtension_InitialGoodwill`

```xml
<li Class="Core40k.DefModExtension_InitialGoodwill">
  <initialGoodwill>-100</initialGoodwill>
  <applyToPlayer>false</applyToPlayer>
  <onlyApplyToPlayer>false</onlyApplyToPlayer>
</li>
```
On a `FactionDef`. Postfixes `Faction.TryMakeInitialRelationsWith`: forces the starting goodwill
between this faction and whichever other faction it's first meeting to `initialGoodwill`.
`applyToPlayer: false` (the default) skips setting it when one side is the player — set it `true`
to include the player; `onlyApplyToPlayer: true` restricts it to *only* player-facing relations.
If **both** factions in a meeting carry the extension, the instigating faction's copy wins.

### `DefModExtension_LostHeartSurvival` / `DefModExtension_LostLungSurvival`

```xml
<li Class="Core40k.DefModExtension_LostHeartSurvival" />
```
Marker extensions, put on a `GeneDef` that also has a `capMods` entry for `BloodPumping` /
`Breathing` respectively. Postfix `PawnCapacityWorker_BloodPumping`/`_Breathing.CalculateCapacityLevel`:
when vanilla's calculation would otherwise put the capacity at or below zero (i.e. the pawn has no
heart/lungs left), falls back to the gene's own `capMods` offset instead — the mechanism behind
"this gene lets the pawn function without a heart/lungs at all."

## On a Vehicle Framework turret or vehicle (`Vehicles.VehicleTurretDef` / `Vehicles.VehicleDef` `modExtensions`)

### `DefModExtension_VehicleCrewEfficiency`

```xml
<li Class="Core40k.DefModExtension_VehicleCrewEfficiency">
  <crewScope>Turret</crewScope> <!-- Turret (default) or Vehicle -->
  <rotationSpeedFactorByCrew><points><li>(0, 0.5)</li><li>(2, 1)</li></points></rotationSpeedFactorByCrew>
  <maxRangeFactorByCrew><points><li>(0, 0.5)</li><li>(2, 1)</li></points></maxRangeFactorByCrew>
  <warmupFactorByCrew><points><li>(0, 2.5)</li><li>(1, 1)</li></points></warmupFactorByCrew>
</li>
```
(1.7) Scales a turret's rotation speed, max range and warm-up by how many crew are manning it, so
an under-crewed turret works worse instead of not at all. Does nothing without Vehicle Framework.
See [Vehicles](Vehicles).

## On a thing spawned by an explosion (`ThingDef.modExtensions`)

### `DefModExtension_InheritInstigatorFaction`

```xml
<li Class="Core40k.DefModExtension_InheritInstigatorFaction"/>
```
(1.7) Put it on the ThingDef named in a projectile's or `CompProperties_Explosive`'s
`preExplosionSpawnThingDef` / `postExplosionSpawnThingDef`. When an explosion spawns that thing it
gets the faction of the explosion's instigator (for a projectile, whoever launched it), instead of
spawning factionless. A mine scattered by a player's rocket belongs to the player; one from a
raider's rocket belongs to the raiders. Nothing happens if the instigator has no faction or the
thing cannot have one. Works through `Explosion.TrySpawnExplosionThing`, so it does not cover
things spawned any other way.

## Other framework-wide stats

Two generic `StatDef`s (`1.6/Defs/Stats/Stats_Pawns_General.xml`), not tied to any
`DefModExtension`, meant to be granted like any other stat offset/factor (genes, hediffs, ranks,
decorations):

- **`BEWH_ArtificialPartsAffinityFactor`** — a multiplier on how much artificial body parts affect
  this pawn's capacities (`HarmonyPatch_ArtificialPartsAffinityPatch`).
- **`BEWH_RankLearningFactor`** — a multiplier on how much time-held-as-rank a pawn needs before
  meeting a rank's `daysAs` requirement (lower = learns ranks faster). See
  [Rank System](Rank-System).
