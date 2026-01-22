The WeaponDecorationDef has all of the same fields as DecorationDef and the following fields (Tho not all of those may do something):

* **int layerPlacement** \
_Governs the queue of deco placement, meaning higher numbers will be shown on top of lower numbered deco if their position conflict_

* **bool useWeaponColorAsDefault** \
_Wether it uses weapon color as default colors_

* **bool isIncompatibleWithBaseTexture** \
_Mark this deco as incompatible with base texture, used for when a deco should be available for alternative abse textures but not the base texture_

* **WeaponDecorationTypeDef decorationType** \
_What type of deco it belongs to, this is purely for sorting_