# Apparel Set Bonuses

An `ApparelSetDef` names a group of specific apparel. A pawn wearing enough pieces of it at once
gets tiered rewards: stat offsets and factors, hediffs, and abilities (vanilla and VEF). Wear two
pieces of a Terminator suit and get a little sharp armour; wear all three and move faster and gain
a linked-systems hediff. Take a piece off and the bonus goes away.

It's the apparel version of [gene variant set bonuses](Gene-Customization#genevariantsetdef--set-bonuses),
and the tiers use the same class (`SetBonusTier`), so the fields are identical.

The framework ships no sets. When no content mod defines one, the system does nothing at all.

## Defining a set

```xml
<Core40k.ApparelSetDef>
  <defName>BEWH_ApparelSet_Terminator</defName>
  <label>tactical dreadnought armour</label>
  <description>Each plate is made to lock into the next. Worn together, the suit's systems work as one.</description>
  <pieces>
    <li>BEWH_TerminatorArmour</li>
    <li>BEWH_TerminatorPauldrons</li>
    <li>BEWH_TerminatorHelmet</li>
  </pieces>
  <tiers>
    <li>
      <requiredCount>2</requiredCount>
      <statOffsets>
        <ArmorRating_Sharp>0.05</ArmorRating_Sharp>
      </statOffsets>
    </li>
    <li>
      <requiredCount>3</requiredCount>
      <label>full suit</label>
      <statFactors>
        <MoveSpeed>1.1</MoveSpeed>
      </statFactors>
      <givesHediffs>
        <li>BEWH_Hediff_TerminatorLinkedSystems</li>
      </givesHediffs>
    </li>
  </tiers>
</Core40k.ApparelSetDef>
```

## Fields

`ApparelSetDef`:

| Field | Default | Meaning |
|---|---|---|
| `label` | — | Used mid-sentence in the tier message ("Brother Castor has gained the *tactical dreadnought armour* set bonus") and capitalised on info cards, so write it lower case |
| `description` | — | Shown at the top of the set's info card entry |
| `pieces` | — | The apparel `ThingDef`s in the set. Specific defs only: one set per armour mark |
| `tiers` | — | The rewards, see below. Leave it out for one tier that needs every piece (and grants nothing until you add rewards) |
| `cumulativeTiers` | `true` | `true`: every tier reached applies (at 3 pieces, the 2-piece and 3-piece tiers both apply). `false`: only the highest tier reached applies |
| `sortOrder` | `0` | Order of sets on info cards when a piece or pawn has several |

Each tier (`SetBonusTier`):

| Field | Meaning |
|---|---|
| `requiredCount` | Pieces needed for this tier. At least 1 and at most the number of pieces |
| `label` | Optional name ("full suit"). Without it the tier is shown as "N pieces" |
| `statOffsets` / `statFactors` | Applied to the wearer while the tier is active |
| `givesHediffs` | Hediffs added while active and removed when it ends |
| `givesAbilities` | Vanilla `AbilityDef`s, same |
| `givesVFEAbilities` | VEF `AbilityDef`s, same |

Tiers are sorted by `requiredCount` at load, so the XML order doesn't matter.

## Which pawns get set bonuses

Set bonuses are tracked by `CompRankInfo`, the comp that also holds [ranks](Rank-System) and
[devotion](Devotion-System). The framework already adds it to `Human` and to every Humanoid Alien
Races race. Any other pawn `ThingDef` needs `Core40k.CompProperties_RankInfo` in its comps, as on
the [Rank System](Rank-System#adding-the-comp) page.

## How pieces are counted

- A piece counts while it is worn. Each def counts once.
- A piece can belong to several sets. Each set is counted on its own.
- Only apparel. Weapons can't be set pieces.
- The count is redone whenever the pawn's worn apparel changes (putting on, taking off, stripping,
  dropping, a piece wearing out and being destroyed, pawn generation) and when a pawn spawns.

## Stats

Tier stats go through `CompRankInfo`'s stat offsets and factors, like ranks and devotion. On a
stat's explanation they appear under their own heading:

```
Apparel sets:
    Tactical dreadnought armour (2 pieces): +5%
    Tactical dreadnought armour (full suit): x110%
```

They're cached separately from ranks and devotion, so changing armour doesn't recompute those.
Stats used by any tier are registered with vanilla as mutable stats, so they're never treated as
fixed values.

## Granted hediffs and abilities

Whenever the worn apparel changes, and once when a pawn spawns (including after loading a save),
the framework works out what the pawn's active tiers should grant and brings the pawn in line:

- Anything a tier should grant and the pawn lacks is added.
- Anything that **some** apparel set can grant, but no active tier of this pawn does, is removed.

Because this is worked out from what's worn rather than remembered, it corrects itself: if a mod
update changes a tier's rewards, pawns pick up the new rewards next time they spawn.

The catch: the removal step doesn't know where a hediff or ability came from. If a def that an
apparel set grants is also granted by a trait, a surgery, a gene variant, a decoration or anything
else, taking off the armour removes it anyway. **Give set bonuses their own hediff and ability
defs.** At startup the framework logs a warning for any def that an apparel set shares with a
`GeneVariantDef`, a `GeneVariantSetDef` tier or a `DecorationDef`.

Nothing is added to dead pawns, so a corpse in full armour doesn't gain anything.

## Messages

When a player pawn gains a tier, a positive message names the pawn, the set and the tier (the
highest tier gained in that set, if several are reached at once). Nothing is announced on load, on
spawn or when a pawn is generated wearing the set, and losing a tier is silent.

## Info cards

- **On a piece**: a "Set: …" entry in the Apparel section for each set the piece belongs to. The
  value is the worn count (`2/3`) when you're looking at a worn piece, otherwise the number of
  pieces. Its tooltip has the set's description, the piece list (worn pieces ticked), and every
  tier with its rewards, active ones marked. The entry links to every piece.
- **On a pawn**: the same entry, in the Basics section, for each set with at least one active tier.

## Debugging

`ConfigErrors` at load: the set has no pieces, a null piece, a piece that isn't apparel, the same
piece twice, or a tier whose `requiredCount` is below 1 or above the number of pieces.

## Save compatibility

Nothing is saved; the active sets are rebuilt from what each pawn wears. Adding sets to an existing
save is safe: pawns already wearing a full set get their bonus when the save loads. If a content
mod's sets are removed, the framework stops managing their hediffs and abilities; normally the
mod's hediff and ability defs are gone too and RimWorld drops them on load.

## Code reference

| Type | Role |
|---|---|
| `ApparelSetDef` | The set |
| `SetBonusTier` | One tier. Shared with `GeneVariantSetDef`, whose `GeneSetTier` is an empty subclass |
| `ApparelSetIndex` | Startup lookups: which sets a piece belongs to, and every hediff/ability any set can grant |
| `ApparelSetState` | A pawn's active sets and tiers, stats, and grant reconciliation. Held by `CompRankInfo` (`ApparelSets`, or `ApparelSetsIfAny`, which is null when the pawn wears no set piece) |
| `HarmonyPatch_ApparelSetGearChanged` | Postfix on `Pawn_ApparelTracker.Notify_ApparelChanged` |
| `HarmonyPatch_ApparelSetDisplayStats` | Postfix on `ThingDef.SpecialDisplayStats` for the info card entries |

Translation keys are under `BEWH.Framework.ApparelSet.*`, plus `BEWH.Framework.StatReport.ApparelSet`
for the stat explanation heading. Tier text reuses the gene customization keys
(`BEWH.Framework.GeneCustomization.TierPieces`, `TierRequires`, `SetMembers`, `GrantsLine`).
