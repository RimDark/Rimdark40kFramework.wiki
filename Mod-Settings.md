# Mod Settings

`Core40kModSettings` (`ModSettings`), exposed through tabs in the framework's own mod
settings window (`Core40kMod` / `CoreMod`, under **Mod Options → RimDark 40k - Framework
<version>**).

## Main tab (`ModSettingTab_CoreMain`)

| Setting | Field | Default | Effect |
|---|---|---|---|
| Confirm rank unlock | `confirmRankUnlock` | `false` | Adds a confirmation dialog before manually unlocking a rank from the rank tab |
| Notify on rank eligibility | `notifyOnRankEligibility` | `true` | Toggles the [rank eligibility messages](Rank-System#eligibility-notifications) |
| Notify on gene variant availability | `notifyOnGeneVariantAvailability` | `true` | Toggles the [gene variant availability messages](Gene-Customization#notifications) |
| Always show worn shields | `alwaysShowShields` | `false` | When off, worn [shields](Shields#rendering) are only drawn while the wearer is drafted, fighting or was recently attacked |
| Repair cost | `repairCostFactor` | `0.5` | Share of an item's crafting cost a full [repair](Equipment-Repair#cost) uses, 0–200% in 5% steps, with a reset button. At 0% repairs are free |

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

## Patch options tab (`PatchOperationToggle`) (1.6 and 1.7)

A content mod can let the player switch XML patches on and off. Wrap the operations in a
`Core40k.PatchOperationToggle`; it must be a top-level `<Operation>` of a patch file to be listed.

```xml
<Operation Class="Core40k.PatchOperationToggle">
    <id>BEWH_MyMod_SomeOption</id>
    <label>Do the thing</label>
    <tooltip>What it changes. Requires a restart.</tooltip>
    <defaultValue>False</defaultValue>
    <category>BEWH_MyMod_OptionsGameplay</category>
    <order>10</order>
    <operations>
        <li Class="PatchOperationReplace">
            <!-- ... -->
        </li>
    </operations>
</Operation>
```

| Field | Default | Effect |
|---|---|---|
| `id` | required | Key the player's choice is saved under (in the framework's settings, `patchToggles`). Must be unique across mods; never rename it |
| `label` / `tooltip` | none | Checkbox text and hover text (plain text, not translation keys) |
| `defaultValue` | `false` | State until the player changes it |
| `category` | none | defName of a `Core40k.PatchToggleCategoryDef`; toggles without one are listed last, without a heading |
| `order` | `0` | Position inside the category |
| `operations` | none | Operations run, in order, while the toggle is on |
| `legacyVefLabel` | none | The `<label>` the option had as a `VEF.PatchOperationToggableSequence`. The player's old choice is taken over the first time the option is seen |

```xml
<Core40k.PatchToggleCategoryDef>
    <defName>BEWH_MyMod_OptionsGameplay</defName>
    <label>Gameplay</label>
    <order>10</order>
</Core40k.PatchToggleCategoryDef>
```

Where the toggles show up:

- A mod with a `CoreMod` settings window gets a **Patch options** tab after its own tabs, as long as its
  `InitializeTabs` override calls `base.InitializeTabs()`.
- A mod without one (XML-only) is listed on the framework's own **Patch options** tab, under a heading with the mod's name.

### One of several (`PatchOperationToggleChoice`)

Radio buttons: exactly one option's operations run. Each option is a `PatchOperationToggle` with its own `id`;
the one with `<defaultValue>True</defaultValue>` is selected until the player picks another.

```xml
<Operation Class="Core40k.PatchOperationToggleChoice">
    <label>Which lasgun is used</label>
    <tooltip>Requires a restart.</tooltip>
    <category>BEWH_MyMod_OptionsCompatibility</category>
    <order>0</order>
    <options>
        <li Class="Core40k.PatchOperationToggle">
            <id>BEWH_MyMod_Lasgun_Ours</id>
            <label>Ours</label>
            <defaultValue>True</defaultValue>
            <operations> <!-- ... --> </operations>
        </li>
        <li Class="Core40k.PatchOperationToggle">
            <id>BEWH_MyMod_Lasgun_Theirs</id>
            <label>Theirs</label>
            <operations> <!-- ... --> </operations>
        </li>
    </options>
</Operation>
```

### Old Vanilla Expanded Framework choices

The first time an option is seen with no saved choice, the framework looks for one made on VEF's pages:
a ModSettingsFramework option with the same `id` (read from `ModSettingsFrameworkMod_Settings.xml`), then a
toggable sequence named by `legacyVefLabel`. After that only the framework's own value is used.

Changes apply after a restart. The tab does not depend on the Vanilla Expanded Framework's options page.
