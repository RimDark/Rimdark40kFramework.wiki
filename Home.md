# RimDark 40k — Framework

**RimDark 40k - Framework** (`Phonicmas.RimDark.FrameworkCore`) is the shared code and systems
layer for the RimDark 40k mod family. It adds no content of its own: no pawns, weapons or factions.
It exists so that RimDark 40k, its add-ons and any other mod can share one implementation of each
system instead of reinventing it.

This documentation describes what the framework provides and how a submod (or a standalone mod that
depends on the framework) uses each system.

> **Game versions.** The pages describe the **1.7** build, which is the one in active development.
> Where a feature also exists in the 1.6 build, or only in 1.7, it is marked, e.g. *(1.7)* or
> *(1.6 and 1.7)*. The 1.6 and 1.5 builds still ship for players but get no new features.

> **🚧 Work in progress.** Pages marked *WIP* describe systems that are still experimental. They
> work, but no RimDark content mod uses them yet, and their fields and behaviour may still change.

## Pages

### Start here

| Page | Covers |
|---|---|
| [Getting Started](Getting-Started) | Depending on the framework, referencing `Core40k.dll`, setting up a 1.7 project |

### Customization

| Page | Covers |
|---|---|
| [Customization Framework](Customization-Framework) | The styling-station dialog and its tabs, multi-colour recolouring, alternate base textures, masks, presets |
| [Pawn Body Colouring](Pawn-Body-Colouring) | The same three-colour painting for mechs, animals and other non-humanlike pawns |
| [Decorations](Decorations) | Attachable armour and weapon decorations, including ones that grant melee tools or ranged verbs |
| [Upgrades and Work](Upgrades-and-Work) | What makes a decoration an upgrade, internal upgrades and slots, per-item material costs, and the work a pawn does at the station |

### Pawn systems

| Page | Covers |
|---|---|
| [Rank System](Rank-System) | `RankDef` and `RankCategoryDef`, requirements, effects, colony limits, pawnkind pre-unlocked ranks, the rank tree view |
| [Requirements](Requirements) | The shared requirement classes that gate ranks, decorations, gene variants and artifacts |
| [Devotion System](Devotion-System) *(WIP)* | Faiths, creeds and tiers: per-pawn standing with irreversible floors, opinions, colony standing, consequence tracks |
| [Gene System](Gene-System) | The framework's reusable `Gene` classes |
| [Gene Customization](Gene-Customization) *(WIP)* | Genes as customizable slots: variants with their own look, stats, colours and costs, set bonuses, and the customization dialog |

### Gear

| Page | Covers |
|---|---|
| [Changeable Ammo](Changeable-Ammo) | `Comp_AmmoChanger`: swappable ammo and firing modes with their own stats |
| [Shields](Shields) | Physical shields on their own apparel layer: directional block chance, shield proficiency, shield bashes |
| [Apparel Set Bonuses](Apparel-Set-Bonuses) | `ApparelSetDef`: tiered stats, hediffs, abilities and weapon bonuses for wearing, wielding and fitting enough pieces of a set |
| [Artifact Weapons](Artifact-Weapons) *(WIP)* | Weapons that awaken into named artifacts: kinds, traits, stages earned through kills, wielder requirements, kill and bearer history |
| [Equipment Repair](Equipment-Repair) | Repair bills that restore damaged weapons and armour for a share of their crafting cost |

### World

| Page | Covers |
|---|---|
| [Voidfaring System](Voidfaring-System) | Crew stats that boost Odyssey gravships and Save Our Ship 2 vessels |
| [Vehicles](Vehicles) | Vehicle Framework support: turret crew efficiency |
| [Persistent Quests](Persistent-Quests) | A storyteller comp that keeps offering a quest until it is resolved, with per-save tracking |

### Reference

| Page | Covers |
|---|---|
| [Comps and Abilities](Comps-and-Abilities) | Reusable `ThingComp`, `CompAbilityEffect` and `HediffComp` classes |
| [DefModExtension Reference](DefModExtension-Reference) | The smaller, single-purpose `DefModExtension`s not covered on another page |
| [Damage and Recipes](Damage-and-Recipes) | Custom `DamageWorker`s and surgery `Recipe` classes |
| [Mod Settings](Mod-Settings) | What `Core40kModSettings` exposes, and player-toggleable XML patches |
| [Compatibility](Compatibility) | Built-in soft compatibility with Save Our Ship 2, Female Apparel Variants, Vehicle Framework and Dual Wield |

## What the framework provides, at a glance

**Customization**

- **A styling-station customization framework.** A shared dialog and tab system that works out
  which tabs an item offers from the comps it carries and the content that applies to it. It backs
  two- and three-colour recolouring, swappable alternate base textures, decorations and upgrades.
- **Decorations.** Small attachable pieces (trinkets, purity seals, sights, bayonets, underbarrel
  launchers) with their own colours, stat modifiers and requirements. On weapons they can grant
  extra melee tools or ranged verbs.
- **Upgrades, costs and station work.** Decorations that do more than decorate get their own tab,
  can charge a one-off material cost per item, and are fitted by a pawn working at the station.
  Internal upgrades change what an item does without changing how it looks, and fit into a slot
  budget set per `ThingDef`.
- **Pawn body colouring.** The same colours, masks and presets on mechs and animals.

**Pawn systems**

- **Ranks.** Configurable rank trees with skill, gene, trait, hediff and royal-title requirements,
  colony population limits, per-rank stat, hediff and ability grants, and a dedicated inspect tab.
- **Devotion** *(WIP)*. Faiths grouping creeds, each with a tier ladder of hediff, stat, ability and
  trait payloads reached by accruing standing. Irreversible tiers, shared budgets with bleed between
  creeds, opinions, colony-wide standing and consequence meters that fire incidents.
- **Gene customization** *(WIP)*. Any gene can be a slot the player fills with a variant: a
  different graphic, a different stat block, ability and hediff grants, requirements, optional
  costs, and set bonuses for matching pieces, all from one dialog.

**Gear**

- **Changeable ammo.** A gizmo that swaps a weapon's projectile or firing mode. Each mode can
  override burst count, range, warmup time and any other weapon stat.
- **Physical shields.** Apparel on its own layer, so a pawn carries a shield alongside any weapon.
  Block chance is set separately for the front, sides and back, and scales with a shield
  proficiency stat driven by Melee skill.
- **Apparel set bonuses.** Tiered stat, hediff, ability and weapon rewards for wearing enough
  pieces of a named set, with weapons and decorations optionally counting as pieces.
- **Artifact weapons** *(WIP)*. Weapons that awaken into named artifacts with traits that change
  the weapon and its wielder, grow through stages earned by kills, keep a kill and bearer history,
  and can lock decorations and colours onto the weapon.
- **Equipment repair.** Repair bills that bring damaged weapons and armour back to full hit points
  for a share of their crafting cost, keeping the item's quality and decorations.

**World**

- **Voidfaring bonuses.** Pawn stats that boost Odyssey gravships and (optionally) Save Our Ship 2
  vessels, based on the best crew member aboard.
- **Vehicle support.** Vehicle Framework turrets that work worse, rather than not at all, when
  short of crew.
- **Persistent quests.** A storyteller comp for one-time story quests that are re-offered until
  they succeed (or a mod marks them done), gated by tech level, research and biome.

**And a grab-bag of small utilities.** Generic `DefModExtension`s and comps used throughout the
RimDark 40k content mods: weighted random gene and trait grants, exclusive apparel, critical hits,
holy and warp damage, hediffs that send a letter, and more.

## Dependencies

- **Harmony** (`brrainz.harmony`)
- **Vanilla Expanded Framework Core** (`OskarPotocki.VanillaFactionsExpanded.Core`). The framework
  uses VEF's ability system (`VEF.Abilities`) for several of its gene, rank and decoration ability
  grants.

Load order: after `Ludeon.RimWorld`, `brrainz.harmony`,
`OskarPotocki.VanillaFactionsExpanded.Core` and `SmashPhil.VehicleFramework`. Vehicle Framework is
optional; see [Compatibility](Compatibility).
