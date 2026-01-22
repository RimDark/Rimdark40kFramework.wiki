The ExtraDecorationDef has all of the same fields as DecorationDef and the following fields:

* **ShaderTypeDef shaderType** \
_Shader type to use for the extra decoration_

* **boolisHelmetDecoration** \
_Whether its a helmet deco_

* **List\<Rot4> defaultShowRotation** \
_The rotations for which the texture should be visible_

* **Draw drawData** \
_Has a bunch of data regarding layering, offset and such_

* **bool colourable** \
_Whether it can be colored_

* **bool flipable** \
_Whether it can be flipped

* **bool hasArmorColourPaletteOption** \
_Whether it has the armor color as a pallete option_

* **bool useArmorColourAsDefault** \
_Wether it uses armor color as default colors_

* **List\<string>appliesTo** \
_What armors it applies two, use defname_

* **bool appliesToAll** \
_whether it applies to all apparel_

* **MaskDef defaultMask** \
_Default mask_

* **bool useMask** \
_Whether it should use masks_

* **int colorAmount** \
_Amount of colors available to change when coloring deco_

* **bool drawInHeadSpace** \
_Should it be drawn in the headspace, usefull if the deco is applied from a body apparel, but it reaches into head space_

* **Vector2 drawSize** \
_Draw size of the deco_

* **List<BodyTypeDef> appliesToBodyTypes** \
_List of bodytypes the deco applies to, this is used to to make sure deco warps correctly with bodytypes, if left empty the same default texture will be used for all bodytypes_