# Devotion System

> **🚧 Work in progress / experimental.** This system works but is still being built, and no RimDark
> content mod uses it yet. Def fields, class names and behaviour may still change between updates,
> so expect to revisit your XML if you build on it now. See
> [Not yet in the framework](#not-yet-in-the-framework) for what is still missing.

The devotion system tracks how far a pawn has fallen — or risen — in the service of a patron. It is a
generic standing-and-tier framework: the framework ships the machinery and **no content**. Until a
content mod adds creeds, nothing in the game changes. The first tenant is Chaos (Khorne, Nurgle,
Tzeentch, Slaanesh, Undivided); the Imperial Creed for Sisters of Battle and Chapter doctrine for
Astartes are the same machinery with different defs.

State lives on `CompRankInfo`, the same comp the [Rank System](Rank-System) uses, so every pawn that
can hold ranks can hold devotion. There is no new comp to add.

## Vocabulary

| Term | What it is |
|---|---|
| **Faith** (`DevotionFaithDef`) | The umbrella and its house rules — tolerance, budget, polarity, colony smoothing, baseline opinions toward other faiths. Has no standing of its own. |
| **Creed** (`DevotionCreedDef`) | One patron inside a faith. Owns the tier ladder and every per-pawn number. |
| **Tier** (`DevotionTierDef`) | A standing threshold on a creed with a payload (hediffs, stats, abilities, traits, memories, custom effects). |
| **Standing** | A float per creed per pawn, `0 .. creed.maxStanding`. Tiers are reached by crossing thresholds. |
| **Dominant creed** | The creed a pawn has the most standing in. Opinions are resolved from it; the pawn's "faith" is its faith. |
| **Consequence track** (`ConsequenceTrackDef`) | A colony-wide meter fed by a faith's total standing that fires incidents at thresholds (Warp Attention, Ecclesiarchy Scrutiny …). |

## `DevotionFaithDef`

```xml
<Core40k.DevotionFaithDef>
  <defName>BEWH_RuinousPowers</defName>
  <label>Ruinous Powers</label>
  <tolerance>Shared</tolerance>        <!-- Exclusive | Shared | Syncretic -->
  <budget>Shared</budget>              <!-- Independent | Shared -->
  <polarity>Unwilling</polarity>       <!-- Consensual | Unwilling -->
  <colonySmoothingPerDay>0.15</colonySmoothingPerDay>
  <focusToleranceCurveMax>1</focusToleranceCurveMax>
  <opinions>
    <li>
      <faith MayRequire="author.sistersmod">BEWH_ImperialCreed</faith>
      <opinion>-40</opinion>
    </li>
  </opinions>
</Core40k.DevotionFaithDef>
```

| Field | Meaning |
|---|---|
| `tolerance` | `Exclusive`: a `Consensual` faith's creeds refuse to accrue on a pawn already devoted to a sibling creed. `Shared` / `Syncretic`: no such gate. |
| `budget` | `Shared`: gaining standing in one creed drains its siblings according to the gaining creed's `bleed` list. `Independent`: creeds never interact. |
| `polarity` | `Consensual`: `DevotionUtils.AddStanding` refuses positive gain unless the pawn already holds standing in that creed or holds nothing conflicting — a Sister does not become devout by standing near a chapel. `Unwilling`: standing can rise on anyone. |
| `colonySmoothingPerDay` | How fast colony standing moves toward its target (see [Colony layer](#colony-layer)). |
| `focusToleranceCurveMax` | Caps the tolerance derived from colony focus. |
| `opinions` | Baseline opinion entries toward **other faiths only**. See [Opinions](#opinions--faith-baseline-creed-override). |

## `DevotionCreedDef`

```xml
<Core40k.DevotionCreedDef>
  <defName>BEWH_Khorne</defName>
  <label>Khorne</label>
  <faith>BEWH_RuinousPowers</faith>
  <tiers>
    <li>BEWH_Khorne_Touched</li>
    <li>BEWH_Khorne_Marked</li>
    <li>BEWH_Khorne_Chosen</li>
  </tiers>
  <maxStanding>100</maxStanding>
  <decayPerDay>1</decayPerDay>
  <decayDelayDays>3</decayDelayDays>     <!-- no decay until this long after the last gain -->
  <colonyWeightPerPawn>1</colonyWeightPerPawn>
  <drawColor>(0.8, 0.1, 0.1)</drawColor>
  <iconPath>UI/Devotion/Khorne</iconPath>
  <bleed>
    <li><creed>BEWH_Slaanesh</creed><factor>0.5</factor></li>  <!-- gaining 10 Khorne drains 5 Slaanesh -->
  </bleed>
  <opinions>
    <li><creed>BEWH_Slaanesh</creed><opinion>-25</opinion><opinionPerTargetTier>-5</opinionPerTargetTier></li>
    <li><faith MayRequire="author.sistersmod">BEWH_ImperialCreed</faith><opinion>-30</opinion></li>
  </opinions>
</Core40k.DevotionCreedDef>
```

- `tiers` are sorted by `threshold` at load. The first tier must have a threshold above 0 and
  thresholds must be strictly ascending; both are `ConfigErrors`.
- `bleed` entries must point at creeds of the same faith, and only do anything when the faith's
  `budget` is `Shared`.
- `opinions` entries may target a creed or a faith. See
  [Opinions](#opinions--faith-baseline-creed-override).

Decay runs for player pawns only (colonists on any map plus player caravans), on a 2500-tick cadence
from `GameComponent_Devotion`. Non-player pawns never decay.

## `DevotionTierDef`

```xml
<Core40k.DevotionTierDef>
  <defName>BEWH_Khorne_Marked</defName>
  <label>Marked of Khorne</label>
  <threshold>40</threshold>
  <reversible>false</reversible>           <!-- default true -->
  <decayPerDayOverride>2</decayPerDayOverride> <!-- -1 (default) = use the creed's decayPerDay -->

  <grantHediffs>
    <li><hediffDef>BEWH_MarkOfKhorne</hediffDef><initialSeverity>1</initialSeverity></li>
  </grantHediffs>
  <statOffsets><MeleeHitChance>0.05</MeleeHitChance></statOffsets>
  <statFactors><MoveSpeed>1.05</MoveSpeed></statFactors>
  <grantAbilities><li>BEWH_Ability_BloodFrenzy</li></grantAbilities>
  <grantVFEAbilities />                   <!-- VEF.Abilities.AbilityDef -->
  <grantTraits><li><traitDef>Bloodlust</traitDef><degree>0</degree></li></grantTraits>
  <memoriesOnReach><li>BEWH_Memory_MarkedByKhorne</li></memoriesOnReach>
  <extraEffects>
    <li Class="MyMod.MutateLimbEffect" />  <!-- Core40k.DevotionTierEffect subclass -->
  </extraEffects>

  <letterOnReach>PositiveEvent</letterOnReach>
  <letterLabel>{0} bears the Mark</letterLabel>              <!-- {0} pawn, {1} tier, {2} creed -->
  <letterText>{0} has been marked by {2}.</letterText>
</Core40k.DevotionTierDef>
```

Payloads are cumulative: a pawn at tier 2 has the payloads of tiers 0, 1 and 2 applied, and stat
offsets/factors of every applied tier are summed/multiplied into `CompRankInfo.GetStatOffset/Factor`
alongside rank bonuses (reported under their own "Devotion" heading in stat explanations).

### Irreversible tiers

`reversible = false` does not stop standing from falling; it sets a **floor**. The pawn's standing can
never drop below the threshold of the highest irreversible tier they have reached, so Marked → Chosen
is one-way while Touched → Marked can still be lost to decay or purged. `CompRankInfo.TryPurge(creed,
out reason)` removes a creed entirely and fails with a translated reason once the floor is above 0.

### Tier-change hooks

- `memoriesOnReach` — one-off memory thoughts gained on reaching the tier and removed on losing it.
  For a *sustained* mood effect, give the tier a hediff and use a vanilla `ThoughtWorker_Hediff`
  thought on it; no framework code needed.
- `extraEffects` — `Core40k.DevotionTierEffect` subclasses with `Apply(pawn, creed, tier)`,
  `Remove(pawn, creed, tier)` and an optional `ExplanationFor(creed, tier)`, whose text is added
  below the tier's `letterOnReach` letter (1.7). `Remove` also runs from
  `ClearAllDevotion` and from load reconciliation, so it must be safe on a tier that was never applied.
- `DevotionUtils.TierChanged` — a static `event Action<Pawn, DevotionCreedDef, int from, int to>`
  raised after the payload diff. Subscribe from a `[StaticConstructorOnStartup]` class. Not raised
  during load reconciliation.

## Opinions — faith baseline, creed override

Every opinion entry is **directional and read from the holder's side**: "a pawn whose dominant
faith/creed carries this entry feels `opinion` toward a pawn whose dominant faith/creed matches the
target". Nothing is mirrored — if both sides should dislike each other, both defs declare it, each in
its own mod, each with `MayRequire` on the target.

```xml
<li>
  <faith>BEWH_ImperialCreed</faith>   <!-- exactly one of faith / creed -->
  <opinion>-40</opinion>
  <opinionPerHolderTier>-2</opinionPerHolderTier>   <!-- × (holder's tier index + 1) -->
  <opinionPerTargetTier>-5</opinionPerTargetTier>   <!-- × (target's tier index + 1) -->
  <thought>BEWH_Thought_HatesTheImperium</thought>  <!-- optional, defaults to BEWH_DevotionOpinion -->
  <label>despises {OTHERPAWN}'s false god</label>    <!-- optional, overrides the thought's stage label -->
</li>
```

Resolution is **most specific wins**, in this order, for holder creed `Cp` / faith `Fp` and target
creed `Co` / faith `Fo`:

1. an entry on `Cp.opinions` with `creed == Co`
2. an entry on `Cp.opinions` with `faith == Fo`
3. an entry on `Fp.opinions` with `faith == Fo`
4. nothing — no thought

Faith-level entries can only target a faith (a `ConfigErrors` line otherwise). So "Ruinous Powers
pawns are at −40 toward the Imperial Creed, but a Khorne pawn specifically is only −30" is one entry
on the faith and one on Khorne. Same-faith rivalries (Khorne → Slaanesh) are rule-1 entries on the
creed.

The final value is `opinion + opinionPerHolderTier × (holderTier+1) + opinionPerTargetTier ×
(targetTier+1)`. When both creeds belong to the **same faith** it is then multiplied by
`1 − colony tolerance` (see [Colony layer](#colony-layer)); cross-faith opinions are never softened by tolerance.

### How the thought works

The framework ships one `ThoughtDef`, `BEWH_DevotionOpinion` (`Core40k.ThoughtWorker_DevotionOpinion`
+ `Core40k.Thought_DevotionOpinion`, one stage, label "rival faith"). The value is not baked into
stages — `Thought_DevotionOpinion.OpinionOffset()` returns the resolved number directly. To give a
particular pair its own text, point the entry's `thought` at your own `ThoughtDef` using the same
`workerClass` and `thoughtClass`; the worker only activates for entries that name it, so a pair of
pawns never carries two devotion thoughts. This is the only def instance the framework ships for the
system; with no creeds loaded its worker is a single static bool test per social pair.

## Colony layer

`GameComponent_Devotion` keeps, per save:

- **Colony standing** per creed — the sum over player pawns of `standingPct × colonyWeightPerPawn`,
  smoothed toward its target at `faith.colonySmoothingPerDay`, so one death does not swing every
  opinion in the colony at once.
- **Faith summary** — `FaithSummary(faith)` returns `(total, focus)`: `total` is how devout the colony
  is overall, `focus` is `highest creed / total` (1 = mono-creed, → 0 = evenly spread).
  `ToleranceFor(faith) = clamp01((1 − focus) × focusToleranceCurveMax)`; a syncretic colony softens
  same-faith rivalries, a mono-creed one does not.
- **Consequence tracks** — see [`ConsequenceTrackDef`](#consequencetrackdef).
- **Records** — `DevotionRecord` snapshots (pawn name, creed defName + label, tier, tick, outcome)
  that deliberately hold no pawn or def references, so they survive the pawn being discarded and the
  content mod being removed. `AddRecord` / `Records` are public for content to use (capstone
  outcomes, martyrdoms).
- `PawnsOfCreed(creed)` — a rebuildable index of player pawns per creed, never scribed.

## `ConsequenceTrackDef`

```xml
<Core40k.ConsequenceTrackDef>
  <defName>BEWH_WarpAttention</defName>
  <label>warp attention</label>
  <faith>BEWH_RuinousPowers</faith>
  <max>100</max>
  <gainPerColonyStandingPerDay>0.5</gainPerColonyStandingPerDay>  <!-- × the faith's colony total -->
  <decayPerDay>0.1</decayPerDay>
  <thresholds>
    <li>
      <at>25</at>
      <description>Whispers on the edge of hearing.</description>  <!-- description-only threshold -->
    </li>
    <li>
      <at>60</at>
      <mtbDays>12</mtbDays>
      <incidents><li>BEWH_Incident_DaemonIncursion</li><li>BEWH_Incident_WarpStorm</li></incidents>
    </li>
  </thresholds>
</Core40k.ConsequenceTrackDef>
```

On the same 2500-tick pass, each track gains `gainPerColonyStandingPerDay × faith total` and loses
`decayPerDay`, scaled to the interval. The highest threshold whose `at` is at or below the current
level is active; if it has incidents and an `mtbDays`, `Rand.MTBEventOccurs` is rolled and one incident
whose worker `CanFireNow` on a player home map is executed with default storyteller parms. A faith may
have several tracks and another mod can add one without patching the faith.

## Pawnkind devotion

`DefModExtension_PawnKindDevotion` grants standing on generation, hooked on the same
`PawnGenerator.GeneratePawn` postfix as `DefModExtension_PawnKindRanks`:

```xml
<modExtensions>
  <li Class="Core40k.DefModExtension_PawnKindDevotion">
    <devotions>
      <li>
        <creed>BEWH_Khorne</creed>
        <tierRange>1~2</tierRange>      <!-- "Marked to Chosen", thresholds looked up from the creed -->
        <chance>0.8</chance>
      </li>
      <li>
        <creed>BEWH_Slaanesh</creed>
        <standingRange>5~15</standingRange>  <!-- used when tierRange is unset -->
      </li>
    </devotions>
  </li>
</modExtensions>
```

Standing is written directly (bypassing the `Consensual` gate), silently (no tier letters), and
stamps the last-gain tick, so `decayDelayDays` applies from recruitment. Only player-faction pawns count toward colony standing, so
a Chosen champion in a raid changes nothing until they join.

## Code API

From content code, go through `DevotionUtils` so nothing needs a null check:

```csharp
DevotionUtils.AddStanding(pawn, MyDefOf.BEWH_Khorne, 5f);   // respects polarity; returns new value
DevotionUtils.GetStanding(pawn, creed);
DevotionUtils.TierIndexOf(pawn, creed);                       // -1 below the first tier
DevotionUtils.DominantCreedOf(pawn);
DevotionUtils.OpinionBetween(holder, target, out _, out _);   // the resolved DevotionOpinion entry
DevotionUtils.OpinionValue(holder, target);                   // the final number
DevotionUtils.TierChanged += (pawn, creed, from, to) => { ... };
```

`DevotionUtils.AnyCreedsLoaded` is computed once and short-circuits every entry point when no content
mod has added a creed.

On the comp (`Core40kPawnData.Of(pawn)` is a cached `GetComp<CompRankInfo>` — use it instead of
`GetComp` everywhere except pawn-generation patches, which run before comps exist):
`HasAnyDevotion`, `ActiveCreeds`, `DominantCreed`, `DominantFaith`, `GetStanding`, `GetStandingPct`,
`AddStanding`, `SetStanding`, `TierIndexOf`, `TierOf`, `HighestTierReached`, `TryPurge`,
`ClearAllDevotion` (debug).

## Save compatibility and removing content

- Devotion is a `Scribe_Deep` sub-store under `devotion` on `CompRankInfo`; saves made before it
  existed load with no devotion and need no migration.
- Removing a content mod: missing creeds are dropped from every dictionary silently (the framework
  uses the `logNullErrors: false` scribe overload), records keep their name strings, `MayRequire`d
  opinion and bleed targets stay null and are skipped. Applied hediffs from the removed mod's tiers
  vanish with their defs.
- Changing a tier's threshold between versions is safe: on load the applied tier is reconciled
  against saved standing, payloads are applied or removed to match, with no letters and no
  `TierChanged` event. Saved standing is first clamped up to the irreversible floor.

## Not yet in the framework

- Work-tag disabling per tier
- Shrine and reliquary buildings that emit standing (`CompDevotionSource`)
- A capstone ritual outcome worker
- A devotion inspect tab

None of these block content from defining faiths, creeds, tiers, bleed, opinions and consequence
tracks.
