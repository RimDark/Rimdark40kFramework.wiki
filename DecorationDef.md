The DecorationDef have the following fields:
Note that the DecorationDef itself is not used anywhere as is, but is extended by other defs which in turn are used places

* **string iconPath** \
_Path to icon of the decoration_

* **string drawnTextureIconPath** \
_Path to base drawn texture of the decoration_

* **float sortOrder** \
_Its order when sorted along other decorations_


* **List\<string>appliesTo** \
_What armors it applies two, use defname_

* **bool appliesToAll** \
_whether it applies to all apparel_


* **MaskDef defaultMask** \
_Default mask_

* **bool useMask** \
_Whether it should use masks_


* **bool colourable** \
_Whether it can be colored_

* **int colorAmount** \
_Amount of colors available to change when coloring deco_

* **Color? defaultColour** \
_Default primary color of the decoration_

* **Color? defaultColourTwo** \
_Default secondary color of the decoration_

* **Color? defaultColourThree** \
_Default tertiary color of the decoration_


* **List\<DecorationColourPresetDef> availablePresets** \
_Available color presets_


* **List\<RankDef> mustHaveRank** \
_Required rank among any to be able to select deco_

* **List\<GeneDef> mustHaveGene** \
_Required gene among any to be able to select deco_

* **List\<TraitData> mustHaveTrait** \
_Required trait among any to be able to select deco_

* **List\<HediffDef> mustHaveHediff** \
_Required hediff among any to be able to select deco_


* **List\<DecorationFlag> DecorationFlags** \
_Flags which can be added to decorations, used to change texture and mask of the deco if flag is present on apparel, weapon, gene, traits or hediffs_


* **ShaderTypeDef shaderType** \
_Shader type to use for the extra decoration_


* **Draw drawData** \
_Has a bunch of data regarding layering, offset and such_

* **Vector2 drawSize** \
_Draw size of the deco_
