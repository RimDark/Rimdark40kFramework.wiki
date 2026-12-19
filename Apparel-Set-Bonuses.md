# Apparel Set Bonuses

An `ApparelSetDef` names a group of specific apparel, and optionally weapons and decorations. A pawn
wearing, wielding and having fitted enough pieces of it at once gets tiered rewards: stat offsets
and factors, hediffs, and abilities (vanilla and VEF). Wear two pieces of a Terminator suit and get
a little sharp armour; wear all three and move faster and gain a linked-systems hediff. Take a
piece off and the bonus goes away.

It's the apparel version of [gene variant set bonuses](Gene-Customization#genevariantsetdef--set-bonuses).
Apparel set tiers (`ApparelSetTier`) have every gene set tier field plus a few weapon-related ones.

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

### With a weapon and a decoration

Weapons and decorations count as pieces too. Here fatigues, powerpack webbing fitted to any worn
apparel, and an equipped hellgun make three pieces. The tier only switches on while the hellgun is
equipped, and the extra burst only applies to the hellgun.

```xml
<Core40k.ApparelSetDef>
  <defName>BEWH_ApparelSet_GuardHotShotKit</defName>
  <label>hot-shot kit</label>
  <pieces>
    <li>BEWH_GuardFatigues</li>
  </pieces>
  <decorations>
    <li>BEWH_GuardPowerpackWebbing</li>
  </decorations>
  <weaponPieces>
    <li>
      <label>hellgun</label>
      <weaponTags>
        <li>BEWH_MilitarumHellgun</li>
      </weaponTags>
    </li>
  </weaponPieces>
  <tiers>
    <li>
      <requiredCount>3</requiredCount>
      <label>hot-shot power feed</label>
      <requiresWeapon>true</requiresWeapon>
      <statFactors>
        <RangedCooldownFactor>0.8</RangedCooldownFactor>
      </statFactors>
      <verbModifier>
        <additionalBurstShotCount>2</additionalBurstShotCount>
      </verbModifier>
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
| `weaponPieces` | — | Weapon slots, see below. Each counts as one piece while the pawn has a matching weapon equipped |
| `decorations` | — | `DecorationDef`s that each count as one piece while fitted to anything the pawn wears or has equipped |
| `tiers` | — | The rewards, see below. Leave it out for one tier that needs every piece (and grants nothing until you add rewards) |
| `cumulativeTiers` | `true` | `true`: every tier reached applies (at 3 pieces, the 2-piece and 3-piece tiers both apply). `false`: only the highest tier reached applies |
| `sortOrder` | `0` | Order of sets on info cards when a piece or pawn has several |

Each weapon piece (`SetWeaponPiece`):

| Field | Meaning |
|---|---|
| `label` | Name shown in the set's member list. Defaults to the first weapon's label |
| `weapons` | Specific weapon `ThingDef`s that match |
| `weaponTags` | Any weapon whose `weaponTags` contains one of these matches. Resolved at startup, so weapons from other mods are picked up without listing them |

Each tier (`ApparelSetTier`):

| Field | Meaning |
|---|---|
| `requiredCount` | Pieces needed for this tier. At least 1 and at most the number of pieces |
| `label` | Optional name ("full suit"). Without it the tier is shown as "N pieces" |
| `statOffsets` / `statFactors` | Applied to the wearer while the tier is active |
| `givesHediffs` | Hediffs added while active and removed when it ends |
| `givesAbilities` | Vanilla `AbilityDef`s, same |
| `givesVFEAbilities` | VEF `AbilityDef`s, same |
| `requiresWeapon` | Only active while a weapon piece of the set is equipped, even if the count is reached without it. Needs `weaponPieces` |
| `requiredDecorations` | Decorations that must all be fitted for the tier to be active. Each must also be listed in the set's `decorations` |
| `verbModifier` | `additionalBurstShotCount`, `additionalRange`, `additionalWarmupTime` (seconds). Applies only to the set's own weapons. Needs `weaponPieces` |

Tiers are sorted by `requiredCount` at load, so the XML order doesn't matter.

## Which pawns get set bonuses

Set bonuses are tracked by `CompRankInfo`, the comp that also holds [ranks](Rank-System) and
[devotion](Devotion-System). The framework already adds it to `Human` and to every Humanoid Alien
Races race. Any other pawn `ThingDef` needs `Core40k.CompProperties_RankInfo` in its comps, as on
the [Rank System](Rank-System#adding-the-comp) page.

## How pieces are counted

- An apparel piece counts while it is worn. Each def counts once.
- A weapon piece counts while any matching weapon is equipped (primary, or a Dual Wield off-hand).
  Weapons carried in the inventory don't count. Each weapon piece counts once.
- A decoration counts while it is fitted to any worn apparel or equipped weapon. Pending changes
  that are waiting for work at a station don't count until the work is done.
- A piece can belong to several sets. Each set is counted on its own.
- The count is redone whenever the pawn's worn apparel changes (putting on, taking off, stripping,
  dropping, a piece wearing out and being destroyed, pawn generation), when a set weapon or a
  weapon carrying a set decoration is equipped or unequipped, when a decoration change is
  committed or force-added/removed, and when a pawn spawns.

## Weapon bonuses

There are two ways for a tier to affect weapons:

- **Pawn stats** in `statOffsets`/`statFactors`. The useful ones are `RangedCooldownFactor`
  (multiplies the cooldown between bursts), `AimingDelayFactor` (aiming time),
  `ShootingAccuracyPawn` and `MeleeCooldownFactor`. These are stats of the pawn, so they apply to
  whatever weapon the pawn uses. Use `requiresWeapon` to keep them tied to the kit.
- **`verbModifier`**: flat changes to burst shots, range and warmup that only apply to verbs of
  the set's own weapons. They stack with ammo modes, weapon decorations and artifact traits. Burst
  never goes below 1, and range and warmup never below 0. These don't show on the weapon's vanilla
  Range/Burst lines; they are listed in the set's info card entry.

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
- **On a weapon**: the same entry, in the Weapon section, for each set the weapon belongs to.
- **On a pawn**: the same entry, in the Basics section, for each set with at least one active tier.
- **Decoration tooltip**: a set decoration's tooltip in the customization tabs ends with "Part of
  set: …".

## Debugging

`ConfigErrors` at load:

- the set has no pieces, weapon pieces or decorations;
- a null piece, a piece that isn't apparel, or the same piece twice;
- a weapon piece with neither `weapons` nor `weaponTags`, or a listed weapon that isn't a weapon;
- a null or duplicate decoration;
- a tier whose `requiredCount` is below 1 or above the total number of pieces;
- `requiresWeapon` or `verbModifier` on a set without weapon pieces;
- a `requiredDecorations` entry not listed in `decorations`.

A weapon piece whose weapons and tags match nothing loaded logs a warning at startup, since the mod
with those weapons may simply not be active.

## Save compatibility

Nothing is saved; the active sets are rebuilt from what each pawn wears and has equipped. Adding
sets to an existing save is safe: pawns already wearing a full set get their bonus when the save
loads. If a content mod's sets are removed, the framework stops managing their hediffs and
abilities; normally the mod's hediff and ability defs are gone too and RimWorld drops them on load.

## Code reference

| Type | Role |
|---|---|
| `ApparelSetDef` | The set |
| `SetBonusTier` | Shared tier fields. `GeneVariantSetDef` uses the empty subclass `GeneSetTier` |
| `ApparelSetTier` | Apparel set tier: adds `requiresWeapon`, `requiredDecorations`, `verbModifier` |
| `SetWeaponPiece` | One weapon slot of a set |
| `ApparelSetIndex` | Startup lookups: which sets an apparel piece, weapon or decoration belongs to, which weapons have verb modifiers, and every hediff/ability any set can grant |
| `ApparelSetVerbUtility` | Applies tier verb modifiers from the Framework's burst/range/warmup postfixes |
| `ApparelSetState` | A pawn's active sets and tiers, stats, and grant reconciliation. Held by `CompRankInfo` (`ApparelSets`, or `ApparelSetsIfAny`, which is null when the pawn wears no set piece) |
| `HarmonyPatch_ApparelSetGearChanged` | Postfix on `Pawn_ApparelTracker.Notify_ApparelChanged` |
| `HarmonyPatch_ApparelSetEquipmentAdded` / `Removed` | Postfixes on `Pawn_EquipmentTracker.Notify_EquipmentAdded` / `Notify_EquipmentRemoved` |
| `HarmonyPatch_ApparelSetDisplayStats` | Postfix on `ThingDef.SpecialDisplayStats` for the info card entries |

Translation keys are under `BEWH.Framework.ApparelSet.*`, plus `BEWH.Framework.StatReport.ApparelSet`
for the stat explanation heading. Tier text reuses the gene customization keys
(`BEWH.Framework.GeneCustomization.TierPieces`, `TierRequires`, `SetMembers`, `GrantsLine`).
