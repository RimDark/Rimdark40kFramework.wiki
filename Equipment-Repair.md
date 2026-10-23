# Equipment Repair

> **RimWorld 1.6 and 1.7.** Repair is in both builds of the framework (in the 1.6 build since 1.2.118).

Repair bills that restore damaged weapons and armour to full hit points at a work bench. The pawn
brings the item and a share of its crafting materials to the bench, works on it, and the same item
comes back at full hit points. It isn't replaced, so it keeps its quality, stuff, colours,
decorations, upgrades and [artifact](Artifact-Weapons) history.

The cost and the work both scale with how damaged the item is. A nearly broken item costs close to
the full repair cost; a scratched one costs almost nothing.

The framework ships the recipe worker, the mod extension and the patches. It ships no repair recipe;
a content mod adds one to whichever benches it wants.

## Making a repair recipe

```xml
<RecipeDef>
  <defName>BEWH_RepairEquipment</defName>
  <label>repair equipment</label>
  <description>Restore a damaged weapon or piece of armour to full condition.</description>
  <jobString>Repairing equipment.</jobString>
  <workerClass>Core40k.RecipeWorker_RepairEquipment</workerClass>
  <workAmount>1000</workAmount>
  <workSpeedStat>GeneralLaborSpeed</workSpeedStat>
  <workSkill>Crafting</workSkill>
  <effectWorking>Smith</effectWorking>
  <soundWorking>Recipe_Smith</soundWorking>
  <recipeUsers>
    <li>FabricationBench</li>
  </recipeUsers>
  <ingredients>
    <li>
      <filter>
        <categories>
          <li>Weapons</li>
          <li>Apparel</li>
        </categories>
      </filter>
      <count>1</count>
    </li>
  </ingredients>
  <fixedIngredientFilter>
    <categories>
      <li>Weapons</li>
      <li>Apparel</li>
    </categories>
  </fixedIngredientFilter>
  <modExtensions>
    <li Class="Core40k.DefModExtension_RepairRecipe" />
  </modExtensions>
</RecipeDef>
```

What matters:

- **`modExtensions`**: `DefModExtension_RepairRecipe` is what makes it a repair recipe. Every
  patch checks for it, and recipes without it are left alone.
- **`workerClass`**: must be `Core40k.RecipeWorker_RepairEquipment`, so the item being repaired
  isn't consumed as an ingredient.
- **The first `ingredients` entry**: its filter decides which items the recipe can repair. Only its
  filter is used; the materials are worked out per item (see [Cost](#cost)). Narrow it to make
  separate repair bills, for example one for weapons at a machining table and one for armour at a
  tailoring bench, or one only for your mod's power armour.
- **`fixedIngredientFilter`**: the items the bill's ingredient filter shows. The player can narrow
  it per bill like any other bill.
- **`workAmount`**: only a placeholder for the bill's info before an item is picked. The real work
  is worked out per item (see [Work](#work)).
- **No `products`**: the repaired item is the product. It's handled like any product, so the bill's
  store mode (drop on floor, best stockpile, specific stockpile) applies to it.
- **No `unfinishedThingDef`**: don't give a repair recipe an unfinished thing.

Because the recipe has no products of its own, the "Do until you have X" repeat mode isn't
available for it. Use "Do X times" or "Do forever".

## Which item gets repaired

When a pawn looks at the bill, the framework replaces vanilla's ingredient search. It looks at
weapons and apparel on the map that:

- use hit points and are below their maximum,
- are allowed by the recipe's first ingredient filter and by the bill's ingredient filter,
- are within the bill's ingredient search radius,
- aren't forbidden, and the pawn can reserve and reach them.

Only items lying on the map count. Gear that is worn, equipped or in an inventory is never picked.

It goes through them nearest first and takes the first one whose repair materials can be found.
At most `maxCandidates` items are checked per search. If none of them can be paid for, the bill shows
the materials missing for the nearest one.

## Cost

The materials for a repair are:

```
item's crafting cost  ×  fraction of hit points missing  ×  repair cost setting
```

- **Crafting cost** is the item's own cost list, including its stuff (`CostListAdjusted`), counting
  only resources.
- **Fraction missing** is `1 - HitPoints / MaxHitPoints`.
- **Repair cost setting** is the `repairCostFactor` [mod setting](Mod-Settings), 50% by default
  (0–200%). At 0% repairs are free.

Each material is rounded to the nearest whole number. If everything rounds down to zero, the repair
still costs one of the largest material.

An item with no resource cost list (bought, looted or quest rewards with nothing to craft them from)
is costed from its market value instead. `materialValueFraction` of the market value is paid in:

| Item tech level | Materials (share of value) |
|---|---|
| Spacer or higher | Plasteel 70%, advanced components 30% |
| Below Spacer | Steel 80%, components 20% |

That value is then scaled by damage and the repair cost setting the same way.

## Work

```
item's work to make  ×  fraction of hit points missing  ×  workFactor
```

clamped between `minWork` and `maxWork`. An item with no work to make uses `fallbackWorkToMake`.
The bench's work speed stat and the pawn's skill apply as for any bill.

## `DefModExtension_RepairRecipe`

All fields are optional.

| Field | Default | Notes |
|---|---|---|
| `materialValueFraction` | `0.5` | Share of market value used as the full repair cost for items without a resource cost list |
| `workFactor` | `0.3` | Share of the item's work to make for a full repair |
| `minWork` | `400` | Least work any repair takes |
| `maxWork` | `8000` | Most work any repair takes |
| `fallbackWorkToMake` | `10000` | Work to make used for items that have none |
| `maxCandidates` | `20` | How many damaged items are checked per search |

```xml
<li Class="Core40k.DefModExtension_RepairRecipe">
  <workFactor>0.5</workFactor>
  <maxWork>12000</maxWork>
</li>
```

## Mod setting

| Setting | Field | Default | Effect |
|---|---|---|---|
| Repair cost | `repairCostFactor` | `0.5` | Share of the crafting cost a full repair uses, 0–200% in 5% steps. Applies to every repair recipe. |

## Save compatibility

Additive. Nothing about a repair is saved beyond the bill itself, and the repaired item is the same
item it was before. Removing the content mod removes its repair bills like any other recipe.

## Code reference

| Type | Role |
|---|---|
| `DefModExtension_RepairRecipe` | Marks a recipe as a repair and holds its tuning |
| `RecipeWorker_RepairEquipment` | Skips consuming the repaired item |
| `EquipmentRepairUtility` | Picks the item, works out cost and work (`GetRepairCost`, `GetRepairWork`) |
| `HarmonyPatch_RepairIngredients` | Prefix on `WorkGiver_DoBill.TryFindBestBillIngredients` for repair recipes |
| `HarmonyPatch_RepairWorkAmount` | Postfix on `Bill.GetWorkAmount` that uses the item's repair work |
| `HarmonyPatch_RepairProducts` | Postfix on `GenRecipe.MakeRecipeProducts` that restores the item and returns it as the product |

Translation keys are `BEWH.Framework.ModSettings.RepairCostFactor` and
`BEWH.Framework.ModSettings.RepairCostFactorTooltip`.
