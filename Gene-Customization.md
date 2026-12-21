# Gene Customization

> **🚧 Work in progress / experimental.** This system works but is still being built, and no RimDark
> content mod uses it yet. Def fields, class names and behaviour may still change between updates,
> so expect to revisit your XML if you build on it now.

The gene customization system lets a pawn's genes act as **slots** that the player fills with
**variants** — a different look, a different stat block, or both — from a dedicated dialog, with
**set bonuses** for wearing matching variants together. It is modelled on the daemon-prince
customization of Total War: Warhammer, but nothing in it is tied to any pawn type: a slot is any
`GeneDef` carrying one extension, on any pawn that has the comp.

Requires Biotech (genes). The framework ships no slots, variants or sets of its own — those are
content for a submod.

| Concept | Type | Role |
|---|---|---|
| Slot | `DefModExtension_CustomizableGene` on a `GeneDef` | Marks the gene as customizable, groups it, and can gate the whole slot |
| Variant | `Core40k.GeneVariantDef` | What goes in a slot: graphic, colours, stats, grants, requirements, cost |
| Set | `Core40k.GeneVariantSetDef` | Rewards for having enough of a group of variants applied at once |
| Category | `Core40k.GeneSlotCategoryDef` | Header the slot list is grouped under |
| Per-pawn state | `CompGeneCustomization` (`ThingComp`) | Which variant and colours each slot holds; applies stats and grants |

## Adding the comp

The framework patches `CompProperties_GeneCustomization` onto `Human`
(`Patches/GeneCustomization_Patch.xml`). Any other humanlike race needs the same:

```xml
<Operation Class="PatchOperationAdd">
  <xpath>Defs/ThingDef[defName = "MyRace"]/comps</xpath>
  <value><li Class="Core40k.CompProperties_GeneCustomization"/></value>
</Operation>
```

A player pawn with the comp and at least one active customizable gene gets a **Customize genes**
gizmo that opens `Dialog_GeneCustomization`. The comp is empty until the player picks something,
so adding it to an existing save is safe.

## Marking a gene as a slot

```xml
<GeneDef>
  <defName>BEWH_Gene_Horns</defName>
  <label>daemonic horns</label>
  <!-- ...normal gene fields, including its own renderNodeProperties if it has a graphic... -->
  <modExtensions>
    <li Class="Core40k.DefModExtension_CustomizableGene">
      <category>BEWH_GeneSlot_Head</category>   <!-- GeneSlotCategoryDef; defaults to BEWH_GeneSlot_Undefined ("Other") -->
      <slotLabel>horns</slotLabel>               <!-- shown in the slot list instead of the gene label -->
      <sortOrder>0</sortOrder>                   <!-- within the category -->
      <allowNone>true</allowNone>                <!-- may the player clear the slot back to the bare gene -->

      <!-- optional: lock the whole slot until the pawn qualifies -->
      <mustHaveRank><li>BEWH_Rank_Exalted</li></mustHaveRank>
      <mustHaveGene><li>BEWH_Gene_Wings</li></mustHaveGene>
      <mustHaveTrait><Bloodlust>0</Bloodlust></mustHaveTrait>
      <mustHaveHediff><li>BEWH_Hediff_Marked</li></mustHaveHediff>
      <mustHaveResearch><li>MicroelectronicsBasics</li></mustHaveResearch>
    </li>
  </modExtensions>
</GeneDef>
```

A locked slot is still listed, greyed with a lock and the reason in its tooltip, so the player can
see what they are working towards. The gene does not need a graphic of its own — a variant can add
one to a gene that draws nothing.

The framework ships three categories in `Defs/Customization/GeneSlotCategoryDefs.xml`:
`BEWH_GeneSlot_Head` (0), `BEWH_GeneSlot_Body` (10) and the fallback `BEWH_GeneSlot_Undefined`
(1000). Add your own `Core40k.GeneSlotCategoryDef` with a `sortOrder` (and optional `iconPath`) for
anything else.

## `GeneVariantDef` — a part for a slot

```xml
<Core40k.GeneVariantDef>
  <defName>BEWH_GeneVariant_BrazenHorns</defName>
  <label>brazen horns</label>
  <description>Horns of beaten brass.</description>
  <iconPath>UI/GeneVariants/BrazenHorns</iconPath>
  <sortOrder>0</sortOrder>

  <!-- which slots it fits: any of the three -->
  <appliesTo><li>BEWH_Gene_Horns</li></appliesTo>
  <appliesToCategories><li>BEWH_GeneSlot_Head</li></appliesToCategories>
  <appliesToAll>false</appliesToAll>

  <!-- graphic (omit texPath for a stats-only variant) -->
  <texPath>Things/Pawn/Humanlike/HeadAttachments/BrazenHorns/BrazenHorns</texPath>
  <parentTagDef>Head</parentTagDef>              <!-- Head (default) or Body -->
  <hidesBaseGraphic>true</hidesBaseGraphic>      <!-- suppress the gene's own render nodes while applied -->
  <drawSize>(1.15, 1.15)</drawSize>
  <drawData>
    <defaultData><layer>80</layer></defaultData>
    <dataNorth><layer>10</layer><offset>(0, -0.1, 0)</offset></dataNorth>
  </drawData>
  <!-- also: overrideMeshSize, baseLayer, visibleFacing, useBodyType, workerClass, shaderType -->

  <!-- colour -->
  <colourable>true</colourable>
  <colorAmount>1</colorAmount>                   <!-- 1-3 -->
  <defaultColour>(0.72, 0.55, 0.22)</defaultColour>
  <defaultColourSource>None</defaultColourSource> <!-- None / Skin / Hair: fills any colour left unset -->
  <availablePresets><li>BEWH_Preset_Brass</li></availablePresets>

  <!-- stats -->
  <statMode>Replace</statMode>                   <!-- Add (default) or Replace -->
  <statOffsets><MeleeDamageFactor>0.15</MeleeDamageFactor></statOffsets>
  <statFactors><MoveSpeed>0.95</MoveSpeed></statFactors>

  <!-- grants, held while applied -->
  <givesAbilities><li>Longjump</li></givesAbilities>
  <givesVFEAbilities />
  <givesHediffs><li>BEWH_Hediff_BrassBound</li></givesHediffs>

  <!-- requirements: same five lists as the slot -->
  <mustHaveResearch><li>MicroelectronicsBasics</li></mustHaveResearch>

  <!-- costs, charged once when the variant is applied -->
  <costs>
    <li Class="Core40k.GeneVariantCost_Resources">
      <cost><Steel>25</Steel></cost>
    </li>
  </costs>
</Core40k.GeneVariantDef>
```

### Graphics

Variants draw through framework-owned render nodes (`DynamicPawnRenderNodeSetup_GeneVariants` →
`PawnRenderNode_GeneVariant`), not by editing the gene's own node, so a variant can change texture,
size, layer, offsets, mask and colours freely. With `hidesBaseGraphic` (default `true`) the gene's
own render nodes are filtered out for that pawn while the variant is applied
(`HarmonyPatch_SuppressCustomizedGeneGraphics`); set it `false` to draw on top of the gene's graphic
instead.

- `parentTagDef` picks the mesh and default worker: **Head** uses the hair mesh set and
  `PawnRenderNodeWorker_FlipWhenCrawling`, **Body** the body mesh set and
  `PawnRenderNodeWorker_AttachmentBody`. `drawSize` scales the mesh; `overrideMeshSize` replaces it.
  `workerClass` overrides the worker.
- Textures follow the usual `_north/_east/_south/_west` convention. A colourable variant's mask is
  looked up at **`<texPath>_northm.png`** etc. (1.7), the vanilla naming and the same as
  [decorations](Decorations#textures-and-masks). The older `<texPath>_mask_north.png` still works,
  and is the only one 1.6 reads. A `MaskDef` chosen in the dialog replaces the mask path and shader.
- `shaderType` defaults to `BEWH_CutoutThreeColor`. A variant that should not be tinted at all can
  use vanilla `Cutout`.
- `useBodyType` resolves body-typed texture paths through `BodyTypeUtils`, as decorations do.

### Colour

`colourable` variants get up to `colorAmount` colour boxes, a preset menu and (when any `MaskDef`
applies) a mask menu in the dialog, reusing the decoration system's `Dialog_ColourPicker`,
`DecorationColourPresetDef` and `MaskDef`. A `MaskDef` applies to a variant when its `appliesTo`
lists the variant's `defName` (with `appliesToKind` `ExtraDecoration` or `All`).

Defaults come from `defaultColour` / `defaultColourTwo` / `defaultColourThree`; any of those left
unset falls back to `defaultColourSource` — the pawn's skin colour, hair colour, or white. The
preset menu always offers "Use skin colour", "Use hair colour" and the variant's defaults alongside
`availablePresets`.

### Stats

Stats are applied by `CompGeneCustomization.GetStatOffset` / `GetStatFactor`, which the vanilla
`StatWorker` consults for every comp on the pawn — no Harmony involved.

| `statMode` | Effect |
|---|---|
| `Add` | The variant's offsets and factors stack on top of the gene's own |
| `Replace` | The variant's stats stand in for the gene's: the comp cancels the gene's own `statOffsets`/`statFactors` and applies the variant's instead |

`Replace` cannot cancel a gene's `conditionalStatAffecters` (they depend on pawn state); a variant
in `Replace` mode applied to a gene that has any is reported by `ConfigErrors`. Other `GeneDef`
fields — capacity modifiers, forced traits, disabled work — are not overridable; a variant that needs
one grants a hediff carrying it through `givesHediffs`.

The stat card explains the contribution under **Gene variants**, and the variant's tooltip in the
dialog shows the change relative to what the slot currently holds (or, for the applied variant, the
slot's total). While a variant is applied, the pawn's **gene tab** shows the variant's description
and the slot's net effect in place of the gene's own
(`HarmonyPatch_GeneTabVariantDescription`).

Both list the stats under "Stats" and the granted abilities and hediffs under "Abilities" and
"Hediffs" (1.7), the same layout as the rank tab; set bonus tiers use it too. A `GeneVariantDef`
subclass can add lines by overriding `DescribeEffects(EffectReport report, List<string> statLines)`
(call base). See [Rank System](Rank-System#rank-effects-17) for `EffectReport`.

### Requirements

`mustHaveRank`, `mustHaveGene`, `mustHaveGeneOneAmong` (1.7), `mustHaveTrait` (`TraitData`:
`<TraitDef>degree</TraitDef>`), `mustHaveHediff` and `mustHaveResearch` on both the slot extension and
the variant become the shared [requirement classes](Requirements) at load time, the same ones
decorations and ranks use. A `<requirements>` list (1.7) on either takes any other requirement class.
A locked variant stays visible in the grid with a lock icon, and its tooltip lists every requirement,
white when met and red when not.

A variant whose requirements later lapse (a rank lost, a gene removed) is **stripped**, the way
decorations are stripped from armour on equip: on dialog open, when the pawn spawns after a load,
and by the periodic sweep. A choice for a gene the pawn no longer carries is kept inert and
restored if the gene comes back.

### Costs

`costs` is a list of `GeneVariantCost` entries, checked and paid when the player presses **Accept**,
only for slots whose variant differs from what was applied when the dialog opened. Cancelling never
charges. `GeneVariantDef` exposes the three virtuals `CanPayCost(pawn, out reason)`, `PayCost(pawn)`
and `CostDescription(pawn)`; each `GeneVariantCost` has `CanAfford`, `Pay`, `Description` and
`ConfigErrors` to override.

One cost ships: **`GeneVariantCost_Resources`** consumes `cost` (`ThingDefCountClass` list) from
storage on the pawn's map through the same availability rules as
[upgrade costs](Upgrades-and-Work) — no hauling, the items are destroyed where they lie. Anything
else — silver, a currency stat, a hediff, honour — is a subclass:

```csharp
public class GeneVariantCost_Favour : GeneVariantCost
{
    public int favour = 10;

    public override bool CanAfford(Pawn pawn, GeneVariantDef variant, out string reason) { /* ... */ }
    public override void Pay(Pawn pawn, GeneVariantDef variant) { /* ... */ }
    public override string Description(Pawn pawn, GeneVariantDef variant) => "Favour: " + favour;
}
```

```xml
<costs>
  <li Class="MyMod.GeneVariantCost_Favour"><favour>10</favour></li>
</costs>
```

## `GeneVariantSetDef` — set bonuses

```xml
<Core40k.GeneVariantSetDef>
  <defName>BEWH_GeneSet_Brazen</defName>
  <label>brazen</label>
  <description>Pieces of brass and iron.</description>
  <iconPath>UI/Icons/Chaos/KhorneIcon</iconPath>
  <sortOrder>0</sortOrder>
  <variants>
    <li>BEWH_GeneVariant_BrazenHorns</li>
    <li>BEWH_GeneVariant_BrazenWings</li>
    <li>BEWH_GeneVariant_BrazenTail</li>
    <li>BEWH_GeneVariant_BrazenHide</li>
  </variants>
  <tiers>
    <li>
      <requiredCount>2</requiredCount>
      <label>two pieces</label>
      <statOffsets><ArmorRating_Sharp>0.1</ArmorRating_Sharp></statOffsets>
    </li>
    <li>
      <requiredCount>4</requiredCount>
      <label>full set</label>
      <statFactors><MeleeDamageFactor>1.25</MeleeDamageFactor></statFactors>
      <givesAbilities><li>Longjump</li></givesAbilities>
      <givesHediffs><li>BEWH_Hediff_Warpforged</li></givesHediffs>
    </li>
  </tiers>
</Core40k.GeneVariantSetDef>
```

A tier is active while at least `requiredCount` of the set's variants are applied and active on the
pawn. Tiers are **cumulative** — at four pieces both tiers above apply. Leave `tiers` empty for one
implicit tier requiring every variant. A variant may belong to several sets.

The dialog's set panel lists every set that any of the pawn's slots can contribute to, with the
piece count, each tier as a chip (lit when active) and the tier's rewards in the tooltip; the
variant tooltip lists the sets it belongs to.

The same tier fields drive [apparel set bonuses](Apparel-Set-Bonuses), for sets of worn apparel,
equipped weapons and fitted decorations instead of gene variants.

## Grants and reconciliation

Abilities (vanilla and VEF) and hediffs from variants and tiers are added and removed by one
`Reconcile()` pass, run whenever a choice changes, when a pawn spawns after loading, and in the
periodic sweep. It removes any grantable hediff or ability the current state no longer expects and
adds any it does, so a mod update that changes a set's rewards corrects itself on load. "Grantable"
means listed in some variant's or tier's `givesHediffs`/`givesAbilities` — a hediff or ability of
the same def granted by something else would be removed too, so give the system its own defs.

## The dialog

`Dialog_GeneCustomization` — four-rotation pawn preview, slot list grouped by category, variant
grid with search for the selected slot (a **None** tile when `allowNone`), colour controls for the
applied variant, and the set panel. Edits preview live on the pawn; **Cancel** (or Escape / the
close button) restores the snapshot taken on open, **Accept** pays any new costs and commits,
**Reset** clears every unlocked slot.

## Notifications

When a variant becomes selectable for a colonist (its requirements and its slot's requirements are
first met) a message is shown, once per pawn and variant, if the **Notify on gene variant
availability** [mod setting](Mod-Settings) is on. `GeneVariantAvailabilityNotifier` sweeps free
colonists in steps from `GameComponent_CoreUtils`; a save that predates the system seeds its
baseline silently on first load so nothing already available is announced.

## Save compatibility

State is a list of `(gene, variant, colours)` entries on the comp. A variant or gene def that no
longer exists loads as null and is dropped with a warning naming the pawn; everything else is
unaffected. Adding the system to an existing save is safe; removing content strips only the
choices that used it.

## Debugging

Every `GeneVariantDef` and `GeneVariantSetDef` runs `ConfigErrors` at load (missing `appliesTo`,
bad `colorAmount`, `Replace` against conditional stats, invalid costs). A variant that
`appliesTo` a gene without `DefModExtension_CustomizableGene` logs a warning from
`GeneVariantIndex`, which is also where slot → variants and variant → sets lookups live.
