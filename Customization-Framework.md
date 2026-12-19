# Customization Framework

The customization framework is the shared dialog/tab plumbing behind the "style at a styling
station" feature. It doesn't do anything on its own — it hosts the concrete features that plug into
it: [multi-colour recolouring](#multi-colour-recolouring), swappable **alternate base textures**,
[decorations](Decorations), and [upgrades](Upgrades-and-Work). If you only need one of those on a
piece of apparel or a weapon, you still go through the pieces on this page to wire it up.

Accepting the dialog does not apply anything straight away: the pawn works at the station for the
combined work amount of everything that changed, and any upgrade costs are paid when that work
finishes. See [Upgrades and Work](Upgrades-and-Work).

## The pieces

| Class | Role |
|---|---|
| `CustomizationTabDef` | A `Def` describing one tab in the customization dialog: a label and a `tabDrawerClass` (a `Type` deriving from `CustomizerTabDrawer`). |
| `CustomizerTabDrawer` | Base class for a tab's drawing/lifecycle logic: `Setup`, `DrawTab`, `IsVisible`, `OnAccept`, `OnReset`, `OnClose`. |
| `CustomizationTabWorker` | Decides which items a tab shows up on. Set per tab as `workerClass`; the built-ins are `_Comp`, `_Coloring`, `_Decoration`, `_Upgrade` and `_AlternateTexture`. |
| `CustomizationTabResolver` | Works out `ThingDef` → tabs at runtime and caches it. **This is what opts an item into the dialog** — there is nothing to declare per item. |
| `DecorationIndex` | Startup index of which decorations/alternate forms/masks apply to which `ThingDef`, built once. Backs the resolver and the tab drawers. |
| `Dialog_CustomizeApparel` / `Dialog_CustomizeWeapon` | The actual window. Built from every worn apparel item (or the equipped weapon) that resolves at least one tab, unioning all their tabs into one tabbed dialog. |
| `DefModExtension_AllowColoringOfThings` | Put on the *station* `ThingDef` to add a right-click float menu option ("Customize armor" / "Customize weapon") that opens the dialog. |

### Opting an item into the dialog

**You don't.** Tabs are worked out automatically from what the item actually has. A tab shows for a
`ThingDef` when both of these are true:

- the item carries the comp(s) that tab's drawer operates on, and
- there is at least one piece of content for that tab applying to the item — a decoration, an
  upgrade, an alternate base form, or a texture that can be recoloured.

So an item just needs its comps, and the decorations that name it in their `appliesTo`:

```xml
<ThingDef ParentName="ApparelMakeableBase">
  <defName>BEWH_Apparel_PowerArmor</defName>
  <!-- ... -->
  <comps>
    <li Class="Core40k.CompProperties_MultiColor">
      <colorMaskAmount>3</colorMaskAmount>
    </li>
    <li Class="Core40k.CompProperties_Decorative">
      <decorativeType>Body</decorativeType>
    </li>
    <li Class="Core40k.CompProperties_AlternateTexture" />
  </comps>
</ThingDef>
```

That armour gets the Coloring tab (it has `CompMultiColor` and a recolourable texture, see
[Hiding the Coloring tab](#hiding-the-coloring-tab)), the Decoration tab and/or the Upgrades
tab (it has `CompDecorative`, and only if cosmetic decorations / upgrades actually exist for it), and
the Alternate base textures tab (it has `CompAlternateTexture`, and only if alternate forms exist).
No tab ever appears empty.

Resolution is per-`ThingDef` and independent of the pawn, so a tab still appears when everything in
it is requirement-locked for the current wearer — a greyed-out entry with its requirements in the
tooltip is how the player learns the content exists.

The eight built-in `CustomizationTabDef`s (`1.6/Defs/Customization/CustomizationTabDefs.xml`):

| defName | Tab | Drawer | Requires | Shown when |
|---|---|---|---|---|
| `BEWH_ArmorColoring` | Armor Coloring | `ArmorColoringTab` | `CompMultiColor` | the base texture or an alternate form is recolourable, on apparel |
| `BEWH_ArmorDecoration` | Armor Decoration | `ArmorDecorationTab` | `CompDecorative` | a cosmetic decoration applies |
| `BEWH_ArmorUpgrades` | Armor Upgrades | `ArmorUpgradeTab` | `CompDecorative` | an upgrade applies |
| `BEWH_ArmorAlternateBaseForms` | Alternate base textures | `ArmorAlternateTextureTab` | `CompAlternateTexture` | an alternate form applies |
| `BEWH_WeaponColoring` | Weapon Coloring | `WeaponColoringTab` | `CompMultiColor` | the base texture or an alternate form is recolourable, on weapons |
| `BEWH_WeaponDecoration` | Weapon Decoration | `WeaponDecorationTab` | `CompWeaponDecoration` | a cosmetic decoration applies |
| `BEWH_WeaponUpgrades` | Weapon Upgrades | `WeaponUpgradeTab` | `CompWeaponDecoration` | an upgrade applies |
| `BEWH_WeaponAlternateBaseForms` | Alternate base textures | `WeaponAlternateTextureTab` | `CompAlternateTexture` | an alternate form applies |

**(1.6 and 1.7)** A ninth tab, `BEWH_PawnBodyColoring` (`PawnBodyColoringTab`, requires
`CompMultiColorPawn`), paints mech and animal bodies. It opens from the pawn's Paint button, not a
styling station. See [Pawn Body Colouring](Pawn-Body-Colouring).

See [Upgrades and Work](Upgrades-and-Work) for what separates the Decoration and Upgrades tabs.

### Previewing an item before it exists

**(1.7)** The info card of any apparel or weapon `ThingDef` that resolves at least one tab
(colouring alone is enough) gets a **Preview appearance** button (top right, next to "Show
materials"). It opens the same dialog on a throwaway pawn wearing or holding a fresh copy of the
item, so players can look through the alternate forms, colours and decorations before crafting it.
There is nothing to set up per item.

- Nothing chosen in the preview is kept, and it costs no work or resources. The dialog has Close
  instead of Accept, and for apparel a **Body** button to switch the stand-in's body type.
- Requirements (research, genes, ranks, ...) and upgrade costs are not enforced in the preview, so
  every entry can be clicked.
- The stand-in is a plain male baseliner: male body type, bald, no beard, tattoos or scars.
- The item uses the stuff shown on the info card, or its default stuff.
- Weapons open the weapon dialog, which shows the weapon itself rather than the pawn.

From code: `CustomizationPreview.CanPreview(thingDef)` and
`CustomizationPreview.Open(thingDef, stuff)`. `CustomizationPreview.IsStandIn(pawn)` tells a custom
tab drawer or requirement that it is looking at the preview pawn.

### The "customizable" icon

**(1.7)** Apparel and weapons that resolve at least one tab are marked with a small paint icon:

- in a workbench's add-bill menu, in front of the info button,
- on the bill's row in the bills tab, after its name,
- in the bottom-left corner of a research project's node, when the project unlocks at least one such
  item (by recipe or directly),
- after the item's name in the "Unlocks" list of the selected research project.

Hovering the icon shows "Customizable" (`BEWH.Framework.Customization.CustomizableTip`). Nothing to
set up per item. Mods that replace the vanilla bill menu or research screen will not show the icon
there.

From code: `CustomizableMarker.IsCustomizable(thingDef)` and `IsCustomizable(researchProjectDef)`
give the same answer.

### Adding your own tab

```xml
<Core40k.CustomizationTabDef>
  <defName>MyMod_SomeTab</defName>
  <label>Some Tab</label>
  <description>...</description>
  <tabDrawerClass>MyMod.SomeTabDrawer</tabDrawerClass>
  <workerClass>Core40k.CustomizationTabWorker_Comp</workerClass>
  <requiredComps>
    <li>MyMod.CompSomething</li>
  </requiredComps>
  <targetKind>Apparel</targetKind>   <!-- Any (default, items only) | Apparel | Equipment | Pawn (1.6, 1.7) -->
  <sortOrder>5</sortOrder>
</Core40k.CustomizationTabDef>
```

`requiredComps` matches subclasses too, so listing `Core40k.CompDecorativeBase` also matches
`CompDecorative` and `CompWeaponDecoration`.

`targetKind` exists because the armor and weapon Coloring tabs both require only `CompMultiColor`
and are otherwise indistinguishable. `Any` matches items only, and `Pawn` matches non-humanlike pawn
races (1.6 and 1.7, see [Pawn Body Colouring](Pawn-Body-Colouring)).

For a tab that also needs content to exist, subclass `CustomizationTabWorker` and override
`AppliesTo`.

`AppliesTo` decides per `ThingDef` whether the tab is offered at all. To hide a tab while the dialog
is open, override `IsVisible(pawn)` on the drawer. It is checked every frame, so it can follow
changes made in other tabs. If the open tab becomes hidden, the dialog switches to the first visible
one. Hidden tabs are still set up, reset on Cancel and accepted on Accept.

> **Legacy paths, both ignored:** `DefModExtension_AvailableDrawerTabDefs` (its `tabDefs` list) and
> the older `CompProperties_MultiColor.tabDefs` are `[Obsolete]` and are **no longer read at all**.
> The extension class is kept for one version so existing XML still parses; the framework logs one
> aggregated startup warning naming every `ThingDef` that still carries it, so you can find and
> delete them. Both are removed at 1.7.

## Multi-colour recolouring

`CompMultiColor` (`CompProperties_MultiColor`) gives an apparel/weapon up to three independently
recolourable channels plus an optional `MaskDef` (a second texture that defines which pixels each
colour channel affects).

```xml
<li Class="Core40k.CompProperties_MultiColor">
  <colorMaskAmount>3</colorMaskAmount>          <!-- 1, 2, or 3 usable colour channels -->
  <defaultPrimaryColor>(0.5,0.5,0.5)</defaultPrimaryColor>
  <defaultSecondaryColor>(0.2,0.2,0.2)</defaultSecondaryColor>
  <defaultTertiaryColor>(0.8,0.1,0.1)</defaultTertiaryColor>
  <baseTextureColourable>true</baseTextureColourable>   <!-- default true -->
</li>
```

- `colorMaskAmount == 3` makes the graphic render with the framework's own three-colour shader,
  `Core40kDefOf.BEWH_CutoutThreeColor` (`ShaderTypeDef`); anything less uses the item's normal
  shader (or the item's own `graphicData.shaderType`).
  - On 1.6 the shader comes from the framework's Unity asset bundle (`AssetBundles/bewh_*`). On 1.7
    (Waylith) it is a native `ShaderDef` (`BEWH_CutoutThreeColor`) backed by
    `1.7/Shaders/BEWH_CutoutThreeColor.frag.glsl`. The mask's red/green/blue channels tint with
    `_DrawColor`/`_DrawColorTwo`/`_DrawColorThree`; unmasked areas are left untouched. Always reference
    the `ShaderTypeDef` by defName (`<shaderType>BEWH_CutoutThreeColor</shaderType>`), never by shader
    path — the path differs between versions.
- If no `defaultPrimaryColor` is set, apparel/weapons made from stuff default to the stuff's
  colour; otherwise white. With
  [`DefModExtension_IgnoreStuffColor`](DefModExtension-Reference#defmodextension_ignorestuffcolor)
  on the def, the stuff's colour is white too.
- `MaskDef` (see below) is picked per-item in the coloring tab, not fixed on the comp — a `MaskDef`
  is a separate texture (`maskPath`) whose `appliesTo` list of defNames (or `appliesToKind: All`)
  determines which items it's offered on. `useBodyTypes: true` on a `MaskDef` appends
  `_<BodyTypeDef>` to the mask path so a mask can vary by body type, matching how the base
  graphic itself is looked up.
- `ColourPresetDef` defines named colour swatches players can one-click apply
  (`primaryColour`/`secondaryColour`/`tertiaryColour`, `appliesTo` a list of defNames or
  `appliesToKind: Armor|Weapon|All`).

### Hiding the Coloring tab

The Coloring tab only shows while the texture the item currently uses can be recoloured:

- The base texture is recolourable unless `baseTextureColourable` is `false`.
- An [alternate base form](#alternate-base-textures) is recolourable when its `colorAmount` is above
  `0` (the default is `1`).

| Base texture | Selected alternate | Coloring tab |
|---|---|---|
| recolourable | none | shown |
| not recolourable | none | hidden |
| not recolourable | recolourable alternate | shown |
| recolourable | alternate with `colorAmount` 0 | hidden |
| not recolourable | no alternate is recolourable | never offered for the item |

The tab follows the selection live: picking a recolourable alternate in the Alternate base textures
tab makes the Coloring tab appear, and going back to the base texture hides it again. With several
items in the dialog, the tab shows while any of them is recolourable and only lists those items.

An item whose base texture can't be recoloured but whose alternates can still needs
`CompMultiColor`, since that comp stores the colours. Keep `colorMaskAmount` at what the alternates
need, because it still picks the shader. This only affects whether the tab shows; rendering is
unchanged.

```xml
<li Class="Core40k.CompProperties_MultiColor">
  <colorMaskAmount>3</colorMaskAmount>
  <baseTextureColourable>false</baseTextureColourable>
</li>
```

## Alternate base textures

`CompAlternateTexture` (`CompProperties_AlternateTexture`, no extra fields of its own) lets a
piece of apparel or a weapon swap its entire base texture/draw size/colours for one of several
alternates, defined as `AlternateBaseFormDef` (a `DecorationDef` subclass — see
[Decorations](Decorations) for the fields it inherits):

```xml
<Core40k.AlternateBaseFormDef>
  <defName>BEWH_AltForm_PowerArmor_Damaged</defName>
  <label>battle-worn</label>
  <appliesTo><li>BEWH_Apparel_PowerArmor</li></appliesTo>
  <drawnTextureIconPath>Things/Apparel/PowerArmor/PowerArmor_Damaged</drawnTextureIconPath>
  <newDrawSize>(1.5,1.5)</newDrawSize>
  <newPrimaryColor>(0.3,0.3,0.3)</newPrimaryColor>
  <incompatibleMaskDefs>
    <li>BEWH_SomeMask</li>
  </incompatibleMaskDefs>
  <renderSkipFlags>
    <li>Beard</li>
  </renderSkipFlags>
</Core40k.AlternateBaseFormDef>
```

`renderSkipFlags` replaces the item's own `apparel.renderSkipFlags` while the form is selected, so a
form can show hair, beard or eyes the base item hides (or the other way round). Leave it out to keep
the item's own behaviour; `<li>None</li>` hides nothing.

`colorAmount` (inherited from `DecorationDef`, default `1`) is how many colour channels the Coloring
tab offers while the alternate is selected; `0` or less means it can't be recoloured (see
[Hiding the Coloring tab](#hiding-the-coloring-tab)).

The first entry in the tab is the **Base Texture** button, drawn with the item's own icon, which
goes back to the item's normal texture. It is blocked while a locked decoration is incompatible
with the base texture.

An alternate form honours the requirement fields it inherits (`mustHaveRank`, `mustHaveGene`,
`mustHaveResearch`, …): while the pawn doesn't meet them it is greyed out with the reason in its
tooltip and can't be selected. A form that is already selected stays selected.

Selecting an alternate form:

- resets any `MaskDef` the item is currently using if that mask is in `incompatibleMaskDefs`;
- applies `newPrimaryColor`/`newSecondaryColor`/`newTertiaryColor` onto the item's `CompMultiColor`
  if present;
- removes any attached decorations incompatible with it (either listed in the alternate's own
  `incompatibleDecorations`, or any decoration flagged `isIncompatibleWithBaseTexture` when
  reverting to the default/no alternate form);
- swaps in the `givesAbilities`/`givesVFEAbilities` and `givesHediffs` of the new form for those the
  *previous* selection granted.

The selected form's abilities and hediffs are given to the wearer/holder when the item is equipped
and taken away when it is unequipped.

Because `AlternateBaseFormDef` extends `DecorationDef`, an alternate form itself can carry
`statOffsets`/`statFactors` — those surface under the `BEWH_AlternateTextureOffsets` /
`BEWH_AlternateTextureFactors` stat categories on the item's info card. As with decorations, those
only change the item's own stats; wearer bonuses go in `pawnStatOffsets`/`pawnStatFactors`.

Render nodes using `Core40k.PawnRenderNode_FlagEdit` (such as [shields](Shields)) draw the selected
alternate's `drawnTextureIconPath` instead of their own `texPath`, with the item's multi-colour
colours.

## Applying default looks per pawnkind/faction

`DefModExtension_PawnKindCustomization` goes on a `PawnKindDef` or a `FactionDef`:

```xml
<li Class="Core40k.DefModExtension_PawnKindCustomization">
  <defaultColorSelection>
    <BEWH_ColourPreset_UltramarinesBlue>TryMatch</BEWH_ColourPreset_UltramarinesBlue>
    <BEWH_ColourPreset_Default>Default</BEWH_ColourPreset_Default>
  </defaultColorSelection>
  <extraDecorations>
    <BEWH_Apparel_PowerArmor>
      <li>BEWH_Deco_UltramarinesChapterIcon</li>
    </BEWH_Apparel_PowerArmor>
  </extraDecorations>
</li>
```

`Core40kUtils.SetupCustomizationForPawn(pawn, setupMultiColor, setupDecoration)` reads the
pawnkind's extension (falling back to the faction's) and, for each worn/equipped item:

- picks a `ColourPresetDef` whose `appliesTo` matches that item's defName (`TryMatch`), or the first
  `Default`-flagged preset otherwise, and applies it to `CompMultiColor`;
- and/or applies `extraDecorations`/`extraDecorationPreset` to `CompDecorative`.

`CompDecorative.Notify_Equipped` calls this automatically (once per pawn, tracked by
`pawnKindDefSetupDone`) the first time a pawn equips apparel carrying `CompDecorative`. You don't
normally need to call it yourself unless you're spawning gear onto a pawn outside the normal equip
path.

## Troubleshooting

- **`BEWH_CutoutThreeColor` needs an actual mask.** Unlike vanilla's `Cutout`/`CutoutComplex`
  shaders, the framework's three-colour shader (used automatically whenever `colorMaskAmount == 3`
  on `CompMultiColor`, see above) does not degrade gracefully without a real mask texture present.
  If an item using it renders wrong (or not at all), check that it actually has a `MaskDef` — its
  own `defaultMask`, or one the player can select — pointing at a texture that exists. On 1.7 a
  missing mask no longer breaks the render; the item simply shows untinted.
- **"Could not find texture ..._<BodyType>" in the log.** Base graphics, masks, and decoration art
  are all looked up with a body-type (and, with Female Apparel Variants installed, gender) suffix
  appended to the configured path. If a texture with that suffix can't be found, the usual cause
  isn't a missing file — it's the relevant `appliesTo` list on the item's `DecorationDef`/
  `MaskDef`/`AlternateBaseFormDef` being empty, missing the item's defName, or pointing at the
  wrong one, so the framework goes looking for art under the wrong assumptions. Double-check
  `appliesTo` before assuming the texture itself is missing.
