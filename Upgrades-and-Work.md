# Upgrades and Work

Fitting something at a styling station is a job, not a menu click. This page covers the mechanics
layered on top of [decorations](Decorations): what makes a decoration an **upgrade**, **internal
upgrades** that change what an item does without changing how it looks, the one-off **cost** of
unlocking one on a specific item, and the **work** a pawn does before any of it takes effect.

All of it applies to the [Customization Framework](Customization-Framework) as a whole, not just
decorations — recolouring an item and swapping its base texture are charged work too.

## What counts as an upgrade

A decoration is an **upgrade** if it does anything beyond looking nice. Upgrades get their own tab
(`BEWH_ArmorUpgrades` / `BEWH_WeaponUpgrades`) next to the Decoration tab; everything else stays on
the Decoration tab. The split is automatic:

| Condition | Where it goes |
|---|---|
| `isInternal` is true | Upgrades |
| `statOffsets`, `statFactors`, `pawnStatOffsets` or `pawnStatFactors` is non-empty | Upgrades |
| `givesAbilities`, `givesVFEAbilities` or `givesHediffs` is non-empty | Upgrades |
| `customEffectDescriptions` is non-empty | Upgrades |
| (weapons) grants or suppresses `tools`/`verbs`, or has a `verbModifier` | Upgrades |
| none of the above | Decoration |

Override it per def when the automatic answer is wrong:

```xml
<isUpgrade>false</isUpgrade>   <!-- force onto the Decoration tab -->
<isUpgrade>true</isUpgrade>    <!-- force onto the Upgrades tab -->
```

Note that **`cost` alone does not make something an upgrade** — a purely cosmetic gold-trimmed badge
is allowed to cost gold and still live on the Decoration tab.

The tab only appears on items that actually have upgrades applying to them, and nothing needs to be
declared per `ThingDef` — see
[Opting an item into the dialog](Customization-Framework#opting-an-item-into-the-dialog).

## Internal upgrades

An **internal upgrade** changes what an item does without changing how it looks — a reinforced frame,
a targeting matrix, a refined barrel. Set `isInternal` and give it no `drawnTextureIconPath`:

```xml
<Core40k.ExtraDecorationDef>
  <defName>BEWH_Upgrade_ReinforcedFrame</defName>
  <label>reinforced frame</label>
  <iconPath>UI/Decoration/ReinforcedFrame_Icon</iconPath>   <!-- grid icon, still needed -->
  <isInternal>true</isInternal>
  <slotCost>1</slotCost>
  <appliesTo><li>BEWH_Apparel_PowerArmor</li></appliesTo>

  <statOffsets>
    <ArmorRating_Sharp>0.15</ArmorRating_Sharp>
  </statOffsets>
  <statFactors>
    <MoveSpeed>0.95</MoveSpeed>
  </statFactors>

  <cost><Plasteel>40</Plasteel></cost>
  <workAmount>400</workAmount>
</Core40k.ExtraDecorationDef>
```

They live in the **same Upgrades tab** as decorative upgrades, drawn last under their own **Internal**
header. Nothing is rendered for them on the pawn or the weapon, and the colour, mask, flip and
advanced-placement controls are hidden — `colourable` and `flipable` are forced off, and setting
`drawnTextureIconPath` on one is a config error.

Internal-ness is a flag rather than its own def type on purpose: it is orthogonal to armour vs weapon,
so a `WeaponDecorationDef` can be internal and still use `verbModifier`, `tools` and `verbs`.

### Slots

Internal upgrades take up **slots**, and capacity is the `BEWH_InternalUpgradeSlots` stat on the
ThingDef. It defaults to `0`, so an item takes no internal upgrades until it says otherwise:

```xml
<ThingDef ParentName="ApparelMakeableBase">
  <defName>BEWH_Apparel_PowerArmor</defName>
  <statBases>
    <BEWH_InternalUpgradeSlots>3</BEWH_InternalUpgradeSlots>
  </statBases>
</ThingDef>
```

Each upgrade costs `slotCost` slots (default `1`). The Internal header shows `(2/3 slots)`, and
anything that would not fit is greyed out with a tooltip saying so. Something already fitted is
always clickable, so it can be taken back out to make room.

Because capacity is a stat, an upgrade can **grant more slots** by carrying a `statOffset` for it —
a chassis expansion that makes room for two more. The item's info card shows the resulting total.

### Hediffs

`givesHediffs` puts hediffs on whoever wears or holds the item, alongside `givesAbilities`:

```xml
<givesHediffs>
  <li>BEWH_Hediff_StabiliserRig</li>
</givesHediffs>
```

Abilities and hediffs from decorations are tied to the item being **worn**, not merely to the
decoration being attached: they are granted when the item is equipped and taken back when it is
unequipped. (Before this, abilities were handed out on attach and never removed on unequip, so they
leaked onto the pawn permanently.)

Everything a decoration grants (vanilla abilities, VFE abilities, then hediffs) is listed under
"Grants" in its tooltip and in the item's fitted report. On the decoration's info card it is one
"Grants" entry under the equipped stats; hovering it shows each one with its own description, and
each links to its own info card. Use [custom effect text](#custom-effect-text) when a hediff or
ability's own description doesn't explain what it actually does.

### Custom effect text

When an upgrade's effect lives in code rather than in stats, abilities or hediffs (a content mod
checking whether a psychic hood is fitted, say), describe it with `customEffectDescriptions`:

```xml
<customEffectDescriptions>
  <li>Protects the wearer from Perils of the Warp</li>
</customEffectDescriptions>
```

Each line is shown under "Other effects" in the decoration's tooltip, on its info card and in the
item's fitted decorations/upgrades report. The text is display only; it does nothing on its own. It
works on any decoration, internal or visual, and can be translated through DefInjected.

## Cost and per-item unlocks

Any decoration can declare a `cost`, written exactly like `ThingDef.costList`:

```xml
<Core40k.ExtraDecorationDef>
  <defName>BEWH_Upgrade_AuxiliaryGrav</defName>
  <label>auxiliary grav-chute</label>
  <!-- ...graphics... -->
  <statOffsets>
    <MoveSpeed>0.4</MoveSpeed>          <!-- makes it an upgrade automatically -->
  </statOffsets>

  <cost>
    <Steel>30</Steel>
    <ComponentIndustrial>2</ComponentIndustrial>
  </cost>
  <workAmount>240</workAmount>
  <removalWorkFactor>0.5</removalWorkFactor>
</Core40k.ExtraDecorationDef>
```

The cost is charged **once per individual item**, not once per decoration def and not once per
colony. Paying it permanently unlocks that decoration on *that specific armour piece or weapon*:
afterwards it can be taken off and refitted as often as the player likes, for free. **Nothing is
ever refunded** on removal.

Materials come out of **colony storage only** — stacks in a stockpile or other valid storage that the
pawn can reach and that aren't forbidden. A stack lying loose on the ground outside storage is
ignored, the same way a bill at a workbench ignores it. The pawn fetches what it needs before
starting work; see [Work](#work) below.

Because the unlock lives on the item's comp instance, two identical suits of power armour track
their unlocks separately, and an unlock travels with the item when it is traded, stored, or handed to
another pawn.

Decorations that arrive *with* an item are unlocked outright and never billed — those from
`CompProperties_Decorative.decorations`, and anything applied by
[`DefModExtension_PawnKindCustomization`](Customization-Framework#applying-default-looks-per-pawnkindfaction)
during pawn generation.

In the picker, a decoration you haven't paid for yet on this item is tinted gold with a tooltip
saying so; one you can't currently afford is greyed out and unclickable, the same treatment as a
decoration whose rank/gene/research requirement isn't met.

**Presets queue purchases.** Loading a [preset](Decorations#presets) containing upgrades you haven't
bought on that item adds them like anything else, and the whole bill is confirmed on Accept — so
dropping a preset onto a fresh piece is a legitimate way to buy a full loadout in one go.

### What the item's info card shows

An item's info card lists what is actually fitted, not just the summed numbers it produces:
**Decorations fitted** and **Upgrades fitted** entries name each piece, marking internal ones, and
spell out their stat offsets, factors and hediffs in the hover report. Items with internal slots also
get an **Internal slots** line showing used versus total.

### Save compatibility

Anything already fitted when a save is loaded is unlocked automatically. An existing colony never
opens to find the armour it is already wearing marked as locked and unpaid.

## Work

Pressing **Accept** prices the change and asks for confirmation. The pawn then:

1. walks to each stack of materials the change needs and picks it up,
2. carries it all back to the station,
3. works off the combined work amount,
4. and only then are the materials spent and the change applied.

Nothing — not the visuals, not the stats, not the abilities, not the resource cost — takes effect
until that work finishes. If the change costs no materials, the fetching step is skipped entirely and
the pawn just works.

| Change | Work |
|---|---|
| Adding a decoration or upgrade | `workAmount` (default `100`) |
| Removing one | `workAmount × removalWorkFactor` (default `0.5`, so `50`) |
| Any colour, mask, colour-preset **or alternate base texture** change | flat `appearanceChangeWorkAmount` (default `200`), **once per item** |
| Anything at all changed | never less than `minimumWorkAmount` (default `50`) |

Everything queued in one sitting is summed, then floored at the minimum. Adding is charged in full
every time, whether or not the decoration was already unlocked — the resources are one-time, the
labour is not.

The appearance charge is per **item**, not per change: recolouring three decorations and swapping two
masks on one cuirass is 200, not 1000. Two apparel items each recoloured is 400.

Work is consumed at the pawn's `GeneralLaborSpeed`.

### What happens if it's interrupted

Materials are only spent when the work completes, so an interrupted refit costs the player nothing.
If the job is cancelled, the pawn is drafted, or the station is destroyed mid-work, the queued change
is dropped and the gear is left exactly as it was. Anything the pawn already picked up stays in its
inventory and gets hauled back to storage by the usual behaviour — nothing is destroyed.

If the materials are gone or already claimed by another job by the time the pawn goes to fetch them,
the job ends with a message and nothing is applied. The bill is checked on Accept, again when the
fetch list is built, and again on completion — and it's all-or-nothing at every step.

## Mod settings

Four settings under **Mod Options → RimDark 40k - Framework → Customization** (see
[Mod Settings](Mod-Settings)):

| Setting | Field | Default |
|---|---|---|
| Fitting decorations and upgrades takes work | `decorationWorkEnabled` | `true` |
| Fitting decorations and upgrades cost materials | `decorationCostEnabled` | `true` |
| Work for a colour or texture change | `appearanceChangeWorkAmount` | `200` |
| Minimum work for any change | `minimumWorkAmount` | `50` |

The two switches are **independent**:

| Work | Cost | Result |
|---|---|---|
| on | on | Pay at the station when the work finishes. The normal case. |
| on | off | The pawn still works; nothing is charged. |
| off | on | The bill is confirmed and paid on Accept; changes apply immediately. |
| off | off | Accept applies everything at once, as if none of this existed. |

Anything fitted while cost is switched off stays permanently unlocked on that item, so turning the
setting back on will not retroactively re-lock it and charge you again.

With work switched off there is no job for the pawn to run, so materials are deducted from storage
directly on Accept rather than being fetched.

## Fields reference

Added to `DecorationDef`, so available on both `ExtraDecorationDef` (armor) and
`WeaponDecorationDef`:

| Field | Type | Default | Meaning |
|---|---|---|---|
| `cost` | `List<ThingDefCountClass>` | empty | One-off materials to unlock this on an individual item. `<Steel>30</Steel>` shorthand or the long `<li><thingDef>…</thingDef><count>…</count></li>` form. |
| `workAmount` | `float` | `100` | Work to fit it. Charged on every add, unlocked or not. |
| `removalWorkFactor` | `float` | `0.5` | Removal work as a fraction of `workAmount`. |
| `isUpgrade` | `bool?` | `null` | `null` auto-detects; set explicitly to force a tab. |
| `isInternal` | `bool` | `false` | Changes what the item does without changing how it looks. Nothing is drawn; takes internal slots. |
| `slotCost` | `int` | `1` | Internal slots this fills. Only read when `isInternal`. |
| `givesHediffs` | `List<HediffDef>` | empty | Hediffs on the wearer/holder while the item is equipped. |
| `customEffectDescriptions` | `List<string>` | empty | Display-only lines describing effects implemented elsewhere. Shown under "Other effects". |

And on the ThingDef:

| Stat | Default | Meaning |
|---|---|---|
| `BEWH_InternalUpgradeSlots` | `0` | How many internal upgrade slots the item has. Upgrades can offset it. |

`ConfigErrors` rejects a negative `workAmount` or `removalWorkFactor`, and cost entries with no
`thingDef` or a count of zero or less.
