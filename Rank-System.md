# Rank System

The rank system gives pawns a comp-backed, requirement-gated progression of `RankDef`s, grouped
into `RankCategoryDef` trees, with its own pawn inspect tab. It's used for things like a Space
Marine's chapter rank ladder, but is entirely generic — any pawn can carry it.

## Adding the comp

```xml
<ThingDef ParentName="BasePawn">
  <defName>BEWH_SpaceMarine</defName>
  <comps>
    <li Class="Core40k.CompProperties_RankInfo" />
  </comps>
</ThingDef>
```

`CompRankInfo` (`ThingComp`) is the runtime state: which `RankDef`s a pawn holds, how many days
they've held each, and which limited-rank slots they occupy. The same comp also carries the pawn's
[devotion](Devotion-System) state and [apparel set bonuses](Apparel-Set-Bonuses), so those systems
need no second comp. In code that runs often, prefer `Core40kPawnData.Of(pawn)` over
`pawn.GetComp<CompRankInfo>()` — it caches the lookup per pawn.

The rank tab (`ITab_RankSystem`, translation key `BEWH.Framework.RankSystem.RankTab`) only appears
for pawns carrying this comp (or always, if `Core40kModSettings.alwaysShowRankTab` is enabled in
dev/debug settings).

- It shows for colonists and, on 1.7, for slaves of the colony, so `slaveRank` ranks can be
  granted. Prisoners don't get it.
- A slave can only take ranks that require a slave (`slaveRank`, or a
  `PawnRequirement_SlaveOfColony` in `<requirements>`); every other rank is unavailable to them.

## `RankCategoryDef` — a rank tree

```xml
<Core40k.RankCategoryDef>
  <defName>BEWH_RankCategory_Astartes</defName>
  <label>Astartes chapter ranks</label>

  <!-- optional: gate the whole tree behind a gene/hediff/trait -->
  <unlockedByGene>BEWH_Gene_Astartes</unlockedByGene>
  <!-- lockedByGene / lockedByHediff / lockedByTrait (+ traitDegree) also available -->

  <!-- (1.7) any requirement classes: all unlockRequirements must be met, and any met
       lockRequirement locks the tree. See Requirements -->
  <unlockRequirements>
    <li Class="Core40k.PawnRequirement_Age"><minAge>18</minAge></li>
  </unlockRequirements>

  <!-- optional (Royalty only, see below) -->
  <unlockedByTitle MayRequire="Ludeon.RimWorld.Royalty">Knight</unlockedByTitle>
  <lockedByTitle MayRequire="Ludeon.RimWorld.Royalty">Baron</lockedByTitle>

  <ranks>
    <li>
      <rankDef>BEWH_Rank_Neophyte</rankDef>
      <displayPosition>(0,0)</displayPosition> <!-- position in the tab's tree layout -->
    </li>
    <li>
      <rankDef>BEWH_Rank_Battlebrother</rankDef>
      <displayPosition>(0,1)</displayPosition>
      <rankRequirements>
        <BEWH_Rank_Neophyte>30</BEWH_Rank_Neophyte> <!-- must have held this rank >= 30 days -->
      </rankRequirements>
    </li>
    <li>
      <rankDef>BEWH_Rank_Sergeant</rankDef>
      <displayPosition>(0,2)</displayPosition>
      <rankRequirementsOneAmong>
        <BEWH_Rank_Battlebrother>60</BEWH_Rank_Battlebrother>
        <BEWH_Rank_Apothecary>0</BEWH_Rank_Apothecary>
      </rankRequirementsOneAmong>
    </li>
  </ranks>
</Core40k.RankCategoryDef>
```

Each `<li>` under `ranks` is a `RankCategorySpecificData`: the `rankDef`, its `displayPosition`
in the tab's tree layout, and its prerequisites within *this* category —
`rankRequirements` (must hold **all** listed ranks for at least the given number of days) and
`rankRequirementsOneAmong` (must hold **at least one**). A rank can appear in more than one
category, and its prerequisites are specific to whichever category it's being evaluated in; to show
the link between the two trees, give it a [bridge](#bridges-between-categories-17).

## `RankDef` — one rank

```xml
<Core40k.RankDef>
  <defName>BEWH_Rank_Sergeant</defName>
  <label>sergeant</label>
  <rankTier>3</rankTier>                 <!-- ordering; UnlockRank sets pawn.story.Title from the highest tier held -->
  <rankIconPath>UI/Rank/Sergeant</rankIconPath>
  <newPawnCardTitle>Sergeant</newPawnCardTitle> <!-- defaults to label if unset -->

  <colonyLimitOfRank>(1, 0)</colonyLimitOfRank> <!-- x: base slots, y: +1 slot per y colonists. See below -->

  <requiredSkills>
    <li><skill>Melee</skill><level>8</level></li>
  </requiredSkills>
  <requiredGenesAll><li>BEWH_Gene_Astartes</li></requiredGenesAll>
  <requiredTraitsOneAmong>
    <Bloodlust>0</Bloodlust> <!-- <TraitDef>degree</TraitDef> -->
  </requiredTraitsOneAmong>
  <incompatibleRanks><li>BEWH_Rank_Chaplain</li></incompatibleRanks>

  <!-- (1.7) Extra requirement classes, checked after the fields above. See "Requirement classes" below -->
  <requirements>
    <li Class="Core40k.PawnRequirement_Hediffs">
      <hediffs><li>BEWH_Hediff_BlackCarapace</li></hediffs>
    </li>
  </requirements>

  <!-- Royalty-only, see "Title requirements" below -->
  <requiredTitlesOneAmong>
    <li MayRequire="Ludeon.RimWorld.Royalty">Knight</li>
  </requiredTitlesOneAmong>

  <!-- What unlocking the rank grants -->
  <statOffsets><MeleeHitChance>0.05</MeleeHitChance></statOffsets>
  <statFactors><MoveSpeed>1.1</MoveSpeed></statFactors>
  <givesAbilities><li>BEWH_Ability_RallyCry</li></givesAbilities>
  <givesHediffs>
    <!-- The element name is the HediffDef. bodyPartDef is optional; initialSeverity defaults to 0, so set it -->
    <BEWH_Hediff_VeteranScars>
      <initialSeverity>1</initialSeverity>
    </BEWH_Hediff_VeteranScars>
  </givesHediffs>
  <recreationFromSkills><li>Melee</li></recreationFromSkills> <!-- training counts as recreation -->
  <givesPassions>
    <li><skill>Melee</skill><modType>AddOneLevel</modType></li> <!-- or DropAll -->
  </givesPassions>
  <removeRanksOnUnlock><li>BEWH_Rank_Neophyte</li></removeRanksOnUnlock>
  <customEffectDescriptions>
    <li>Commands squad formations.</li> <!-- flavour text only, shown in the rank's bonus list -->
  </customEffectDescriptions>

  <!-- (1.7) Extra effect classes, applied after the fields above. See "Rank effects" below -->
  <effects>
    <li Class="MyMod.RankEffect_SquadBanner" />
  </effects>
  <specialistRank>false</specialistRank>
  <defaultFirstRank>false</defaultFirstRank>
</Core40k.RankDef>
```

### Colony limits

`colonyLimitOfRank` is a `Vector2`: `x` is a flat cap, `y` is "one more slot per `y` colonists".

| Value | Meaning |
|---|---|
| `(1, 0)` | exactly 1 in the colony ever |
| `(0, 10)` | uncapped base, +1 slot per 10 colonists |
| `(1, 10)` | 1 base slot, +1 more per 10 colonists |

`GameComponent_RankInfo.CurrentAmountOfRank` is counted from the pawns themselves: every living pawn of the player faction that is not a prisoner
or slave, wherever it is (maps, caravans, world, transporters), counts once for each limited rank it
holds. Raiders, visitors, prisoners, slaves and pawns taken by another faction (mind control,
kidnapping) take up no slot while in that state.

When a pawn starts counting again (recruited, released, freed, returning from another faction,
resurrected) and one of its limited ranks is already full, that pawn loses the rank
(`RankUtils.StripRanksOverLimit`, highest tier first) and the player gets a message. The count is
cached and rebuilt after rank, faction or guest status changes, deaths, and every 2500 ticks.
Call `GameComponent_RankInfo.Notify_RankHoldersChanged()` if your code moves pawns in a way the
framework cannot see. `rankLimits`, `CompRankInfo.LimitCountedRanks`, `PawnGainedRank`,
`PawnLostRank` and `PawnResetRanks` remain for compatibility but no longer affect the count.

`RankUtils.CountsTowardsRankLimits(Pawn)` (1.7) is the rule above as one call: it returns `true`
when the pawn is alive, of the player faction, and not a prisoner or slave. The framework uses it
for the count itself and to spot pawns joining or leaving the count. Use it in your own code before
granting a limited rank, so a pawn that doesn't count yet isn't held to the cap and one that does
isn't pushed over it:

```csharp
var comp = pawn.GetComp<CompRankInfo>();
if (RankUtils.CountsTowardsRankLimits(pawn) && RankUtils.IsLimited(rank)
    && !comp.GameComponentRankInfo.CanHaveMoreOfRank(rank))
{
    return; // no free slot for this rank
}
```

### Title requirements (Royalty)

`requiredTitlesAll`/`requiredTitlesOneAmong` on a `RankDef`, or `unlockedByTitle`/`lockedByTitle`
on a `RankCategoryDef`, take a `RoyalTitleRequirement`:

```xml
<requiredTitlesAll>
  <li MayRequire="Ludeon.RimWorld.Royalty">
    <title>Knight</title>
    <faction>Empire</faction>     <!-- optional: restrict to one faction's title ladder -->
    <exactTitle>false</exactTitle> <!-- false (default): this title or more senior; true: exact match -->
    <inEffectOnly>true</inEffectOnly> <!-- default: ignore titles suspended by faction relations -->
  </li>
</requiredTitlesAll>
```

The shorthand `<li>Knight</li>` form works too (title only, all other fields default).
**When Royalty is not active, title requirements are ignored entirely** rather than making the
rank unreachable — always wrap them in `MayRequire="Ludeon.RimWorld.Royalty"` so they resolve
quietly either way. `exactTitle="false"` compares `RoyalTitleDef.seniority` numerically, so a
modded faction's own title ladder can accidentally satisfy a requirement written against a vanilla
faction's titles unless you set `<faction>`.

### Requirement classes (1.7)

Rank requirements use the shared [requirement classes](Requirements). At load time the fields above
(`requiredSkills`, `requiredTraitsAll`, `incompatibleRanks`, …) are turned into these, and a rank's
`<requirements>` list adds more after them, so existing XML keeps working unchanged. The rank tab shows
each requirement as a header with one line per entry, white when met and red when not, and the header
ends in ✓ or a red × for its section as a whole. See [Requirements](Requirements) for the list of
classes and how to write your own; a custom requirement written for ranks works on decorations, gene
variants and artifacts too.

Two requirements are built in and only make sense on ranks: `RankRequirement_ColonyLimit` (from
`colonyLimitOfRank`) and `RankRequirement_CategoryRanks` (the category's `rankRequirements` /
`rankRequirementsOneAmong`). They are always set through those fields. Unlike the category's lists,
a `PawnRequirement_Ranks` in `<requirements>` applies in every category the rank is in. In rank checks
the `RequirementContext` also carries `rank`, `category`, `CategoryData` and `RankLearningFactor`.

#### Overriding `RequirementMet` (older way)

Subclasses that override
`RequirementMet(StringBuilder stringBuilder, Pawn pawn, CompRankInfo rankComp, RankCategoryDef currentlySelectedRankCategory, out string reason)`
keep working. If an override never calls `base.RequirementMet`, the framework still checks the
rank's own requirements and adds them to the text. Lines you append yourself are shown as written;
use `RankDef.AppendRequirementHeader(stringBuilder, header)` and
`RankDef.AppendRequirement(stringBuilder, text, met)` to get the same layout and colour, and append
them before calling base, which turns the builder into `reason`. To check a rank from code, call
`rankDef.RequirementMet(pawn, rankComp, category)` (result only) or the overload with
`out string reason` (with text) rather than the virtual method.

### Rank effects (1.7)

What a rank does while held is a list of `RankEffect` classes, the same way its requirements are a
list of requirement classes. At load time the `givesX` fields become effects, and a rank's
`<effects>` list adds more after them, so existing XML keeps working unchanged:

| Class | Fields | Built from |
|---|---|---|
| `RankEffect_Stats` | `statOffsets`, `statFactors` | `statOffsets`, `statFactors` |
| `RankEffect_Abilities` | `abilities`, `vfeAbilities` | `givesAbilities`, `givesVFEAbilities` |
| `RankEffect_Hediffs` | `hediffs` (`<HediffDef>` elements holding `bodyPartDef`, `initialSeverity`) | `givesHediffs` |
| `RankEffect_RecreationFromSkills` | `skills` | `recreationFromSkills` |
| `RankEffect_Passions` | `passions` | `givesPassions` |
| `RankEffect_RemoveRanks` | `ranks` | `removeRanksOnUnlock` (always applied after the others) |
| `RankEffect_Description` | `descriptions` (text only, under "Other effects") | `customEffectDescriptions` (always listed last) |

The built-in classes can be listed in `<effects>` too, which is handy from a patch: stats and
recreation skills in `<effects>` count the same as the fields.

To write your own, subclass `Core40k.RankEffect` and override what you need. `Apply` runs when the
pawn gains the rank, `Remove` when it loses it (the rank is already out of `UnlockedRanks` by then),
`Describe` writes the rank tab's bonus text, and `Notify_Killed` runs when a holder dies. `Remove`
should be safe on a pawn that has already lost what `Apply` gave.

```csharp
public class RankEffect_SquadBanner : Core40k.RankEffect
{
    public override void Apply(CompRankInfo rankComp, RankDef rank) { /* give the banner */ }

    public override void Remove(CompRankInfo rankComp, RankDef rank) { /* take it back */ }

    public override void Describe(EffectReport report)
    {
        report.Line("Squad", "Carries the company banner");
    }
}
```

`EffectReport` collects the bonus text as sections: `Line(header, text)` adds a line to that
header's section, and lines written under a header that already exists join it, so an effect that
writes under `EffectReport.StatsHeader` or `AbilitiesHeader` lands in the same section as the
built-in ones. It also has `Stats(offsets, factors)`, `Grants(abilities, vfeAbilities, hediffs)` and
`Defs(header, defs)`. Decoration, gene variant and set bonus tooltips are written with the same class,
so effect text looks alike everywhere.

From code, `rankDef.AllEffects` is the full list, and `AllStatOffsets`, `AllStatFactors`,
`AllRecreationSkills` and `AllPassions` gather those from every effect of the rank.

#### Overriding `UnlockRank`, `RemoveRank` and `BuildRankBonusString` (older way)

Subclasses that override these keep working, as long as they call base: the base methods are what
apply, remove and describe the rank's effects. To add bonus text, overriding
`DescribeEffects(EffectReport report)` (call base) is simpler than `BuildRankBonusString`, whose
`StringBuilder` parameter is no longer used.

## Pre-unlocked ranks on a `PawnKindDef`

`DefModExtension_PawnKindRanks` grants ranks automatically when a pawn of that kind generates
(hooked on `PawnGenerator.GeneratePawn`, after genes/traits/hediffs/gear are already applied, so
gene/hediff/trait-gated categories evaluate correctly):

```xml
<PawnKindDef ParentName="BEWH_SpaceMarineBase">
  <defName>BEWH_UltramarinesSergeant</defName>
  <modExtensions>
    <li Class="Core40k.DefModExtension_PawnKindRanks">
      <ranks>
        <li>
          <rank>BEWH_Rank_Sergeant</rank>
          <daysAsRank>15</daysAsRank> <!-- backdated, so time-gated follow-ups are reachable at once -->
        </li>
        <li> <!-- weighted random pick instead of a fixed rank -->
          <chance>0.25</chance>
          <rankOptions>
            <li><rank>BEWH_Rank_Apothecary</rank><weight>1</weight></li>
            <li><rank>BEWH_Rank_Techmarine</rank><weight>1</weight></li>
            <li><rank>BEWH_Rank_Chaplain</rank><weight>0.5</weight></li>
          </rankOptions>
          <daysAsRank>10</daysAsRank>
        </li>
      </ranks>
    </li>
  </modExtensions>
</PawnKindDef>
```

Each entry:

| Field | Default | Meaning |
|---|---|---|
| `rank` | — | A fixed rank |
| `rankOptions` | — | Weighted random pick, used when `rank` is unset |
| `rankCategory` | auto | The category to grant it in. Left unset, the first category containing the rank |
| `includePrerequisites` | `true` | Also grants everything the rank requires, recursively. For a `rankRequirementsOneAmong` prerequisite the lowest-tier option is picked |
| `chance` | — | 0–1 roll for the entry |
| `daysAsRank` | — | Backdates the rank by this many days |
| `requireCategoryUnlocked` | `true` | Skip the entry if the pawn fails the category's own unlock gate |

Ranks are granted lowest-tier first, so `pawn.story.Title` ends up reflecting the highest tier
actually granted. Only player-faction pawns generated this way consume colony rank-limit slots.

## Resetting ranks

`CompRankInfo.ResetRanks(RankCategoryDef categoryOrNull)` strips every rank in one category (or,
passed `null`, every rank the pawn holds) and re-arms that category's eligibility-notification
flags so the pawn can be told about them again as they re-earn them. This is exposed to XML as an
ability effect — see `CompAbilityEffect_ResetRanks` in
[Comps and Abilities](Comps-and-Abilities#ability-effects).

## The rank tree view (1.7)

The rank tab's tree has no scrollbars: drag empty space to move it, scroll to zoom (0.4x to 2x,
around the cursor), and double-click empty space to fit it back in view. It opens fitted to the
whole tree, between 0.75x and 1x; a tree too big to fit at 0.75x opens on its leftmost column, and
the rest is a drag or scroll away. `displayPosition` is unchanged: rows don't need to start at 0,
and `x` may be negative.

Lines to `rankRequirementsOneAmong` prerequisites are dashed, since any one of them is enough. A
one-among list with a single rank is a hard requirement and stays solid.

### Bridges between categories (1.7)

When a rank is placed in two categories, a bridge shows how the trees connect. Next to the rank,
greyed "ghost" copies of ranks from the other tree appear, outlined in that tree's colour and linked
by a dashed line. Clicking a ghost opens the other category with the same rank selected and in view.

```xml
<!-- In BEWH_RankCategory_Schola -->
<li>
  <rankDef>BEWH_Rank_Acolyte</rankDef>
  <displayPosition>(6, 0)</displayPosition>
  <rankRequirements><BEWH_Rank_Cadet>7</BEWH_Rank_Cadet></rankRequirements>
  <bridges>
    <BEWH_RankCategory_Psyker>Portal</BEWH_RankCategory_Psyker>
  </bridges>
</li>
```

Each entry under `bridges` is named after the other category, and its value is the role:

| Role | Ghosts shown | Placed |
|---|---|---|
| `Portal` | the ranks that follow this one in the other category (the tree continues there) | to the right |
| `Entrance` | the ranks this one requires in the other category (it can be reached from there) | to the left |

- Declaring one side is enough: the other category gets the opposite role automatically. Declare
  both sides only to place the ghosts yourself on that side too.
- Ghosts go in the first free spot near the rank. Add an offset in cells to fix the spot, e.g.
  `Entrance (-1.5, 0)` or `Portal (0, 1.5)`. Ghosts stack downwards from there, centred on it.
- Up to three ghosts are shown per bridge; the last says "+N more" when hovered, and the tooltip
  lists them all.
- If the other category is locked for the pawn, its ghosts show a lock and clicking them gives the
  reason instead (god mode opens it anyway).
- The rank's own tooltip in the tree names the categories it is bridged to.
- `treeColor` on a `RankCategoryDef` sets the colour of ghosts that lead into it
  (`<treeColor>(0.3, 0.8, 0.8)</treeColor>`, default purple).
- Startup errors: a bridge to the rank's own category, to a category that doesn't place the rank,
  or the same role declared on both sides.
- Bridges only change the view. Holding a rank counts in every category it's placed in, as before.
- Mods using the Ranks of Imperium (KhRanks40k) bridge format can switch by removing
  `Class="KhRanks40k.RankBridgeData"` from the entry; the `bridges` XML is the same.

## Testing in dev mode (1.7)

With dev mode on, the rank tab has buttons for testing a rank tree:

- **reset ranks** (top right of the tab) runs `ResetRanks` on the open category.
- **give rank / remove rank** (right of the selected rank's name) gives the rank, ignoring its
  requirements, or takes it away.
- **-1d / +1d** (left of the name, only for a held rank) changes how many days the pawn has held it,
  for testing `ranks` requirements with a minimum number of days. Hold shift to change it by 10.

With god mode on, every category can be opened from the category menu, whatever its unlock and lock
requirements; locked ones are marked "(god mode)" and still show their requirements as a tooltip.
Any colonist with the rank comp gets the tab.

## Gating abilities on ranks

An `AbilityDef` from any mod can require that its caster currently holds certain ranks by adding
`Core40k.CompProperties_AbilityRequireRank` to its `<comps>` — `requiredRanksAll` (every one) and/or
`requiredRanksOneAmong` (at least one). The gizmo stays visible but disabled with the missing rank
named, and the requirement is re-evaluated every time, so stripping the rank revokes the ability
immediately. Details and XML in
[Comps and Abilities](Comps-and-Abilities#compabilityeffect_requirerank-compproperties_abilityrequirerank).
