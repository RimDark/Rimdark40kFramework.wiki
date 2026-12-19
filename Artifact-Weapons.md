# Artifact Weapons

> **🚧 Work in progress / experimental.** This system works but is still being built, and no RimDark
> content mod uses it yet. Def fields, class names and behaviour may still change between updates,
> so expect to revisit your XML if you build on it now.

A weapon that has earned a name. An artifact has a **kind** (relic, daemon weapon, xenos artefact),
one or more **traits** that change the weapon and the pawn holding it, and a ladder of **stages**
it climbs as it is used. It remembers every kill and every pawn who carried it.

There is no bond. Whoever holds the weapon as their primary is its **wielder**. Kinds and traits can
set requirements on the wielder; when the wielder doesn't meet them, the traits lie **dormant**.

This is a separate system from Odyssey's unique weapons and works without any DLC.

The framework ships the defs, the comp, the Artifact tab and a default name rule pack. It ships no
kinds and no traits.

## Quick start

1. Make an `ArtifactKindDef` with at least one stage.
2. Make one or more `ArtifactTraitDef`s whose `kindTags` match the kind's `traitTags`.
3. Add `CompProperties_ArtifactWeapon` to the weapons that can become that kind.

```xml
<Core40k.ArtifactKindDef>
  <defName>BEWH_ArtifactKind_Relic</defName>
  <label>relic</label>
  <description>A weapon whose machine spirit has awoken.</description>
  <traitTags>
    <li>Relic</li>
  </traitTags>
  <stages>
    <li>
      <conditions>
        <li Class="Core40k.ArtifactCondition_KillCount"><count>25</count></li>
        <li Class="Core40k.ArtifactCondition_QualityAtLeast"><quality>Excellent</quality></li>
      </conditions>
      <traitCount>1~2</traitCount>
      <letterLabel>Machine spirit awakened</letterLabel>
      <letterText>{WEAPON} has awoken in the hands of {PAWN}.</letterText>
    </li>
    <li>
      <conditions>
        <li Class="Core40k.ArtifactCondition_KillCount"><count>125</count></li>
      </conditions>
      <traitCount>1</traitCount>
      <letterLabel>Machine spirit stirs</letterLabel>
      <letterText>{WEAPON} grows stronger.</letterText>
    </li>
  </stages>
</Core40k.ArtifactKindDef>

<Core40k.ArtifactTraitDef>
  <defName>BEWH_ArtifactTrait_WrathfulSpirit</defName>
  <label>wrathful machine spirit</label>
  <description>The spirit within hungers for the foe.</description>
  <kindTags>
    <li>Relic</li>
  </kindTags>
  <exclusionTags>
    <li>Spirit</li>
  </exclusionTags>
  <traitAdjectives>
    <li>Wrathful</li>
    <li>Vengeful</li>
  </traitAdjectives>
  <statOffsets>
    <AccuracyLong>0.05</AccuracyLong>
  </statOffsets>
  <wielderStatOffsets>
    <MeleeHitChance>0.1</MeleeHitChance>
  </wielderStatOffsets>
  <extraDamages>
    <li>
      <def>Burn</def>
      <amount>4</amount>
    </li>
  </extraDamages>
</Core40k.ArtifactTraitDef>
```

```xml
<!-- On the weapon ThingDef, or patched onto it -->
<comps>
  <li Class="Core40k.CompProperties_ArtifactWeapon">
    <kinds>
      <li>BEWH_ArtifactKind_Relic</li>
    </kinds>
  </li>
</comps>
```

The weapon now counts kills from its first equip. When the wielder reaches 25 kills with it and it's
Excellent or better, it awakens as a relic with one or two traits and gets a name. At 125 kills it
gains another trait.

## Becoming an artifact

A weapon becomes an artifact in one of two ways.

- **By use.** After every credited kill and on every equip, a weapon that isn't an artifact yet
  checks each kind in its `kinds` list, in order. The first kind whose stage 0 conditions are met
  (and whose `wielderRequirements`, `weaponTags` and worker allow it) is applied. A kind whose
  stage 0 has **no conditions** is never reached this way.
- **By code.** Rituals, quest rewards, recipes and similar call
  `ArtifactWeaponUtility.MakeArtifact(weapon, kind, traits, silent)`. This ignores stage 0's
  conditions. Pass `traits` to choose the traits yourself instead of rolling them, and `silent: true`
  to skip the letter. It refuses (with an error) a kind the weapon's comp doesn't list, a kind with
  no stages, a weapon without any of the kind's `weaponTags`, or a weapon that's already an
  artifact.

When stage 0 is applied, in order: traits are rolled, `qualityOnCreate` is applied, forced
decorations and colours are fitted, the name is generated, and the stage letter is sent.

## `ArtifactKindDef`

| Field | Type | Notes |
|---|---|---|
| `traitTags` | `List<string>` | The trait pool: traits whose `kindTags` share a tag with this list. Empty means any trait. |
| `weaponTags` | `List<string>` | Optional. Only weapons with one of these `ThingDef.weaponTags` can become this kind. |
| `stages` | `List<ArtifactStage>` | At least one. Stage 0 is becoming an artifact; later stages add traits. See [Stages](#stages). |
| `wielderRequirements` | `RequirementData` | Optional. When the wielder doesn't meet these, every trait is dormant and kills don't advance stages. See [Requirements](#requirements). |
| `forcedDecorations` | `List<ForcedDecoration>` | Fitted at stage 0 and locked. See [Forced decorations and colours](#forced-decorations-and-colours). |
| `forcedColours` | `ColourPresetDef` | Optional. Applied to the weapon's multi-colour at stage 0. |
| `lockColours` | `bool` | If true, the colouring tab can't change the weapon's colours. Default `false`. |
| `qualityOnCreate` | `QualityCategory` | Optional. Raises the weapon to this quality at stage 0; never lowers it. |
| `nameRulePack` | `RulePackDef` | Optional. Replaces the default `BEWH_NamerArtifactWeapon`. See [Naming](#naming). |
| `namerLabels` | `List<string>` | Optional. Words used for `[weapon_type]` in the name. Default: the weapon's label. |
| `destroyedThought` | `ThoughtDef` | Optional. Given to every free colonist when the artifact is destroyed (not vanished) and its last bearer was a colonist. |
| `workerClass` | `Type` | Default `Core40k.ArtifactKindWorker`. See [Workers](#workers). |

### Stages

Each entry in `stages` is an `ArtifactStage`:

| Field | Type | Notes |
|---|---|---|
| `conditions` | `List<ArtifactCondition>` | All must be met (AND). Empty on stage 0 means "only by code". |
| `traitCount` | `IntRange` | How many non-drawback traits to roll. Default `1~1`. |
| `drawbackCount` | `IntRange` | How many drawback traits to roll. Default `0~0`. |
| `letterLabel` / `letterText` | `string` | The letter for reaching this stage. `{WEAPON}` and `{PAWN}` are replaced. No letter if both are empty. |
| `letterDef` | `LetterDef` | Default `PositiveEvent`. |

Later stages are checked after every credited kill and on equip, one stage at a time. Stage letters
are only sent for player pawns; a raider's weapon still awakens, silently.

### Conditions

| Class | Fields | Met when |
|---|---|---|
| `Core40k.ArtifactCondition_KillCount` | `count` | The weapon has at least `count` kills in total. |
| `Core40k.ArtifactCondition_KillsOfCategory` | `category`, `count` | At least `count` kills of `Humanlike`, `Animal`, `Mechanoid`, `Entity` or `Other`. |
| `Core40k.ArtifactCondition_QualityAtLeast` | `quality` | The weapon's quality is at least this. Default `Excellent`. |
| `Core40k.ArtifactCondition_WielderRequirements` | `requirements` | The current wielder meets the `RequirementData`. |
| `Core40k.ArtifactCondition_StateAtLeast` | `key`, `value`, `label` | The comp's state value for `key` is at least `value`. `label` is what the Artifact tab shows. Use it with a [worker](#workers) that counts something of its own. |

For OR logic, subclass `ArtifactCondition` (`IsMet(comp, wielder)` and `Description(comp)`).

## `ArtifactTraitDef`

| Field | Type | Notes |
|---|---|---|
| `kindTags` | `List<string>` | Which kinds can roll this trait (matched against the kind's `traitTags`). |
| `weaponTags` | `List<string>` | Optional. Only weapons with one of these `weaponTags`. |
| `meleeOnly` / `rangedOnly` | `bool` | Limit to melee or ranged weapons. |
| `exclusionTags` | `List<string>` | Two traits sharing a tag can't be on the same weapon. |
| `commonality` | `float` | Roll weight. Default `1`. |
| `canGenerateAlone` | `bool` | If false, never the first trait rolled. Default `true`. |
| `isDrawback` | `bool` | Rolled from the stage's `drawbackCount` instead of `traitCount`, and shown in red. |
| `traitAdjectives` | `List<string>` | Words for `[trait_adjective]` in the name. |
| `statOffsets` / `statFactors` | `List<StatModifier>` | The weapon's own stats. |
| `wielderStatOffsets` / `wielderStatFactors` | `List<StatModifier>` | The wielder's stats while it's their primary. |
| `verbModifier` | `VerbModifier` | `additionalBurstShotCount`, `additionalRange`, `additionalWarmupTime`, same as [weapon decorations](Decorations#weapon-decorations). |
| `extraDamages` | `List<ExtraDamage>` | Added to projectiles and to every melee tool. |
| `damageDefOverride` | `DamageDef` | Projectiles only, like vanilla. |
| `additionalStoppingPower` | `float` | Added to projectiles. |
| `equippedHediffs` | `List<HediffDef>` | Added to the wielder's brain while equipped, removed on unequip. |
| `givesAbilities` / `givesVFEAbilities` | ability lists | Granted while equipped. |
| `killThought` | `ThoughtDef` | Memory given to the wielder on every credited kill. A `Thought_WeaponTrait` gets the weapon set. |
| `forcedDecorations` / `forcedColours` / `lockColours` | | Like the kind's, fitted when the trait is gained. A trait's `forcedColours` takes over from the kind's. |
| `requirements` | `RequirementData` | When the wielder doesn't meet these, this trait alone is dormant. |
| `devotionOnKill` | `creed`, `amount` | Adds devotion standing to the wielder in that creed on every credited kill. See [Devotion System](Devotion-System). |
| `workerClass` | `Type` | Default `Core40k.ArtifactTraitWorker`. See [Workers](#workers). |

A dormant trait does nothing: no stats, verb changes, hediffs, abilities or worker calls.

## Requirements

`wielderRequirements` on a kind, `requirements` on a trait and
`ArtifactCondition_WielderRequirements` all take the same `RequirementData` node:

```xml
<wielderRequirements>
  <mustHaveRank><li>BEWH_Sergeant</li></mustHaveRank>
  <mustHaveGene><li>BEWH_GeneSeed</li></mustHaveGene>
  <mustHaveGeneOneAmong><li>BEWH_GeneA</li><li>BEWH_GeneB</li></mustHaveGeneOneAmong>
  <mustHaveTrait><Brawler>0</Brawler></mustHaveTrait>
  <mustHaveHediff><li>BEWH_Implant</li></mustHaveHediff>
  <mustHaveResearch><li>BEWH_Research</li></mustHaveResearch>
</wielderRequirements>
```

Every list that is set must be met, except `mustHaveGeneOneAmong`, which needs any one. An `<extra>`
list inside the node (1.7) takes any other [requirement class](Requirements):

```xml
<wielderRequirements>
  <mustHaveGene><li>BEWH_GeneSeed</li></mustHaveGene>
  <extra>
    <li Class="Core40k.PawnRequirement_Skills">
      <skills><Melee>10</Melee></skills>
    </li>
  </extra>
</wielderRequirements>
```

The artifact tab lists what an unworthy wielder is missing, and a stage's
`ArtifactCondition_WielderRequirements` shows each requirement under its line (1.7). Requirements
are checked on equip, on every kill, and every 2500 ticks while held, so a rank or gene gained while
holding the weapon wakes its traits without waiting for a kill.

Kills are always recorded, even by an unworthy wielder. They just don't trigger traits or advance
stages until a worthy one holds the weapon.

## Forced decorations and colours

```xml
<forcedDecorations>
  <li><def>BEWH_Deco_PuritySeal</def></li>
  <li>
    <def>BEWH_Deco_RelicChain</def>
    <colour>(0.8, 0.7, 0.2)</colour>
    <lockColours>true</lockColours>
  </li>
</forcedDecorations>
```

| Field | Notes |
|---|---|
| `def` | The decoration. Its `appliesTo` / `appliesToAll` must cover the weapon, or it's skipped with an error. |
| `colour` / `colourTwo` / `colourThree` | Optional. Default: the decoration's default colours. |
| `mask` | Optional `MaskDef`. |
| `flipped` | Optional. Only if the decoration is flippable. |
| `lockColours` | Hides this decoration's colour boxes in the tab. |

Forced decorations are fitted for free and **locked**: the [decoration tab](Decorations) shows them
with a lock icon and won't remove them, and alternate textures that are incompatible with them are
greyed out. They stay even if the wielder fails the decoration's own requirements. They may be
`showInDecorationTab` false if they shouldn't show in the tab at all.

When an artifact is stripped, only the decorations it forced are removed, never ones the player had
fitted before. If a kind or trait gains a forced decoration in an update, it's fitted on load.

The lock works through `IDecorationLockSource`, which `CompDecorativeBase` checks on every comp of
the item. Another comp can implement it to lock decorations on apparel too.

## Naming

At stage 0 the artifact gets a name, which replaces the weapon's label (unless a vanilla style
precept already names it). The default rule pack `BEWH_NamerArtifactWeapon` (root `r_artifact_name`)
gets these rules:

| Rule | Value |
|---|---|
| `weapon_type` | A random `namerLabels` entry, or the weapon's label |
| `trait_adjective` | A random adjective from the artifact's traits, or the kind's label |
| `kind` | The kind's label |
| `ANYPAWN_nameDef`, `ANYPAWN_nameFull`, `ANYPAWN_nameLast` | A random name |
| `BEARER_*` | The wielder, when held |

Set `nameRulePack` on the kind to use your own pack with the same rules, or override
`ArtifactKindWorker.GenerateName` to do it in code.

## Workers

Workers are stateless, one per def. Anything per-weapon goes in the comp's state bag:
`comp.GetState(key, default)`, `comp.SetState(key, value)`, `comp.AddState(key, delta)`. The state
bag is saved, and `ArtifactCondition_StateAtLeast` can gate a stage on it.

`ArtifactTraitWorker`:

| Method | Default |
|---|---|
| `IsActiveFor(comp, wielder)` | The trait's `requirements`. Override for "punishes anyone but a worthy bearer" drawbacks. |
| `Notify_Equipped(comp, wielder)` / `Notify_Unequipped` | Adds or removes `equippedHediffs` and abilities. |
| `Notify_KilledPawn(comp, wielder, victim)` | `killThought` and `devotionOnKill`. |
| `Notify_Gained(comp, stage)` / `Notify_Lost(comp)` | Nothing. |
| `TickInterval` / `Tick(comp, wielder)` | `0` (never ticks). Return a positive interval to tick while held. |
| `ExtraDescription(comp)` | Nothing. Added to the trait's entry on the stat card. |

`ArtifactKindWorker`:

| Method | Default |
|---|---|
| `CanBecome(weapon)` | `true`. An extra gate for becoming this kind. |
| `Notify_StageReached(comp, stage, wielder)` | Nothing. |
| `Notify_KilledPawn(comp, wielder, victim)` | Nothing. Called before the trait workers. |
| `Notify_Stripped(comp)` | Nothing. |
| `GenerateName(comp, bearer)` | The rule pack, see [Naming](#naming). |

Held weapons don't tick in RimWorld, so trait ticking goes through a registry: an artifact is
registered while held if any active trait has a `TickInterval`, and ticked from
`GameComponent_CoreUtils`.

## Kills

Kills are credited from vanilla's own kill record (`RecordsUtility.Notify_PawnKilled`) to the
killer's **primary** weapon, whether or not it dealt the final blow. This is the same assumption
vanilla makes for weapon trait kill thoughts. Each kill is counted in total, by category and for the
current bearer.

The same hook raises `Core40kEvents.PawnKilled (killed, killer)`, which other code can subscribe to.

## In game

- **Label and inspect string:** the artifact's name, kind and traits.
- **Stat card:** one entry listing each trait with its stats, verb changes and extra damage.
  Drawbacks are red and dormant traits are marked.
- **Artifact tab:** kind, stage, what the next stage needs, kills by category and every bearer
  with their kill count. Added automatically to every ThingDef with the comp, and only visible
  once the weapon is an artifact.
- **Pawn stats:** wielder stat offsets show under gear, and factors show in the stat explanation
  under "Artifact traits".

## Code API

```csharp
var comp = ArtifactWeaponUtility.ArtifactOf(thing);    // a weapon, or a pawn's primary
ArtifactWeaponUtility.MakeArtifact(weapon, kind, traits: null, silent: false);

comp.IsArtifact; comp.Kind; comp.Traits; comp.Stage; comp.Name; comp.Kills; comp.Bearers;
comp.Wielder; comp.WielderMeetsRequirements; comp.NextStage;
comp.CanBecome(kind, out reason);
comp.TryAdvanceStage(wielder, silent);   // checks the next stage's conditions
comp.CanAddTrait(trait); comp.AddTrait(trait); comp.RemoveTrait(trait);
comp.TraitActive(trait);
comp.Strip();                            // back to a plain weapon; kills and bearers stay
```

## Debugging

Dev mode, **RimDark** category, acting on the selected weapon or the selected pawn's primary:
*Artifact: make...*, *add trait...*, *remove trait...*, *add 10 kills*, *advance stage*, *strip*.

`ConfigErrors` at load:

- **Kinds:** no stages, a stage that rolls neither traits nor drawbacks, a stage after stage 0 with
  no conditions (it can never be reached), a null condition, a forced decoration with no def, or a
  worker class of the wrong type. A kind that needs drawbacks but has none in its pool logs a
  warning.
- **Traits:** `commonality` 0 or less on a non-drawback, both `meleeOnly` and `rangedOnly`,
  `damageDefOverride` on a melee-only trait, `devotionOnKill` without a creed, a forced decoration
  with no def, or a worker class of the wrong type.

## Save compatibility

Additive. A weapon saved before it had the comp loads as a plain weapon with no kills. Everything is
saved by def name or as text. If the mod adding a kind is removed, the artifact is stripped with one
warning and keeps its kill and bearer history; removed traits are dropped.

## Code reference

| Type | Role |
|---|---|
| `ArtifactKindDef` / `ArtifactStage` / `ArtifactKindWorker` | Kinds, their stages and kind-level hooks |
| `ArtifactTraitDef` / `ArtifactTraitWorker` | Traits and trait-level hooks |
| `ArtifactCondition` and subclasses | Stage conditions |
| `CompProperties_ArtifactWeapon` / `CompArtifactWeapon` | The comp: state, stages, stats, verbs, locks, saving |
| `ArtifactKillRecord` / `ArtifactBearerRecord` | Kill counts and bearer history |
| `RequirementData`, `ForcedDecoration`, `DevotionOnKill` | XML data holders |
| `ArtifactWeaponUtility` | `MakeArtifact`, `ArtifactOf`, tick registry, kill subscriber, tab injection |
| `HarmonyPatch_ArtifactProjectileLaunch` | Applies extra damage, damage override and stopping power to projectiles |
| `HarmonyPatch_PawnKilledEvent` / `Core40kEvents` | The shared kill event |
| `ITab_Artifact` | The Artifact tab |
| `IDecorationLockSource` | Lets a comp lock decorations and colours |

Translation keys are under `BEWH.Framework.Artifact.*`.
