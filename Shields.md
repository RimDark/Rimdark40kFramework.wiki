# Shields

Physical shields: a slab of plasteel strapped to the arm, worn as apparel on its own layer so the
pawn keeps their weapon. Whether a shield stops a hit depends on where the hit comes from (front,
side or back), what it is (melee, ranged, explosive, how much it penetrates), and how good the
wearer is with a shield (the `BEWH_ShieldProficiency` stat). A hit that isn't blocked can still be
reduced, per zone.

These are not vanilla shield belts (`RimWorld.CompShield`). The two work together: a shield belt
gets the hit first, and the physical shield only sees what got through.

The framework ships the layer, the stat and the comp. It ships no shields.

## Making a shield

```xml
<ThingDef ParentName="ApparelBase">
  <defName>BEWH_CombatShield</defName>
  <label>combat shield</label>
  <description>A heavy shield of layered plasteel.</description>
  <graphicData>
    <texPath>Things/Apparel/CombatShield/CombatShield</texPath>
    <graphicClass>Graphic_Single</graphicClass>
  </graphicData>
  <statBases>
    <MaxHitPoints>200</MaxHitPoints>
    <Mass>6</Mass>
    <ArmorRating_Sharp>0.4</ArmorRating_Sharp>
    <ArmorRating_Blunt>0.2</ArmorRating_Blunt>
  </statBases>
  <equippedStatOffsets>
    <MoveSpeed>-0.15</MoveSpeed>
  </equippedStatOffsets>
  <apparel>
    <layers>
      <li>BEWH_Shield</li>
    </layers>
    <bodyPartGroups>
      <li>Arms</li>
    </bodyPartGroups>
    <useDeflectMetalEffect>true</useDeflectMetalEffect>
    <renderNodeProperties>
      <li Class="Core40k.PawnRenderNodePropertiesMultiColor">
        <nodeClass>Core40k.PawnRenderNode_FlagEdit</nodeClass>
        <workerClass>Core40k.PawnRenderNodeWorker_Shield</workerClass>
        <texPath>Things/Apparel/CombatShield/CombatShieldWorn</texPath>
        <parentTagDef>Body</parentTagDef>
        <drawData>
          <defaultData>
            <layer>65</layer>
            <offset>(0.22, 0, -0.05)</offset>
          </defaultData>
          <dataNorth>
            <layer>-5</layer>
            <offset>(-0.22, 0, -0.05)</offset>
          </dataNorth>
          <dataWest>
            <offset>(-0.08, 0, -0.05)</offset>
          </dataWest>
          <dataEast>
            <layer>-5</layer>
          </dataEast>
        </drawData>
      </li>
    </renderNodeProperties>
  </apparel>
  <comps>
    <li Class="Core40k.CompProperties_MultiColor">
      <colorMaskAmount>3</colorMaskAmount>
    </li>
    <li Class="Core40k.CompProperties_PhysicalShield">
      <frontArcDegrees>120</frontArcDegrees>
      <frontBlockChance>0.45</frontBlockChance>
      <frontDamageFactor>0.8</frontDamageFactor>
      <sideBlockChance>0.20</sideBlockChance>
      <meleeFactor>1.15</meleeFactor>
    </li>
  </comps>
  <modExtensions>
    <li Class="Core40k.DefModExtension_TextureFlags" />
  </modExtensions>
</ThingDef>
```

What matters:

- **It must be apparel on the `BEWH_Shield` layer.** `ConfigErrors` complains otherwise. Vanilla only
  checks body-part overlap between apparel that shares a layer, so a shield conflicts with other
  shields and nothing else: power armour, gauntlets, belts and backpacks are unaffected.
- **`bodyPartGroups` = `Arms`** is the sensible choice. The shield's own `ArmorRating_*` stats then
  also protect the arms through vanilla armour, like any other apparel on the arms.
- **The weapon slot is untouched.** Any weapon works alongside a shield, including two-handed ones
  and Dual Wield off-hands. The framework does not check for two-handed weapons yet.
- **Encumbrance** (slower movement, worse aim) is plain `equippedStatOffsets` on the shield.
- Only the first worn apparel carrying `Comp_PhysicalShield` is used. Since shields share a layer,
  a pawn can't normally wear two anyway.

## Fields

All on `CompProperties_PhysicalShield`.

**Zones**

| Field | Default | Meaning |
|---|---|---|
| `frontArcDegrees` | `90` | Width of the front zone, centred on the pawn's facing |
| `backArcDegrees` | `90` | Width of the back zone, centred behind the pawn. The sides get whatever is left. `front + back` must be ≤ 360 |
| `frontBlockChance` | `0.40` | Base chance to stop a hit from the front outright |
| `sideBlockChance` | `0.15` | Same, from either side |
| `backBlockChance` | `0` | Same, from behind |
| `frontDamageFactor` | `1` | Damage multiplier for an *unblocked* hit from the front. `1` = no reduction, `0.6` = 40% less |
| `sideDamageFactor` | `1` | Same, sides |
| `backDamageFactor` | `1` | Same, back |
| `shieldOnLeft` | `true` | Which arm holds the shield. The other side is the weapon-arm side |
| `offSideFactor` | `1` | Scales side protection on the weapon-arm side. `1` = symmetric, `0.5` = half |

**What it can stop**

| Field | Default | Meaning |
|---|---|---|
| `meleeFactor` | `1` | Multiplier on block chance against melee |
| `rangedFactor` | `1` | Multiplier on block chance against ranged attacks and explosions |
| `blocksExplosions` | `false` | Explosions ignore the shield entirely (no block, no reduction) unless this is set |
| `neverBlocks` | — | `DamageDef`s the shield ignores entirely |
| `shieldArmorRating` | `0.4` | Armour penetration the shield shrugs off. Each point of penetration above this is subtracted from the block chance |
| `maxBlockChance` | `0.9` | Hard cap on the final block chance |

**Readiness and activity**

| Field | Default | Meaning |
|---|---|---|
| `undraftedFactor` | `0.5` | Multiplier on block chance when the wearer isn't [ready](#when-a-shield-works) |
| `blockCooldownTicks` | `20` | After a block, no further block rolls for this long. Damage reduction still applies |
| `requiresManipulation` | `true` | The shield is inactive if the wearer can't manipulate |
| `hideWhenInactive` | `false` | Hide the worn graphic while the wearer is downed or asleep |

**Wear, skill and feedback**

| Field | Default | Meaning |
|---|---|---|
| `hitPointLossFactor` | `0.25` | A block costs the shield `blocked damage × this` hit points (vanilla armour's own factor). Only if the def `useHitPoints` |
| `minHitPointLoss` | `1` | Minimum hit points lost per block |
| `blockSkillXp` | `50` | Melee XP the wearer gains per block. `0` turns it off. The cooldown stops a volley from farming it |
| `blockEffecter` | — | Effecter played on a block. Unset = vanilla's deflect effect (metal if the def sets `useDeflectMetalEffect`) |
| `showBlockText` | `true` | Throw a "Blocked" text mote on a block |

## Zones

The direction of the attacker is compared with the direction the pawn faces. The angle between
them (−180° to 180°) picks a zone:

```
                 front  (|angle| ≤ frontArcDegrees / 2)
        side  ┌──────────────┐  side
              │     pawn     │
              └──────────────┘
                 back   (|angle| ≥ 180 − backArcDegrees / 2)
```

With the defaults (90/90) the four quadrants are equal. Widen the front to 150 for a tower shield,
narrow it to 60 for a buckler. Pawns face one of four directions, and a drafted pawn turns toward
what it is fighting, so a shield line facing the enemy takes hits in front, a pawn crossing open
ground takes them in the side, and a fleeing one takes them in the back.

Where the attack comes from:

1. **Explosions**: the direction of the blast.
2. **The attacker is on the same map**: the attacker's position.
3. **The attacker exists but isn't on the map**: the direction the projectile or blow came from.
4. **No attacker at all**: the shield does nothing for that hit.

An attacker in the same cell counts as the front.

**Weapon-arm side.** With `shieldOnLeft` the right side is the weapon-arm side (and the other way
round). On that side, block chance is multiplied by `offSideFactor` and the damage reduction is
scaled to `1 − (1 − sideDamageFactor) × offSideFactor`. Front and back are unaffected.

## The block roll

For each hit that reaches the shield:

```
chance  = zone block chance            (× offSideFactor on the weapon-arm side)
chance *= meleeFactor or rangedFactor  (explosions count as ranged)
chance *= wearer's shield proficiency
chance *= undraftedFactor              (only if the wearer isn't ready)
chance -= max(0, armour penetration − shieldArmorRating)
chance  = clamp(chance, 0, maxBlockChance)
```

Proficiency multiplies, penetration subtracts afterwards, so a veteran still has a hard time
against a plasma bolt. A zone with a block chance of 0 skips the roll.

- **Blocked**: the hit is absorbed completely. The shield goes on cooldown, the wearer gains
  `blockSkillXp` Melee XP, the shield loses hit points, and the deflect effect and "Blocked" mote
  play.
- **Not blocked** (or on cooldown): the damage is multiplied by the zone's damage factor, if it's
  below 1. This happens **before armour**, so the reduced hit is then reduced again by armour as
  usual.

Worked example, the shield above, wearer with Melee 12 and healthy arms and eyes (proficiency
106%), drafted, attacked from the front:

- Melee blow, penetration 0.15: `0.45 × 1.15 × 1.06 = 55%`.
- Bullet, penetration 0.60: `0.45 × 1 × 1.06 − (0.60 − 0.40) = 28%`.
- Either one, if not blocked: 20% less damage before armour.

### What the shield ignores

The shield doesn't act at all on: hits a shield belt or other apparel already absorbed, damage that
ignores armour, damage whose `DamageDef` sets `ignoreShields`, damage that doesn't count as
external violence, roof collapses, explosions unless
`blocksExplosions`, and anything listed in `neverBlocks`.

## When a shield works

**Active.** A shield does nothing while the wearer is downed, asleep, or (with
`requiresManipulation`) unable to manipulate. It's still worn; it just doesn't count.

**Ready.** An active shield blocks at full chance when the wearer is:

- drafted, or
- not player-controlled (raiders, visitors and other pawns with no draft controller), or
- currently attacking in melee or attacking a target on their own.

Otherwise (a colonist going about their work) the chance is multiplied by `undraftedFactor`.

## Shield proficiency

`BEWH_ShieldProficiency` is a pawn stat, default 100%, range 0–300%, in its own **Shield** stat
category (pawns only). It multiplies **block chance only**; zone widths and damage reduction belong
to the shield.

| Source | Effect |
|---|---|
| Melee skill | 70% at level 0, +3% per level (100% at 10, 130% at 20). Not required, so a pawn incapable of violence just blocks badly |
| Manipulation | Weight 0.8, can go up to 120% |
| Sight | Weight 0.5, capped at 100%, small defects ignored |
| No skills (mechanoids etc.) | Neutral |

Anything that adds stat offsets or factors moves it: [ranks](Rank-System), [devotion](Devotion-System)
tiers, genes, traits, hediffs, implants, [gene variants](Gene-Customization),
[apparel set bonuses](Apparel-Set-Bonuses), or `equippedStatOffsets` on the shield itself (an
easier-to-handle shield).

The stat's explanation on the pawn's info card names the worn shield (with a link), or says no
shield is worn, and says why the shield is currently unusable if it is.

## Info card

The shield's own info card has a **Shield** section listing its block chance per zone, damage
reduction per zone (only if any zone reduces damage), the front and back arc widths, the weapon-arm,
melee and ranged multipliers (only when not 1), its armour rating, the block cap, and whether it
blocks explosions.

## Rendering

Give the shield its own render node with `Core40k.PawnRenderNodeWorker_Shield` as the worker:

- It's drawn on all four rotations and follows the same visibility rules as the framework's
  backpacks (hidden in beds that hide the body, and so on).
- Outside combat the shield isn't drawn, unless the **Always show worn shields**
  [mod setting](Mod-Settings#main-tab-modsettingtab_coremain) is on. It's drawn while the wearer is
  drafted, attacking in melee or attacking a target, whenever vanilla would draw their weapon
  openly (raiders on an assault, for example), and for 10 seconds (600 ticks) after they are hit by
  anything the shield checks. This is only about drawing: a hidden shield still blocks.
- With `hideWhenInactive` it is also hidden while the wearer is downed or asleep.
- Layers and offsets per rotation go in `drawData`. In the example the shield is in front of the
  body facing south and west, and behind it facing north and east. Vanilla mirrors east and west
  **offsets** (set one and the other uses it with x flipped) but not layers, so east still needs
  its own layer. The numbers are placeholders; tune them to your texture.
- `Core40k.PawnRenderNode_FlagEdit` only uses the framework's [multi-colour](Customization-Framework#multi-colour-recolouring)
  rendering (with masks and texture flags) when the def carries a `DefModExtension_TextureFlags`
  (an empty one is enough, as in the example) or when an
  [alternate base texture](Customization-Framework#alternate-base-textures) is selected on the
  shield. With an alternate selected, the node draws the alternate's `drawnTextureIconPath` instead
  of its own `texPath`. Otherwise the node falls back to vanilla rendering with the node's own
  shader and colour.

**Outfit stands** show a shield in the armour's colours on all four rotations, as long as the
shield has `CompProperties_MultiColor` and its render node has a `texPath`.

**On the ground** (with the [decoration ground renderer](Decorations#unequipped-armor-ground-shelves-carried)),
`drawRenderNodesOnGround` only draws backpack nodes, not shields.

## Debugging

- `ConfigErrors` at load: the comp is on something that isn't apparel or isn't on `BEWH_Shield`,
  arcs are negative or add up to more than 360, or a block chance is outside 0–1.
- With **dev mode and god mode** on, select a pawn wearing a shield to see its zones drawn around
  it: green lines are the edges of the front, red the edges of the back, cyan points to the shield
  arm.

## Save compatibility

Additive. The comp saves one value (the tick of the last block). The "recently attacked" timer for combat visibility isn't saved, so after loading a save the shield of a pawn out of combat starts hidden. Adding a shield comp to a def
that's already in a save is safe, and removing the content just removes the shields.

## Code reference

| Type | Role |
|---|---|
| `CompProperties_PhysicalShield` / `Comp_PhysicalShield` | The shield's settings, cooldown, block effects, combat visibility, info card entries, debug overlay |
| `ShieldUtils` | Finding the worn shield, active/ready checks, attack direction, block chance, `TryApplyShield`, `ShouldShowShield` |
| `HarmonyPatch_ShieldPreApplyDamage` | Postfix on `Pawn.PreApplyDamage` that calls `ShieldUtils.TryApplyShield` |
| `StatPart_ShieldProficiency` | The worn-shield line in the proficiency explanation (doesn't change the value) |
| `StatWorker_Shields` | Keeps the Shield stat category to pawns |
| `PawnRenderNodeWorker_Shield` | Render worker for worn shields |
| `Core40kDefOf.BEWH_Shield`, `BEWH_ShieldProficiency`, `BEWH_Shields` | The layer, the stat, the stat category |

Translation keys are under `BEWH.Framework.Shield.*`.
