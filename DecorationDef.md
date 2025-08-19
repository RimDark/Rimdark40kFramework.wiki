The DecorationDef have the following fields:
Note that the DecorationDef itself is not used anywhere as is, but is extended by other defs which in turn are used places

* **string iconPath** \
_Path to icon of the decoration_

* **string drawnTextureIconPath** \
_Path to base drawn texture of the decoration_

* **float sortOrder** \
_Its order when sorted along other decorations_

* **Color? defaultColour** \
_Default primary color of the decoration_

* **Color? defaultColourTwo** \
_Default secondary color of the decoration_

* **Color? defaultColourThree** \
_Default tertiary color of the decoration_

* **List\<DecorationColourPresetDef> availablePresets** \
_Available color presets_

* **RankDef mustHaveRank** \
_Required rank to be able to select deco_

* **GeneDef mustHaveGene** \
_Required gene to be able to select deco_

* **TraitData mustHaveTrait** \
_Required trait to be able to select deco_

* **HediffDef mustHaveHediff** \
_Required hediff to be able to select deco_

