# Mod Settings

`Core40kModSettings` (`ModSettings`), exposed through three tabs in the framework's own mod
settings window (`Core40kMod` / `CoreMod`, under **Mod Options → RimDark 40k - Framework
<version>**).

## Main tab (`ModSettingTab_CoreMain`)

| Setting | Field | Default | Effect |
|---|---|---|---|
| Confirm rank unlock | `confirmRankUnlock` | `false` | Adds a confirmation dialog before manually unlocking a rank from the rank tab |
| Notify on rank eligibility | `notifyOnRankEligibility` | `true` | Toggles the [rank eligibility messages](Rank-System#eligibility-notifications) |
| Notify on gene variant availability | `notifyOnGeneVariantAvailability` | `true` | Toggles the [gene variant availability messages](Gene-Customization#notifications) |
| Always show worn shields | `alwaysShowShields` | `false` | When off, worn [shields](Shields#rendering) are only drawn while the wearer is drafted, fighting or was recently attacked |
| Repair cost (1.7 only) | `repairCostFactor` | `0.5` | Share of an item's crafting cost a full [repair](Equipment-Repair#cost) uses, 0–200% in 5% steps, with a reset button. At 0% repairs are free |

## Customization tab (`ModSettingTab_CoreCustomization`)

| Setting | Field | Default | Effect |
|---|---|---|---|
| Show customization debug options | `showCustomizationDebugOptions` | `false` | Surfaces extra debug controls in the styling dialogs |
| Decorations per row | `decorationsPerRow` | `6` | Grid width (3–8) for the decoration picker in [decoration tabs](Decorations) |
| Fitting takes work and materials | `decorationWorkEnabled` | `true` | When off, changes apply the moment **Accept** is pressed instead of sending the pawn to work at the station. Costs are still charged. |
| Decorations and upgrades cost materials | `decorationCostEnabled` | `true` | When off, nothing is ever charged and nothing reads as locked. Work still applies. |
| Show decorations on unequipped armour and weapons | `showDecorationsOnGround` | `true` | Renders framework armor and weapons on the ground, on shelves and while carried with their colours and decorations (see [Decorations](Decorations#unequipped-armor-ground-shelves-carried)). Toggling re-prints all maps immediately. |
| Work for a colour or texture change | `appearanceChangeWorkAmount` | `200` | Flat work for any colour/mask/base-texture change, charged once per item |
| Minimum work for any change | `minimumWorkAmount` | `200` | Floor for any visit to the station that changed anything |

The work and cost switches are **independent** — turning work off does not make upgrades free, and
turning cost off does not make them instant. See [Upgrades and Work](Upgrades-and-Work#mod-settings)
for what each combination does.

## Debug tab (`ModSettingTab_CoreDebug`)

| Setting | Field | Default | Effect |
|---|---|---|---|
| Always show rank tab | `alwaysShowRankTab` | `false` | Shows the rank inspect tab on every pawn, even those without `CompRankInfo` |

## Reading settings from your own code

```csharp
var settings = LoadedModManager.GetMod<Core40kMod>().GetSettings<Core40kModSettings>();
if (settings.notifyOnRankEligibility) { /* ... */ }
```
`Core40kUtils.ModSettings` is a cached shortcut for the same call, already used throughout the
framework's own drawing code.
