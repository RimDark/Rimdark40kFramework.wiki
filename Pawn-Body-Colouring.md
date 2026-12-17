# Pawn Body Colouring

**(1.6, 1.7)** Mechs, animals and other non-humanlike pawns can have their body recoloured with the same
three-colour system, masks and presets as apparel and weapons (see
[Multi-colour recolouring](Customization-Framework#multi-colour-recolouring)). The player opens it
from a **Paint** button on the pawn. It is free and applies instantly, with no styling station or work.

## Adding it to a pawn

Add `CompProperties_MultiColorPawn` to the race `ThingDef` (the mech, not its `PawnKindDef`):

```xml
<ThingDef ParentName="BaseMechanoidWalker">
  <defName>MyMod_Mech_Castellax</defName>
  <!-- ... -->
  <comps>
    <li Class="Core40k.CompProperties_MultiColorPawn" MayRequire="Phonicmas.RimDark.FrameworkCore">
      <colorMaskAmount>3</colorMaskAmount>
      <defaultPrimaryColor>(0.55, 0.12, 0.10)</defaultPrimaryColor>
      <defaultSecondaryColor>(0.35, 0.33, 0.30)</defaultSecondaryColor>
      <defaultTertiaryColor>(0.75, 0.60, 0.25)</defaultTertiaryColor>
      <useAllegianceColorAsDefault>true</useAllegianceColorAsDefault>  <!-- default true -->
      <showGizmo>true</showGizmo>                                      <!-- default true -->
    </li>
  </comps>
</ThingDef>
```

- `MayRequire` lets a mod that doesn't otherwise need the framework use this. Without the framework
  the entry is skipped and the pawn draws its normal `bodyGraphicData`. No `loadFolders.xml` branch
  or compat assembly is needed. Add `Phonicmas.RimDark.FrameworkCore` to `loadAfter`, not as a
  dependency.
- All `CompProperties_MultiColor` fields work (`colorMaskAmount`, the three defaults,
  `baseTextureColourable`).
- `useAllegianceColorAsDefault`: with no `defaultPrimaryColor` set, a new pawn starts with its
  faction's mech colour (Biotech's "Choose mech color") as its primary colour. Otherwise it starts white.
- `showGizmo`: show the Paint button on pawns of the player's faction. Turn it off if your mod opens
  `Core40k.Dialog_CustomizePawnBody` another way. Like the armour dialog, it previews the body from
  all four sides (west, south, east, north), so check every direction's mask there.
- Colours are picked when the pawn first spawns, so a newly gestated mech takes the player faction's colour.

## Textures and masks

The body texture still comes from the pawn kind's `lifeStages` → `bodyGraphicData`. The framework
swaps the body's shader for `BEWH_CutoutThreeColor`, keeps the texture path, draw size and shadow,
and uses `bodyGraphicData.maskPath` as the colour mask:

```xml
<PawnKindDef ParentName="BaseMechanoidKind">
  <defName>MyMod_Mech_Castellax</defName>
  <lifeStages>
    <li>
      <bodyGraphicData>
        <texPath>Things/Pawn/Mechanoid/MyMod/Castellax</texPath>
        <maskPath>Things/Pawn/Mechanoid/MyMod/CastellaxMask</maskPath>  <!-- CastellaxMask_north, _east, _south -->
        <shaderType>CutoutWithOverlay</shaderType>                <!-- vanilla look when the framework is absent -->
        <graphicClass>Graphic_Multi</graphicClass>
        <drawSize>3.2</drawSize>
      </bodyGraphicData>
    </li>
  </lifeStages>
</PawnKindDef>
```

- The mask's red, green and blue channels take the primary, secondary and tertiary colour, as on
  apparel. Ship one per direction.
- Mask file names follow vanilla `Graphic_Multi`. With a `maskPath`, the masks are
  `<maskPath>_north`, `_east`, `_south` with **no** `m`. Without a `maskPath`, they sit next to the
  texture as `<texPath>_northm`, `_eastm`, `_southm`. Pointing `maskPath` at the texture's own path
  loads the texture as its own mask, which paints the whole body a dark tint.
- A separate `_west` texture (and its mask) must face the same way as `_east`. The game mirrors pawn bodies
  facing west, and the paint dialog shows them mirrored too (since 1.2.147).
- Vanilla's `Things/Pawn/Mechanoid/AllegianceOverlays/*` masks are single-channel. With those only
  the primary colour shows, on the area vanilla tints with the mech colour.
- With the framework absent, vanilla uses the same `maskPath` for its `CutoutWithOverlay` mech
  colour, so check that the three-channel mask also looks right there.
- Extra patterns are ordinary `MaskDef`s with the race `defName` in `appliesTo`. They show in the
  tab when there are at least two (the built-in Default mask counts as one), as for apparel. A
  `MaskDef` with no `maskPath` (the Default mask) uses `bodyGraphicData.maskPath`.
- Life stages, female graphics and `alternateGraphics` all work. The texture vanilla would pick is
  the one that gets painted.
- Rotting and dessicated bodies keep their vanilla graphic.

## Presets

The tab offers the same presets as armour: `ColourPresetDef`s whose `appliesTo` lists the race
`defName` (or is empty), plus the player's saved presets. A preset saved from the pawn tab is shared
with armour, so a mech can be painted to match its legion.

```xml
<Core40k.ColourPresetDef>
  <defName>MyMod_Preset_LegioCybernetica</defName>
  <label>Legio Cybernetica</label>
  <primaryColour>(0.55, 0.12, 0.10)</primaryColour>
  <secondaryColour>(0.20, 0.20, 0.20)</secondaryColour>
  <tertiaryColour>(0.75, 0.60, 0.25)</tertiaryColour>
  <colorAmount>3</colorAmount>
  <appliesTo>
    <li>MyMod_Mech_Castellax</li>
  </appliesTo>
</Core40k.ColourPresetDef>
```

## Behaviour notes

- The tab is `BEWH_PawnBodyColoring` (`PawnBodyColoringTab`, `targetKind` `Pawn`). Since 1.2.134,
  `targetKind` `Any` only matches items, so the armour and weapon tabs never show up on a pawn.
- Decoration and work/cost settings
  ([Upgrades and Work](Upgrades-and-Work)) don't apply. Painting a pawn is always free and instant.
- Changing the faction's mech colour later doesn't repaint pawns that already have this comp. Their
  colours are their own once set.
- Enemy and generated pawns use the defaults (or their faction's mech colour). They don't pick
  colours from `DefModExtension_PawnKindCustomization` yet.
- Works with body-rescaling mods such as Varied Body Sizes: the painted body keeps its colours when
  they rebuild the graphic.
- Humanlike pawns are not supported; their bodies use skin colour and apparel.
