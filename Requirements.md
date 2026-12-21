# Requirements (1.7)

Everything in the framework that gates content on a pawn uses the same requirement classes:

| Where | Field | Older fields turned into requirements |
|---|---|---|
| `RankDef` | `<requirements>` | `requiredSkills`, `requiredTraitsAll/OneAmong`, `requiredTitlesAll/OneAmong`, `requiredGenesAll/OneAmong`, `requiredHediffsAll/OneAmong`, `requiredAgeRange`, `requiredGender`, `slaveRank`, `incompatibleRanks` |
| `RankCategoryDef` | `<unlockRequirements>`, `<lockRequirements>` | `unlockedByGene/Hediff/Trait/Title`, `lockedByGene/Hediff/Trait/Title` |
| `DecorationDef` (and `ExtraDecorationDef`, `AlternateBaseFormDef`) | `<requirements>` | `mustHaveRank`, `mustHaveGene`, `mustHaveGeneOneAmong`, `mustHaveTrait`, `mustHaveHediff`, `mustHaveResearch` |
| `GeneVariantDef` | `<requirements>` | the same `mustHave` fields |
| `DefModExtension_CustomizableGene` | `<requirements>` | the same `mustHave` fields |
| `ArtifactKindDef.wielderRequirements`, `ArtifactTraitDef.requirements`, `ArtifactCondition_WielderRequirements.requirements` | `<extra>` inside the block | the same `mustHave` fields inside the block |

The older fields keep working unchanged: at load time they become requirements, and the list adds
more after them. `mustHaveGeneOneAmong` now also works on gene variants and gene slots (1.7).

Everywhere a requirement is shown (rank tab, decoration and gene customization tooltips, rank
category menu, artifact tab), each requirement is a header with one line per entry: white when met,
red when not. The header ends in ✓ when its section as a whole is met and a red × when it isn't, so a
"one among" section shows ✓ as soon as one entry is met even though the others stay red.

```xml
<Core40k.ExtraDecorationDef>
  <defName>BEWH_Deco_VeteranHonours</defName>
  <!-- ... -->
  <mustHaveRank><li>BEWH_Rank_Sergeant</li></mustHaveRank>
  <requirements>
    <li Class="Core40k.PawnRequirement_Age"><minAge>40</minAge></li>
    <li Class="Core40k.PawnRequirement_Skills">
      <skills><Melee>12</Melee></skills>
    </li>
  </requirements>
</Core40k.ExtraDecorationDef>
```

## Classes

| Class | Fields | Met when |
|---|---|---|
| `PawnRequirement_Skills` | `skills` (see [Skills](#skills)), `oneAmong`, `minCount`, `useSum`, `sumMin`, `sumMax` | skills within their levels, or their summed levels within `sumMin`–`sumMax` |
| `PawnRequirement_Ranks` | `ranks` (`<BEWH_Rank_Sergeant>30</BEWH_Rank_Sergeant>`, days; `0` = just held), `oneAmong` | ranks held (for `daysAs` days, scaled by `BEWH_RankLearningFactor`). Entries whose rank isn't loaded are skipped (1.7) |
| `PawnRequirement_Traits` | `traits` (`<Nerves>2</Nerves>`: trait and degree; `<Bloodlust/>` = degree 0), `oneAmong` | traits present |
| `PawnRequirement_Titles` | `titles` (see [Rank System](Rank-System#title-requirements-royalty)), `oneAmong` | titles held; ignored without Royalty |
| `PawnRequirement_Genes` | `genes`, `oneAmong`, `passWithoutGeneTracker` | genes active |
| `PawnRequirement_Hediffs` | `hediffs`, `oneAmong` | hediffs present |
| `PawnRequirement_Research` | `projects`, `oneAmong` | research finished (doesn't look at the pawn) |
| `PawnRequirement_Age` | `minAge`, `maxAge` (`-1` = no limit) | biological age in range |
| `PawnRequirement_Gender` | `gender` | pawn has that gender |
| `PawnRequirement_SlaveOfColony` | — | pawn is a slave of the colony |
| `PawnRequirement_NotSlaveOfColony` (1.7) | — | pawn is not a slave of the colony; only listed in the tooltip when unmet. Every `RankDef` without a `PawnRequirement_SlaveOfColony` (or `slaveRank`) gets it automatically |
| `PawnRequirement_IncompatibleRanks` | `ranks` | none of the ranks held |
| `PawnRequirement_BodyType` | `bodyTypes` | the pawn's body type as worn is one of them (see below) |

- `oneAmong` (default `false`) means at least one entry is enough instead of all of them.
- `minCount` (1.7, default `0`) means at least that many entries, e.g. any 2 of 4 genes. It works on
  every class with a list (skills, ranks, traits, titles, genes, hediffs, research) and takes
  precedence over `oneAmong`. The header reads "At least N of the following".
- When there is no pawn to judge (an item customized with nobody selected, an artifact nobody
  holds), every requirement that looks at the pawn is unmet. `PawnRequirement_Research` still applies.
- `PawnRequirement_Genes`: a pawn without a gene tracker has none of the genes. With
  `passWithoutGeneTracker` set, "all" passes for such a pawn instead (and "one among" still fails),
  which is how the `RankDef` gene fields have always behaved; the fields set it for you.
- `PawnRequirement_BodyType` on an apparel decoration uses the body type that apparel forces
  (`DefModExtension_ForcesBodyType`), otherwise the pawn's own. Anywhere else (ranks, weapons, genes)
  it uses the one forced by any customizable armour the pawn wears, and is met when they wear none.
  Vanilla body types only match themselves (1.7). A modded one also matches what its
  `DefModExtension_BodyTypeTextureFallback` lists, and the vanilla body type its defName contains
  (`MyMod_Hulk` counts as Hulk).
- Fitted decorations are re-checked when the armour is equipped, against every requirement except
  research, and removed when the pawn no longer qualifies (see [Decorations](Decorations)).

### Skills

Each entry in `skills` is a skill with the levels it must be within (1.7). The short form is named
after the skill:

```xml
<skills>
  <Shooting>6</Shooting>         <!-- at least 6 -->
  <Melee>(8, 12)</Melee>         <!-- 8 to 12 -->
  <Social>(0, 4)</Social>        <!-- at most 4 -->
  <Intellectual/>                <!-- any level, for useSum -->
</skills>
```

The long form still works and takes `maxLevel` too:
`<li><skill>Melee</skill><level>8</level><maxLevel>12</maxLevel></li>`.

```xml
<!-- One among: Shooting or Melee at 6 or more -->
<li Class="Core40k.PawnRequirement_Skills">
  <skills><Shooting>6</Shooting><Melee>6</Melee></skills>
  <oneAmong>true</oneAmong>
</li>

<!-- Any 2 of these 3 at 8 or more -->
<li Class="Core40k.PawnRequirement_Skills">
  <skills><Shooting>8</Shooting><Melee>8</Melee><Medicine>8</Medicine></skills>
  <minCount>2</minCount>
</li>

<!-- Melee + Shooting adds up to 20 or more -->
<li Class="Core40k.PawnRequirement_Skills">
  <skills><Shooting/><Melee/></skills>
  <useSum>true</useSum>
  <sumMin>20</sumMin>                <!-- sumMax for an upper bound; -1 = none -->
</li>
```

With `useSum`, only the total counts: per-skill levels, `oneAmong` and `minCount` are ignored (and
reported at startup). The tooltip lists each skill's current level and a "Total: N (needs …)" line
coloured by whether the sum is in range. `RankDef.requiredSkills` takes the long form only; use a
`PawnRequirement_Skills` in `<requirements>` for ranges, counts and sums on a rank.

### Lock lists

`RankCategoryDef.lockRequirements` works the other way round: the category is locked as soon as the
pawn meets **any** of them. In the category menu's tooltip they are shown with the colours flipped,
so what locks the category is red. A requirement with nothing to check (titles while Royalty is off)
never locks.

```xml
<Core40k.RankCategoryDef>
  <defName>BEWH_RankCategory_Inquisition</defName>
  <unlockRequirements>
    <li Class="Core40k.PawnRequirement_Traits">
      <traits><Psychopath/><Bloodlust/></traits>
      <oneAmong>true</oneAmong>
    </li>
  </unlockRequirements>
  <lockRequirements>
    <li Class="Core40k.PawnRequirement_Genes">
      <genes><li>BEWH_Gene_Mutant</li></genes>
      <oneAmong>true</oneAmong> <!-- locked if the pawn has any of these -->
    </li>
  </lockRequirements>
  <!-- ranks ... -->
</Core40k.RankCategoryDef>
```

## Writing your own requirement

Subclass `Core40k.PawnRequirement` and list it with `Class="..."`; no Def subclass is needed, and the
same requirement works on ranks, decorations, gene variants, artifacts and categories alike (also
through a patch). `Describe` writes the text and returns whether the requirement is met; the
framework does the spacing, indentation and colour:

```csharp
public class PawnRequirement_ArtificialParts : Core40k.PawnRequirement
{
    public int count = 1;

    public override bool Describe(RequirementContext context, RequirementReport report)
    {
        var installed = context.pawn?.health.hediffSet.hediffs.Count(h => h is Hediff_AddedPart or Hediff_Implant) ?? 0;
        var met = installed >= count;
        report.Header("Implants:");
        report.Line($"{count} artificial parts (has {installed})", met);
        return met;
    }
}
```

```xml
<requirements>
  <li Class="MyMod.PawnRequirement_ArtificialParts"><count>3</count></li>
</requirements>
```

- `RequirementContext` holds `pawn` (can be null), `RankComp` (looked up when used), and for rank
  checks `rank`, `category`, `CategoryData` (the rank's entry in that category) and
  `RankLearningFactor`. `rank` and `category` are null everywhere else.
- `RequirementReport` has `Header(text)`, `Line(text, met)` (`indent: false` for a line without a
  header), `Gap()` and `BuildingText`. When the report is `RequirementReport.NoText` nothing is written.
- Headers get their ✓ / × from what `Describe` returns. A requirement that writes several sections
  can call `report.MarkHeaders(met)` after each one to give each header its own mark.
- `IsMet(context)` is what the quick checks call (every rank of every colonist, every fitted
  decoration on equip). By default it runs `Describe` without text; override it when building the
  line costs more than the check.
- Override `DependsOnPawn` to return `false` if the requirement doesn't look at the pawn, and
  `IsEmpty` to return `true` when it has nothing to check.
- `ConfigErrors(Def parent)` reports bad XML at startup.

From code, `RequirementUtility.AllMet(list, context)`, `AnyMet`, `DescribeAll(list, context, report)`
and `Report(list, context, out string text)` check a list, and every Def above exposes its full list
as `AllRequirements` (`AllUnlockRequirements` / `AllLockRequirements` on categories). The older
`RequirementUtility.MeetsRequirements` / `HasRequirements` overloads that take separate lists still
work.
