# Decorations

Decorations are small attachable pieces layered on top of apparel or a weapon — trinkets, purity
seals, decals, sights, wraps, a bayonet, an underbarrel launcher. They're hosted by the
[Customization Framework](Customization-Framework) across two tabs — `BEWH_ArmorDecoration` /
`BEWH_WeaponDecoration` for purely cosmetic pieces, and `BEWH_ArmorUpgrades` /
`BEWH_WeaponUpgrades` for anything that grants stats, abilities, tools or verbs. They can also be
applied directly through def extensions without the player ever opening the dialog (starting
pawnkind loadouts, presets).

Fitting one at a station costs work, and may cost materials the first time it goes on a given item.
Both are covered on [Upgrades and Work](Upgrades-and-Work), along with what puts a decoration on the
Upgrades tab rather than the Decoration tab.

## Shared base: `DecorationDef`

Both `ExtraDecorationDef` (armor) and `WeaponDecorationDef` derive from `Core40k.DecorationDef`,
which carries the fields common to every decoration:

| Field | Type | Meaning |
|---|---|---|
| `iconPath` / `drawnTextureIconPath` | `string` | UI icon vs. the texture actually drawn on the pawn/weapon |
| `sortOrder` | `float` | Order within its `decorationType` grouping |
| `appliesTo` / `appliesToAll` | `List<string>` / `bool` | Which `ThingDef`s (by defName) this decoration is offered on |
| `decorationType` | `DecorationTypeDef` | Category grouping shown in the tab (see below) |
| `drawData` | `DrawData` | Default offset/scale/layer per rotation |
| `drawSize` | `Vector2` | Draw size multiplier |
| `colourable` | `bool` | Whether the player can recolour this decoration |
| `colorAmount` | `int` | 1–3 recolourable channels. On an `AlternateBaseFormDef`, `0` or less means the alternate texture can't be recoloured (see [Hiding the Coloring tab](Customization-Framework#hiding-the-coloring-tab)) |
| `defaultColour` / `defaultColourTwo` / `defaultColourThree` | `Color?` | Defaults if not colourable-by-player, or the initial picker value if it is |
| `useParentColourAsDefault` | `bool` | Default to the item's own `CompMultiColor` colours instead of white |
| `hasParentColourPaletteOption` | `bool` | Offers "match parent colour" as a picker option |
| `flipable` | `bool` | Can be mirrored; a second click on an already-attached flipable decoration flips it instead of removing it |
| `showInDecorationTab` | `bool` | Default `true`. Set `false` for a decoration placed and removed by a tab of its own (a module's shoulder icon tab, say): the Decoration and Upgrades tabs neither list it nor touch it with Remove all or presets, while rendering, work, cost, requirements and stats are unaffected |
| `defaultMask` | `MaskDef` | Mask applied by default |
| `availablePresets` | `List<DecorationColourPresetDef>` | Named colour presets specific to this decoration |
| `isIncompatibleWithBaseTexture` | `bool` | Removed automatically when the item has no alternate base form selected (see [Alternate base textures](Customization-Framework#alternate-base-textures)) |
| `incompatibleDecorations` | `List<DecorationDef>` | Mutually exclusive with these other decorations |
| `mustHaveRank` / `mustHaveGene` / `mustHaveTrait` / `mustHaveHediff` | requirement lists | Gate the decoration to pawns meeting them — enforced by `HasRequirements(pawn, out lockedReason)`, shown greyed-out with a tooltip reason otherwise. All entries in a list must be met |
| `mustHaveGeneOneAmong` | `List<GeneDef>` | Gate on having **any one** of these genes, for tiered or mutually exclusive gene sets |
| `mustHaveResearch` | `List<ResearchProjectDef>` | Gate on the colony having finished **all** of these projects. Unlike the pawn requirements it only gates *fitting*: gear that already carries the decoration keeps it (see [Research gating](#research-gating)) |
| `requirements` | `List<PawnRequirement>` | (1.7) Any [requirement classes](Requirements), checked after the fields above: age, skills, body type, "one among" lists, your own classes. The tooltip shows every requirement, white when met and red when not |
| `statOffsets` / `statFactors` | `List<StatModifier>` | Applied to the **item's own** stats (armour ratings, insulation, mass, slot count) while attached (see below) |
| `pawnStatOffsets` / `pawnStatFactors` | `List<StatModifier>` | Applied to the **wearer/holder's** stats while the item is equipped (see below) |
| `givesAbilities` / `givesVFEAbilities` | ability lists | Granted while the item is equipped, removed when it is unequipped or the decoration is detached. Listed under "Grants" in the tooltip, info card and fitted report |
| `extraApparelLayers` | `List<ApparelLayerDef>` | Apparel only. Layers the item also occupies while this decoration is fitted, so it can't be worn with apparel on those layers. See [Extra apparel layers](#extra-apparel-layers) |
| `customEffectDescriptions` | `List<string>` | Free text lines describing effects implemented elsewhere (another mod's code checking for this decoration). Shown under "Other effects" in the tooltip, info card and fitted report. See [Upgrades and Work](Upgrades-and-Work#custom-effect-text) |
| `cost` | `List<ThingDefCountClass>` | One-off materials to unlock this decoration on an individual item — see [Upgrades and Work](Upgrades-and-Work#cost-and-per-item-unlocks) |
| `workAmount` / `removalWorkFactor` | `float` | Work to fit (default `100`) and to remove (default `× 0.5`) |
| `isUpgrade` | `bool?` | `null` auto-detects whether this belongs on the Upgrades tab; set explicitly to force it |
| `isInternal` / `slotCost` | `bool` / `int` | Changes what the item does without changing how it looks — nothing is drawn, and it takes internal slots. See [Upgrades and Work](Upgrades-and-Work#internal-upgrades) |
| `givesHediffs` | `List<HediffDef>` | Hediffs on the wearer/holder while the item is equipped. Listed under "Grants" alongside abilities |

Anything in the last three rows only matters at a styling station — see
[Upgrades and Work](Upgrades-and-Work).

The tooltip lists the item's stats under "Item stats" and the wearer's under "Wearer stats" (1.7),
then grants and other effects, each as a header with its lines indented below it. A Def subclass
that adds effects of its own can override `DescribeEffects(EffectReport report)` (call base) to add
them; `WeaponDecorationDef` lists its added melee attacks this way. See
[Rank System](Rank-System#rank-effects-17) for `EffectReport`.

A decoration can also be a piece of an [apparel set](Apparel-Set-Bonuses#with-a-weapon-and-a-decoration),
listed in the set's `decorations`. It counts while fitted to anything the pawn wears or has
equipped, and its tooltip ends with "Part of set: …".

### Research gating

`mustHaveResearch` gates a decoration behind research projects, all of which must be finished:

```xml
<mustHaveResearch>
  <li>BEWH_Research_Example</li>
</mustHaveResearch>
```

- In the Decoration and Upgrades tabs an unresearched decoration is greyed out and can't be fitted;
  the tooltip lists the missing projects. The same applies to [alternate base
  forms](Customization-Framework#alternate-base-textures) and to decorations inside a
  [preset](#presets).
- Research only gates **fitting**. Looted or traded gear and NPC gear keep their decorations —
  equipping never strips a decoration for missing research.
- Research is colony-wide, so a decoration gated only by research works without a pawn being
  involved.
- Each gated decoration is listed under its project's **Unlocks** in the research window, with the
  decoration's own `iconPath` icon (projects it needs together with another appear under "Unlocked
  with …"). Clicking it opens the decoration's info card: required research, the items it applies
  to, its cost and work (when those settings are on) and its stat offsets/factors.

In code, `DecorationDef.ResearchFinished` reports the research part on its own,
`MeetsPawnRequirements(pawn)` the pawn part, and `MeetsRequirements(pawn)` /
`HasRequirements(pawn, out reason)` both together. `AllRequirements` (1.7) is the full list. To add a
pawn-bound requirement that should also strip on equip, put a [requirement class](Requirements) in
`<requirements>`; overriding `MeetsPawnRequirements` still works too.

### Decoration categories

`DecorationTypeDef` (`1.6/Defs/Customization/DecorationTypeDefs.xml`) is just a labelled grouping
bucket — define your own for a new kind of decoration, or reuse a shared one:

`BEWH_DecoCategory_Misc`, `_Decals`, `_Trinkets`, `_Pseals` (purity seals) apply to both;
`_Sights`, `_Wraps` are weapon-only by convention; `_Fabrics`, `_Grenades`, `_Pouches`, `_Halo`,
`_Relics`, `_Shoulder`, `_Wings`, `_Brims`, `_Insignia` are armor-only by convention. There's no
hard restriction enforced in code — these are just the categories the framework ships with.

### Stats and requirements

Every attached decoration's `statOffsets`/`statFactors` are summed/multiplied together by the
owning comp (`CompDecorativeBase.GetStatOffset`/`GetStatFactor`, cached and invalidated on
change) and surface on the item's info card under **Decoration Offsets** / **Decoration Factors**
(`Core40kDefOf.BEWH_DecorationOffsets`/`BEWH_DecorationFactors`).

Those two lists only reach the **item's** stats: vanilla sums a thing's own comps into that thing's
stats, and `StatWorker.StatOffsetFromGear` does not consult worn apparel's comps. Anything meant for
the **wearer** goes in `pawnStatOffsets`/`pawnStatFactors`, which
`GetValueUnfinalizedFromVariousFactorPatch` applies as `(value + offsets) * factors` whenever a stat
is resolved for a pawn (`CompGraphicParent.GetPawnStatOffset`/`GetPawnStatFactor`, cached the same
way). Keep them apart: a stat that exists on both the armour and the pawn — `ArmorRating_Sharp`, for
instance — would otherwise count twice.

To make a decoration raise an armour piece's protection, put the rating in `statOffsets`. It adds to
that piece's own rating (shown on its info card), so it protects only the body parts the piece
covers. A rating in `pawnStatOffsets` is natural armour instead: it applies to every body part, on
top of whatever is worn (1.7).

Note a factor cannot lift a stat whose base is `0` (`TerrorSource`, `ToxicResistance`, most
resistances); those need an offset.

Pawn requirements (`mustHaveRank`/`mustHaveGene`/`mustHaveGeneOneAmong`/`mustHaveTrait`/
`mustHaveHediff`, plus anything in `requirements`) are re-checked whenever the item
is equipped (`RemoveInvalidDecorations`, via `MeetsPawnRequirements`), so a decoration a pawn no
longer qualifies for is stripped automatically rather than left silently attached.
`mustHaveResearch` is not part of that check — see [Research gating](#research-gating). A
decoration stripped that way costs no work, and its unlock is kept — refitting it once the pawn
qualifies again is free.

A decoration that carries `statOffsets`, `statFactors`, `pawnStatOffsets`, `pawnStatFactors` or
ability grants is automatically classed as an **upgrade** and moves to the Upgrades tab; see
[Upgrades and Work](Upgrades-and-Work#what-counts-as-an-upgrade).

## Armor decorations

`CompDecorative` (`CompProperties_Decorative`) is the comp; `ExtraDecorationDef` is the concrete
decoration def type.

```xml
<ThingDef ParentName="ApparelMakeableBase">
  <defName>BEWH_Apparel_PowerArmor</defName>
  <comps>
    <li Class="Core40k.CompProperties_Decorative">
      <decorativeType>Body</decorativeType>
      <decorations> <!-- decorations attached from the start, no player action needed -->
        <li>BEWH_Deco_PurityScrolls</li>
      </decorations>
    </li>
  </comps>
</ThingDef>

<Core40k.ExtraDecorationDef>
  <defName>BEWH_Deco_ShoulderPad_SkullTrophy</defName>
  <label>skull trophy</label>
  <decorationType>BEWH_DecoCategory_Trinkets</decorationType>
  <iconPath>UI/Decoration/SkullTrophy_Icon</iconPath>
  <drawnTextureIconPath>Things/Decoration/SkullTrophy</drawnTextureIconPath>
  <appliesTo><li>BEWH_Apparel_PowerArmor</li></appliesTo>
  <colourable>true</colourable>
  <colorAmount>2</colorAmount>
  <mustHaveRank>
    <li>BEWH_Rank_Sergeant</li>
  </mustHaveRank>
</Core40k.ExtraDecorationDef>
```

(`BEWH_Deco_ShoulderPad_SkullTrophy` above has no `statOffsets` or abilities, so it stays on the
Decoration tab. Add either and it moves to the Upgrades tab.)

Fields that only exist on armor decorations:

| Field | Where | Meaning |
|---|---|---|
| `decorativeType` | comp property | `Body` or `Head`: which `PawnRenderNode` the decorations attach to (`PawnRenderNodeWorker_AttachmentExtraDecorationBody` / `...Head`) |
| `drawInHeadSpace` | `ExtraDecorationDef` | Parents the decoration to the head node instead of the body, even on body armor |
| `decoSizeMatchesThingSize` | `ExtraDecorationDef` | Still parsed, but not read by the 1.7 build |
| `defaultShowRotation` | `ExtraDecorationDef` | Which facings it renders on by default |
| `appliesToBodyTypes` | `ExtraDecorationDef` | The body types the decoration has textures for. Rarely needed on 1.7 and restricts nothing, see [Textures and masks](#textures-and-masks) |
| `apparelSpecificDrawData` | `ExtraDecorationDef` | Per-armor placement, see [below](#per-armor-placement) |

There is also `PawnRenderNodeWorker_AttachmentShoulderPad` and
`PawnRenderNodeWorker_AttachmentBackpack` for the two most common armor decoration slots.

### Textures and masks

Facings follow the usual `_north`/`_east`/`_south`/`_west` convention on `drawnTextureIconPath`:

| Texture | File name |
|---|---|
| Same for every body | `SkullTrophy_south.png` |
| Per body type | `SkullTrophy_Male_south.png`, `SkullTrophy_Hulk_south.png`, ... |
| Default mask (1.7) | The texture's name plus `m`: `SkullTrophy_southm.png`, `SkullTrophy_Hulk_southm.png` |
| Default mask, older name (1.6 and 1.7) | `SkullTrophy_mask_south.png`, `SkullTrophy_Hulk_mask_south.png` |

- (1.7) Body-typed textures are detected on `Body` armor when there is no plain `SkullTrophy_south`
  art. A body type without its own art uses the closest one that has some. A single
  `SkullTrophy.png` next to them is ignored.
- `appliesToBodyTypes` lists the body types with art by hand. It is needed on 1.6, which detects
  nothing, and on 1.7 when a decoration has both plain and body-typed art. It does not limit who can
  wear the decoration (1.7); for that, use `PawnRequirement_BodyType` in
  [`requirements`](Requirements).
- (1.7) If both mask names exist, the older `_mask` one is used. Art that 1.6 also loads must use the
  older name. A `MaskDef`'s `maskPath` never gets an `m`: `<maskPath>_south.png`.

```xml
<requirements>
  <li Class="Core40k.PawnRequirement_BodyType">
    <bodyTypes>
      <li>Male</li>
      <li>Hulk</li>
    </bodyTypes>
  </li>
</requirements>
```

### When a decoration draws

A decoration only draws while the apparel it sits on draws.
`PawnRenderNode_AttachmentExtraDecoration.HostApparelNodes` resolves (lazily, on first draw) every
render node in the tree whose `apparel` is the decoration's host, and
`PawnRenderNodeWorker_AttachmentExtraDecoration.HostApparelVisible` hides the decoration unless at
least one of those nodes passes its own `Worker.CanDrawNow` and every `SubWorker.CanDrawNowSub`.

That is the same check vanilla runs on the apparel node itself, so anything that hides a helmet or
armour through its worker (hide-hat mods, hair-under-hat mods, "hats only on map", beds) hides its
decorations with it. Apparel with no render node at all (no worn graphic) falls back to
`PawnRenderNodeWorker_Apparel_Head.HeadgearVisible` for head decorations.

### Per-armor placement

`apparelSpecificDrawData` (`Dictionary<string, DecorationDrawData>`, `ExtraDecorationDef` only) adds
an offset, layer and scale per host armor defName on top of `drawData`, per facing, exactly like the
per-item precision data. Use it when one decoration should sit differently on different armors
without duplicating the def. Offsets add, layers add, scales multiply.

The Debug copy button in the precision tab (dev mode) exports a ready-to-paste entry for the armor
being edited, preceded by an XML comment naming the decoration the entry belongs on. For weapon
decorations it exports a `weaponSpecificDrawData` entry keyed by the weapon's defName, with the same
comment.

```xml
<apparelSpecificDrawData>
  <li>
    <key>BEWH_TerminatorArmor</key>
    <value>
      <dataSouth><offset>(0, 0, 0.14)</offset></dataSouth>
      <dataEast><offset>(0.28, 0, 0.14)</offset><layer>-10</layer><scale>1.1</scale></dataEast>
    </value>
  </li>
</apparelSpecificDrawData>
```

### Glowing decorations

**(1.7)** `glowChannels` (`ExtraDecorationDef` only) lists the mask channels that can light up.
`Colour`, `ColourTwo` and `ColourThree` are the mask's red, green and blue, so a decoration needs no
extra textures: the areas its mask already paints are what glows.

```xml
<glowChannels>
  <li>ColourTwo</li>
  <li>ColourThree</li>
</glowChannels>
```

A decoration with `glowChannels` gets a `Glow: On/Off` button under its icon in the Decoration tab.
It starts off, is saved with the item (`DecorationSettings.GlowEnabled`, set through
`CompDecorativeBase.SetDecorationGlow`) and is kept in presets. In a `DecorationPresetDef` entry,
set it with `<glowEnabled>true</glowEnabled>`.

While it is on, the lit channels stay bright in the dark. They are also drawn brighter than their
painted colour, with a slightly whiter centre and a soft halo a few texels wide, so the glow still
shows in daylight and in the customization preview (portraits have no light overlay). The halo
stays inside the decoration's own texture area, so leave a few pixels of empty space around lit
parts that sit at the edge of the texture.

For light that isn't part of the painted art, such as a beam or a large glow, use a separate
decoration with the `TransparentPostLight` shader instead.

**How it renders.** The light overlay draws at render queue 3100, and a shader's queue covers its
whole draw, so one shader cannot have part of a texture on each side of it. The decoration
therefore draws twice: as normal, then again through `BEWH_GlowThreeColor` (queue 3150,
`1.7/Shaders/BEWH_GlowThreeColor.frag.glsl`), which shows only the lit channels. Channels that are
not lit reach the shader as `_DrawColor`/`_DrawColorTwo`/`_DrawColorThree` with zero alpha. The
second draw is a render node on the same decoration with `isGlowPass` set, so it shares the flip,
`drawData`, `apparelSpecificDrawData`, precision offsets and visibility. It also draws on outfit
stands and on unworn armour.

### Extra apparel layers

`extraApparelLayers` makes a decoration take up apparel layers the item doesn't have on its own. An
armour decoration that claims the `BEWH_Shield` layer, for instance, stops a [shield](Shields) being
worn with that armour while it's fitted (as long as the two cover overlapping body parts, see below).

```xml
<Core40k.ExtraDecorationDef>
  <defName>BEWH_Deco_PowerArmor_HeavyGauntlets</defName>
  <label>heavy gauntlets</label>
  <appliesTo><li>BEWH_Apparel_PowerArmor</li></appliesTo>
  <!-- ... -->
  <extraApparelLayers>
    <li>BEWH_Shield</li>
  </extraApparelLayers>
</Core40k.ExtraDecorationDef>
```

**How a conflict is decided.** Two pieces of apparel clash through extra layers when all of these
are true:

- They can be worn together by vanilla's own rules (they don't share a layer from their defs).
- One piece's extra layers overlap the other's layers (def or extra).
- Their body part groups interfere, by the same check vanilla uses (`GetInterferingBodyPartGroups`).

Layers the item already has from its def are ignored, and the field does nothing on weapons. An
item's extra layers are the union of every fitted decoration's `extraApparelLayers`, and are worked
out from the fitted decorations each time they change, so nothing new is saved.

**What happens in game.**

| Situation | Result |
|---|---|
| A pawn puts on apparel that clashes with something worn | The new piece wins, as in vanilla. The worn piece is dropped (forbidden if the pawn is hostile to the player), moved to the inventory when the pawn isn't on a map, or destroyed if neither works |
| A pawn is generated (raiders, starting pawns) | Clashing pieces are destroyed rather than dropped. A piece *without* extra layers never displaces one *with* them; it's the one removed instead |
| A decoration with extra layers is fitted to worn apparel (at the station, applied instantly, or with `ForceAddDecoration`) | Worn pieces it now clashes with are taken off. A locked piece is never taken off: the item holding the extra layer comes off instead |
| Picking a decoration in the Decoration/Upgrades tab | The tooltip lists in red what fitting it will take off. If that includes locked apparel, the decoration is blocked with "Would take off locked apparel" |
| Outfit auto-equip (`JobGiver_OptimizeApparel`) | Scores the clash like a vanilla replacement: the displaced pieces' scores are subtracted, and a piece that would displace locked or forced apparel is never picked |
| The "Wear" float menu | The vanilla "will replace" and locked-apparel warnings include clashes through extra layers |
| Outfit stands | A stand won't take apparel that clashes with what it holds; adding one anyway drops the clashing piece next to the stand. Swapping with a stand takes off worn pieces that clash with the incoming ones and skips stand pieces that would clash with locked apparel |

**Where it shows.** The decoration's tooltip has an "Also occupies apparel layer: …" line, and an
item with any extra layers shows **Additional layers** in the Apparel section of its info card.

**Cost.** Every patch exits straight away unless at least one loaded `DecorationDef` sets
`extraApparelLayers`, so a modlist that doesn't use it pays nothing.

`ConfigErrors` reports a null entry in the list (usually a misspelt layer defName). The logic is in
`ApparelLayerConflictUtility`, the patches in `HarmonyPatch_ExtraApparelLayers.cs`.

### Unequipped armor (ground, shelves, carried)

Framework armor that is not being worn is rendered by `GroundDecorationRenderer` instead of the
vanilla item icon. By default the item shows its **worn south texture** in its current colours,
with its decorations laid out exactly as on a pawn (positions, layers, flips and per-item draw
data all carry over), scaled uniformly from the 1.5 pawn mesh to `groundDrawSize`.

- Spawned items are printed into the map mesh once (via `PostPrintOnto`) and only re-printed when
  the cell is dirtied, which every appearance change already does, so there is no per-frame cost.
- Carried items draw per frame through `DrawAt`.
- UI icons are untouched and keep the `graphicData` icon.
- Outfit stands have their own renderer (`OutfitStandDecorationRenderer`) and are unaffected.

`CompProperties_Decorative` fields for the unworn look:

| Field | Default | Effect |
|---|---|---|
| `groundDrawSize` | `1.2` | Size, in cells, of the 1.5 pawn frame on the ground. Scales base, nodes and decorations together. |
| `drawRenderNodesOnGround` | `false` | Also draws the armor's own render nodes, such as the framework's backpack one. A `PawnRenderNodeWorker` that doesn't guard against a null pawn may throw errors here. |
| `useIconOnGround` | `false` | Keep the vanilla item icon and map decorations onto it proportionally instead. The icon is usually a different drawing from the worn texture, so expect to tune `groundDecorationOffset` (icon-space `Vector3`) and `groundDecorationScale` (`float`) per armor. |
| `drawDecorationsOnGround` | `true` | Set `false` to draw the base look without decorations. |

`ExtraDecorationDef.showOnGround` (default `true`) hides a single decoration on unworn items. Body
decorations with `drawInHeadSpace` are never drawn on the ground, since the item has no head to
sit on. Decorations whose `defaultShowRotation` does not include `South` are skipped.

If the worn graphic cannot be resolved (no `wornGraphicPath`), the item falls back to icon mode.
The whole feature is gated by the *Show decorations on unequipped armour and weapons* mod setting.

Weapon decorations are drawn on unequipped weapons too, with no extra fields: a weapon's ground
texture is its held texture, so the held placement applies unchanged (plus the item's ground
rotation, including the shelf rotation).

## Weapon decorations

`CompWeaponDecoration` (`CompProperties_WeaponDecoration`) is the comp; `WeaponDecorationDef` is
the concrete decoration def type. It adds two fields beyond the shared base:

| Field | Type | Meaning |
|---|---|---|
| `layerPlacement` | `float` | Draw layer relative to the weapon sprite |
| `weaponSpecificDrawData` | `Dictionary<string, DrawData>` | Per-hostweapon-defName offset/scale/layer override, for decorations that need different placement on different weapon models |
| `verbModifier` | `VerbModifier` | Flat additions to the host weapon's ranged verb — see below |

```xml
<Core40k.WeaponDecorationDef>
  <defName>BEWH_Deco_RedDotSight</defName>
  <label>red dot sight</label>
  <decorationType>BEWH_DecoCategory_Sights</decorationType>
  <iconPath>UI/Decoration/RedDot_Icon</iconPath>
  <drawnTextureIconPath>Things/Decoration/RedDot</drawnTextureIconPath>
  <layerPlacement>2</layerPlacement>
  <verbModifier>
    <additionalWarmupTime>-0.15</additionalWarmupTime>
  </verbModifier>
</Core40k.WeaponDecorationDef>
```

`VerbModifier` (`additionalBurstShotCount`, `additionalRange`, `additionalWarmupTime`) is applied
through postfixes on the weapon's `Verb.BurstShotCount`/`EffectiveRange`/`WarmupTime` getters
(`HarmonyPatch_Increase*FromVarious`) — ranged verbs only; melee tool verbs are explicitly
excluded so a decoration's ranged-only modifier can't leak onto a bash/stab attack.

### Decorations that grant melee tools or ranged verbs

A `WeaponDecorationDef` can also add whole new `Tool`s (melee attacks — a bayonet, a spiked grip)
or `VerbProperties` (an extra ranged verb — an underbarrel launcher) to whatever weapon it's
attached to, and suppress tools/verbs the host weapon already has:

```xml
<Core40k.WeaponDecorationDef>
  <defName>BEWH_Deco_Bayonet</defName>
  <label>bayonet</label>
  <decorationType>BEWH_DecoCategory_Misc</decorationType>
  <iconPath>Things/Decoration/Weapon/Bayonet_Icon</iconPath>
  <drawnTextureIconPath>Things/Decoration/Weapon/Bayonet</drawnTextureIconPath>
  <layerPlacement>2</layerPlacement>

  <!-- Melee attack granted to whatever weapon this is fitted to. Same shape as ThingDef.tools. -->
  <tools>
    <li>
      <label>bayonet</label>
      <capacities><li>Stab</li></capacities>
      <power>14</power>
      <cooldownTime>1.8</cooldownTime>
      <armorPenetration>0.20</armorPenetration>
    </li>
  </tools>

  <!-- Optional: matches Tool.id or Tool.label on the host weapon. Vanilla guns use
       "grip", "barrel" and "stock". -->
  <disablesWeaponTools>
    <li>barrel</li>
  </disablesWeaponTools>
</Core40k.WeaponDecorationDef>
```

```xml
<Core40k.WeaponDecorationDef>
  <defName>BEWH_Deco_UnderbarrelLauncher</defName>
  <label>underbarrel grenade launcher</label>
  <!-- ...graphics as above... -->
  <verbs>
    <li>
      <label>fire grenade</label>
      <verbClass>Verb_LaunchProjectile</verbClass>
      <hasStandardCommand>true</hasStandardCommand> <!-- needed for its own gizmo -->
      <defaultProjectile>Bullet_Frag</defaultProjectile>
      <warmupTime>1.5</warmupTime>
      <range>18</range>
      <soundCast>Mortar_LaunchA</soundCast>
      <targetParams><canTargetLocations>true</canTargetLocations></targetParams>
    </li>
  </verbs>
</Core40k.WeaponDecorationDef>
```

Other fields: `disablesWeaponVerbs` (matches `VerbProperties.label`) and `disablesAllWeaponTools`
(bool). Notes worth knowing before relying on this:

- **Tool ids are namespaced** to `defName + "_" + index` so a decoration's tools can't collide
  with the host weapon's own tool ids.
- **Ordering is by decoration defName**, and decoration verbs always come after the weapon's own
  verbs, so the weapon's own primary verb is never displaced; `isPrimary` is force-set `false` on
  every decoration verb regardless of its XML value.
- **Tools are copied per weapon**, not shared def-level instances — safe for mods (e.g.
  `Comp_ForceWeapon`, see [Comps and Abilities](Comps-and-Abilities)) that mutate a weapon's
  own `Tool.extraMeleeDamages` at runtime.
- **Melee DPS / Armor Penetration on the info card do not include decoration tools** — those
  vanilla stat workers read `ThingDef.tools` directly and can't see per-weapon-instance
  decorations. `CompWeaponDecoration.SpecialDisplayStats` instead adds an **"Added melee
  attacks"** entry listing each granted tool's damage/AP/cooldown.
- **Extra ranged verbs are player-driven only** (gizmo / explicit force-attack order) — pawn
  combat AI always picks the weapon's own primary verb, so an underbarrel launcher won't fire
  itself.
- Changing decorations mid-combat rebuilds the weapon's whole verb list, resetting any in-progress
  cooldown/warmup on that weapon. In practice decorations are only changed at a styling station,
  so this isn't user-visible.

## Presets

`DecorationPreset`/`DecorationPresetDef` and the older, apparel-specific
`ExtraDecorationPreset`/`ExtraDecorationPresetDef` both store a named set of decorations (with
their colours/flip state/mask) that can be saved from the customization tab
(`Dialog_EditExtraDecorationPresets`) and re-applied in one click, or assigned as a pawnkind's
default via `DefModExtension_PawnKindCustomization.extraDecorationPreset` (see
[Customization Framework](Customization-Framework#applying-default-looks-per-pawnkindfaction)).

- A preset loaded by the player queues purchases for anything in it that isn't unlocked on that
  item yet, and the whole bill is confirmed on Accept.
- Decorations in it the pawn doesn't meet the requirements for (research included) are skipped,
  with one message listing them.
- A preset applied during pawn generation is always free.
- Presets replace the item's whole decoration set, cosmetic pieces and upgrades alike — unlike the
  per-tab **Remove All** button, which only clears what the tab it was pressed on is showing.
