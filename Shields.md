# Shields

Physical shields: a slab of plasteel strapped to the arm, worn as apparel on its own layer so the
pawn keeps their weapon. Whether a shield stops a hit depends on what it is (melee or ranged, each
with its own block chance, and how much it penetrates), where it comes from (front, side or back),
and how good the wearer is with a shield (the `BEWH_ShieldProficiency` stat). A hit is either
blocked completely or goes through untouched.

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
      <meleeBlockChance>0.5</meleeBlockChance>
      <rangedBlockChance>0.45</rangedBlockChance>
      <sideBlockFactor>0.45</sideBlockFactor>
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

**Block chances**

| Field | Default | Meaning |
|---|---|---|
| `meleeBlockChance` | `0.40` | Base chance to block a melee hit outright |
| `rangedBlockChance` | `0.40` | Base chance to block a ranged hit outright. Explosions count as ranged |

**Zones**

| Field | Default | Meaning |
|---|---|---|
| `frontArcDegrees` | `90` | Width of the front zone, centred on the pawn's facing |
| `backArcDegrees` | `90` | Width of the back zone, centred behind the pawn. The sides get whatever is left. `front + back` must be ≤ 360 |
| `frontBlockFactor` | `1` | Multiplier on either block chance for hits from the front |
| `sideBlockFactor` | `0.4` | Same, from either side |
| `backBlockFactor` | `0` | Same, from behind |
| `shieldOnLeft` | `true` | Which arm holds the shield. The other side is the weapon-arm side |
| `offSideFactor` | `1` | Scales side protection on the weapon-arm side. `1` = symmetric, `0.5` = half |

**What it can stop**

| Field | Default | Meaning |
|---|---|---|
| `blocksExplosions` | `false` | Explosions ignore the shield entirely unless this is set |
| `neverBlocks` | — | `DamageDef`s the shield ignores entirely |
| `shieldArmorRating` | `0.4` | Armour penetration the shield shrugs off. Each point of penetration above this is subtracted from the block chance |
| `maxBlockChance` | `0.9` | Hard cap on the final block chance |

**Readiness and activity**

| Field | Default | Meaning |
|---|---|---|
| `undraftedFactor` | `0.5` | Multiplier on block chance when the wearer isn't [ready](#when-a-shield-works) |
| `blockCooldownTicks` | `20` | After a block, no further block rolls for this long |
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
round). On that side, the block chance is also multiplied by `offSideFactor`. Front and back are
unaffected.

## The block roll

For each hit that reaches the shield:

```
chance  = meleeBlockChance or rangedBlockChance   (explosions count as ranged)
chance *= zone block factor                       (× offSideFactor on the weapon-arm side)
chance *= wearer's shield proficiency
chance *= undraftedFactor              (only if the wearer isn't ready)
chance -= max(0, armour penetration − shieldArmorRating)
chance  = clamp(chance, 0, maxBlockChance)
```

Proficiency multiplies, penetration subtracts afterwards, so a veteran still has a hard time
against a plasma bolt. A zone with a block chance of 0 skips the roll.

- **Blocked**: the hit is absorbed completely, like a shield belt absorbing a bullet: no damage,
  and none of the hit's side effects (an EMP or stun hit doesn't stun). The shield goes on
  cooldown, the wearer gains `blockSkillXp` Melee XP, the shield loses hit points, and the deflect
  effect and "Blocked" mote play.
- **Not blocked** (or on cooldown): the hit goes through untouched, and armour applies as usual.

Worked example, the shield above, wearer with Melee 12 and healthy arms and eyes (proficiency
106%), drafted:

- Melee blow from the front, penetration 0.15: `0.50 × 1 × 1.06 = 53%`.
- Bullet from the front, penetration 0.60: `0.45 × 1 × 1.06 − (0.60 − 0.40) = 28%`.
- Melee blow from the side: `0.50 × 0.45 × 1.06 = 24%`.

### What the shield ignores

The shield doesn't act at all on: hits a shield belt or other apparel already absorbed, damage that
ignores armour, damage whose `DamageDef` sets `ignoreShields`, damage that doesn't count as
external violence, roof collapses, damage with no attacker at all (an exploding battery, say),
explosions unless `blocksExplosions`, and anything listed in `neverBlocks`.

The shield blocks through vanilla's own apparel check, the same one shield belts use. Vanilla asks
worn apparel in layer order and the Belt layer (300) comes before `BEWH_Shield` (310), so a shield
belt always gets the hit first.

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
category (pawns only). It multiplies the melee and ranged block chance; zone widths and factors
belong to the shield.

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

## Shield bash

Three independent options, each set per shield. A shield can use any mix of them.

### Bash attacks in normal melee

Give the shield vanilla `tools` plus `CompProperties_Equippable`. Vanilla puts the melee attacks of
worn apparel with `CompEquippable` into the wearer's melee pool, next to the weapon and body parts.
The framework makes them usable: vanilla never assigns those attacks a caster, so the shield comp
does it on equip and after loading a save.

```xml
<comps>
  <li Class="CompProperties_Equippable" />
  <li Class="Core40k.CompProperties_PhysicalShield"> ... </li>
</comps>
<tools>
  <li>
    <label>shield rim</label>
    <capacities>
      <li>Blunt</li>
    </capacities>
    <power>9</power>
    <cooldownTime>2</cooldownTime>
    <chanceFactor>0.5</chanceFactor>
    <extraMeleeDamages>
      <li>
        <def>Stun</def>
        <amount>2</amount>
      </li>
    </extraMeleeDamages>
  </li>
</tools>
```

- Melee picks between all available attacks by expected damage × `commonality` × the tool's
  `chanceFactor`. Body-part attacks (fists) are cut to 30% of that, shield tools aren't, so they
  compete with the weapon like any weapon tool. `chanceFactor` is the knob.
- A pawn with a gun bashes with the shield instead of punching. A sword-and-board pawn mixes the two.
- `Stun` in `extraMeleeDamages` stuns for `amount × 30` ticks (vanilla), with vanilla's stun
  adaptation so a target can't be stunlocked.
- The shield's attacks count toward the pawn's melee DPS.
- `ConfigErrors` complains if a shield has `tools` but no `CompProperties_Equippable`.
- The attacks don't check whether the shield is [active](#when-a-shield-works). Downed or asleep
  pawns don't melee anyway.

### Shield slam ability

An active ability: the pawn walks up to an enemy and slams it with damage, a knockback and a stun.
The framework ships the effect comp and an abstract base def, `BEWH_ShieldBashBase`. It inherits
vanilla's `AbilityTouchBase`, so the pawn walks into touch range and the target is held still
during the short windup. It is drafted-only, hostile, needs a pawn capable of violence, and has a
15-second cooldown. Make a concrete def and grant it through the shield's `apparel.abilities`:

```xml
<AbilityDef ParentName="BEWH_ShieldBashBase">
  <defName>BEWH_ShieldSlam</defName>
  <label>shield slam</label>
  <description>Slam the shield into an adjacent enemy, knocking them back and leaving them dazed.</description>
  <iconPath>UI/Abilities/ShieldSlam</iconPath>
  <comps>
    <li Class="Core40k.CompProperties_AbilityShieldBash">
      <damageAmount>10</damageAmount>
      <scaleStat>BEWH_ShieldProficiency</scaleStat>
      <stunTicks>120</stunTicks>
      <knockbackCells>2</knockbackCells>
      <impactDamage>5</impactDamage>
    </li>
  </comps>
</AbilityDef>

<!-- on the shield -->
<apparel>
  <abilities>
    <li>BEWH_ShieldSlam</li>
  </abilities>
</apparel>
```

| Field | Default | Meaning |
|---|---|---|
| `damageDef` | `Blunt` | Damage type |
| `damageAmount` | `8` | Damage dealt. `0` = no damage |
| `armorPenetration` | `-1` | `-1` = vanilla melee default (`damage × 0.015`) |
| `scaleStat` | — | Caster stat the damage is multiplied by, e.g. `BEWH_ShieldProficiency` |
| `scaleFactor` | `1` | Extra multiplier on `scaleStat` |
| `stunTicks` | `90` | Stun on the target. `0` = none |
| `knockbackCells` | `1` | How far the target is pushed straight away from the caster. `0` = none |
| `maxKnockbackBodySize` | `1.5` | Targets bigger than this aren't pushed, only damaged and stunned |
| `impactDamage` | `0` | Extra blunt damage if the push is stopped by a wall, a pawn or the map edge |
| `impactFleck` / `impactSound` | — | Optional feedback at the target |

Order: damage, then knockback, then stun. The knockback stops before any cell that isn't standable
or already holds a pawn, and doesn't cut wall corners diagonally. The target slides there over a
few frames and its current job ends. Pawns in a bed aren't pushed.

The gizmo is disabled, with the reason, when no shield is worn or the shield is
[inactive](#when-a-shield-works). The slam itself can be blocked by the target's own shield. NPCs
don't use the ability.

### Counter-bash

A blocked melee hit can stagger the attacker. All fields are on `CompProperties_PhysicalShield`.

| Field | Default | Meaning |
|---|---|---|
| `counterBashChance` | `0` | Base chance per blocked melee hit. `0` = off. Multiplied by the wearer's shield proficiency, capped at 100% |
| `counterBashStunTicks` | `60` | Stun on the attacker |
| `counterBashDamage` | `0` | Damage to the attacker. `0` = none |
| `counterBashDamageDef` | `Blunt` | Damage type |
| `counterBashArmorPenetration` | `-1` | `-1` = vanilla melee default |
| `counterBashKnockbackCells` | `0` | Push the attacker away |
| `counterBashMaxKnockbackBodySize` | `1.5` | As for the slam |

Only melee hits from a pawn standing next to the wearer count, and only hits the shield actually
blocks (not during the block cooldown). The counter lands on the next tick, because the block
happens in the middle of the attacker's own swing. It uses the same code as the slam, with a
"Shield bash" mote when `showBlockText` is on. A counter-bash can't trigger a counter-bash in
return, so two shield wearers don't bounce them back and forth.

## Info card

The shield's own info card has a **Shield** section listing its melee and ranged block chances,
the front (only when not 100%), side and back factors, the front and back arc widths, the weapon-arm
multiplier (only when not 1), its armour rating, the block cap, whether it blocks explosions, and its
counter-bash chance (when set). On 1.7 the section also shows on the def's info card (crafting menu,
research, trade), not only on a shield that already exists.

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
- The vanilla weapon node draws at layer 90 (-10 facing north). Keep a shield that sits in front of
  the body at 89 or below so the weapon is drawn over it; at 90 the two tie and the shield can cover
  the weapon.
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
  arcs are negative or add up to more than 360, a block chance is outside 0–1, a zone factor is
  negative, or the shield has `tools` but no `CompProperties_Equippable`.
- With **dev mode and god mode** on, select a pawn wearing a shield to see its zones drawn around
  it: green lines are the edges of the front, red the edges of the back, cyan points to the shield
  arm.

## Save compatibility

Additive.

- The comp saves one value (the tick of the last block).
- Queued counter-bashes aren't saved; one pending when the game saves is dropped.
- The "recently attacked" timer for combat visibility isn't saved, so after loading a save the
  shield of a pawn out of combat starts hidden.
- Adding `CompProperties_Equippable` or `apparel.abilities` to a shield def that's already in a
  save is fine: the comp rebuilds the missing verb tracker on load, and vanilla adds apparel
  abilities on load.
- Adding a shield comp to a def that's already in a save is safe, and removing the content just
  removes the shields.

## Code reference

| Type | Role |
|---|---|
| `CompProperties_PhysicalShield` / `Comp_PhysicalShield` | The shield's settings, the block hook (`PostPreApplyDamage`), cooldown, block effects, combat visibility, info card entries, debug overlay |
| `ShieldUtils` | Finding the worn shield, active/ready checks, attack direction, block chance, `TryApplyShield`, `ShouldShowShield` |
| `StatPart_ShieldProficiency` | The worn-shield line in the proficiency explanation (doesn't change the value) |
| `StatWorker_Shields` | Keeps the Shield stat category to pawns |
| `PawnRenderNodeWorker_Shield` | Render worker for worn shields |
| `CompProperties_AbilityShieldBash` / `CompAbilityEffect_ShieldBash` | The shield slam ability effect |
| `ShieldBashUtility` / `ShieldBashParams` | Shared damage, knockback and stun for the slam and counter-bash, and the next-tick counter-bash queue (ticked by `GameComponent_CoreUtils`) |
| `BEWH_ShieldBashBase` | Abstract `AbilityDef` for shield slams |
| `Core40kDefOf.BEWH_Shield`, `BEWH_ShieldProficiency`, `BEWH_Shields` | The layer, the stat, the stat category |

Translation keys are under `BEWH.Framework.Shield.*`.
