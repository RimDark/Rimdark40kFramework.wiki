# RimDark 40k — Framework

**RimDark 40k - Framework** (`Phonicmas.RimDark.FrameworkCore`) is the shared code and systems
layer for the RimDark 40k mod family. It does not add any content on its own — no pawns,
weapons, or factions. It exists so that RimDark 40k, RimDark 40k - Abhuman, and any other add-on
mod can share one implementation of ranks, devotion, apparel/weapon customization, gene customization, ammo
switching, shields, apparel set bonuses, artifact weapons, persistent quests, voidfaring bonuses, and a large set of small reusable `DefModExtension`s and comps, instead of
each add-on reinventing them.

This documentation describes what the framework provides and how a submod (or a standalone mod
that wants to depend on the framework) uses each system. It is written from the current `1.6`
source. `1.5` is still supported by the mod for players, but is not receiving new features —
see [Getting Started](Getting-Started#15-vs-16) for what that means for you.

## How this documentation is organized

| Page | Covers |
|---|---|
| [Getting Started](Getting-Started) | Depending on the framework, project layout, `Core40kDefOf`, versioning |
| [Customization Framework](Customization-Framework) | The styling-station dialog, tabs, multi-colour system, alternate base textures, mask defs, presets |
| [Decorations](Decorations) | Attachable armor & weapon decorations, including decorations that grant melee tools/verbs |
| [Upgrades and Work](Upgrades-and-Work) | What makes a decoration an upgrade, internal upgrades and slots, per-item material costs, and the work a pawn does at the station |
| [Rank System](Rank-System) | `RankDef`/`RankCategoryDef`, requirements, colony limits, pawnkind pre-unlocked ranks, eligibility notifications |
| [Devotion System](Devotion-System) | Faiths, creeds and tiers — per-pawn standing with irreversible floors, faith/creed opinions, colony standing, consequence tracks |
| [Changeable Ammo](Changeable-Ammo) | `Comp_AmmoChanger` — swappable firing modes/ammo with their own stats |
| [Voidfaring System](Voidfaring-System) | Gravship/ship crew stats (Odyssey gravships and Save Our Ship 2) |
| [Gene System](Gene-System) | The framework's reusable `Gene` classes |
| [Gene Customization](Gene-Customization) | Genes as customizable slots: `GeneVariantDef` variants with their own look, stats, colours and costs, set bonuses, and the customization dialog |
| [Shields](Shields) | Physical shields worn on their own apparel layer: directional block chance and damage reduction, the shield proficiency stat |
| [Apparel Set Bonuses](Apparel-Set-Bonuses) | `ApparelSetDef` — tiered stats, hediffs, abilities and weapon bonuses for wearing, wielding and fitting enough pieces of a set |
| [Artifact Weapons](Artifact-Weapons) | Weapons that awaken into named artifacts: kinds, traits, stages earned through kills, wielder requirements, forced decorations, kill and bearer history |
| [Equipment Repair](Equipment-Repair) | **1.7 only.** Repair bills that restore damaged weapons and armour for a share of their crafting cost, scaled by damage |
| [Persistent Quests](Persistent-Quests) | A storyteller comp that keeps offering a quest incident until it is resolved, with per-save tracking |
| [Comps and Abilities](Comps-and-Abilities) | Reusable `ThingComp`, `CompAbilityEffect`, and `HediffComp` classes |
| [DefModExtension Reference](DefModExtension-Reference) | The smaller, single-purpose `DefModExtension`s not covered on another page |
| [Damage and Recipes](Damage-and-Recipes) | Custom `DamageWorker`s and surgery `Recipe` classes |
| [Mod Settings](Mod-Settings) | What `Core40kModSettings` exposes and where |
| [Compatibility](Compatibility) | Built-in soft compatibility with Save Our Ship 2, Female Apparel Variants, Dual Wield, and framework dependencies |

## What the framework provides, at a glance

- **A rank system** — configurable rank trees with skill/gene/trait/hediff/royal-title
  requirements, colony population limits, per-rank stat/hediff/ability grants, and a dedicated
  pawn inspect tab.
- **A styling-station customization framework** — a shared dialog + tab system that works out which
  tabs an item offers from the comps it carries and the content that applies to it, backing
  multi-colour (2–3 colour) recolouring, swappable alternate base textures, decorations, and
  upgrades.
- **A decoration system** — small attachable pieces (trinkets, purity seals, sights, bayonets,
  underbarrel launchers, etc.) with their own colours, stat modifiers, requirements, and — for
  weapons — the ability to grant extra melee tools or ranged verbs.
- **Upgrades, costs and station work** — decorations that do more than decorate get their own tab,
  can charge a one-off material cost per item, and are fitted by a pawn working at the station
  rather than applied instantly. Internal upgrades change what an item does without changing how it
  looks, and fit into a slot budget set per ThingDef.
- **A changeable-ammo system** — a gizmo that swaps a weapon's projectile/firing mode, with each
  mode able to override burst count, range, warmup time, and any other weapon stat.
- **Gene customization** — any gene can be marked as a slot the player fills with a variant: a
  different graphic (with the multi-colour system), a different stat block, ability and hediff
  grants, requirements, optional costs, and set bonuses for matching pieces, all from one dialog.
- **A devotion system** — faiths grouping creeds, each with a tier ladder of hediff/stat/ability/trait
  payloads reached by accruing standing; irreversible tiers, shared budgets with bleed between creeds,
  faith-level opinions that creeds can override, colony-wide standing and consequence meters that fire
  incidents. Ships no content of its own.
- **Physical shields** — apparel on its own layer that lets a pawn carry a shield alongside any
  weapon, with block chance and damage reduction set separately for the front, sides and back, and
  a shield proficiency stat driven by Melee skill.
- **Apparel set bonuses** — tiered stat, hediff, ability and weapon rewards for wearing enough pieces
  of a named set of apparel, with weapons and decorations optionally counting as pieces.
- **Artifact weapons** — weapons that awaken into named artifacts with traits that change the weapon and its
  wielder, grow through stages earned by kills, keep a kill and bearer history, and can lock
  decorations and colours onto the weapon.
- **Equipment repair** (1.7 only) — repair bills that bring damaged weapons and armour back to full hit points
  for a share of their crafting cost, keeping the item itself with its quality and decorations.
- **Persistent quests** — a storyteller comp for one-time story quests that are re-offered until
  they succeed (or a mod marks them done), gated by tech level, research and biome.
- **Voidfaring bonuses** — pawn stats that boost Odyssey gravships and (optionally) Save Our
  Ship 2 vessels based on the best crew member aboard.
- **A grab-bag of small, generic `DefModExtension`s and comps** used throughout RimDark 40k content
  mods — weighted random gene/trait grants, exclusive apparel, critical hits, holy/warp damage,
  disappearing hediffs that send a letter, and more.

## Dependencies

- **Harmony** (`brrainz.harmony`)
- **Vanilla Expanded Framework Core** (`OskarPotocki.VanillaFactionsExpanded.Core`) — the
  framework uses VEF's ability system (`VEF.Abilities`) for several of its gene/rank/decoration
  ability grants.
- Loads after `Ludeon.RimWorld`, `brrainz.harmony`, `OskarPotocki.VanillaFactionsExpanded.Core`,
  and `SmashPhil.VehicleFramework`.