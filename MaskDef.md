The MaskDef have the following fields:

* **string maskPath** \
_Base path to the mask before anything else is appended (such as _east, _north or _hulk, _male where applicable)_

* **List\<string> appliesTo** \
_List of defNames of the ThingDefs this mask can be applied on_

* **int sortOrder** \
_Its order when listed_

* **List\<string> maskExtraFlags** \
_Extra flags that can be set and used (in custom code where needed), Mankinds Finest uses this to dictate if shoulder pads and backpack should use this mask too or its default_

* **AppliesToKind appliesToKind** \
_What kind of thing this mask applies to, the options are: None, Thing, ExtraDecoration, All_

* **int colorAmount** \
_Defines how many color tabs there should be visible when something has this mask on (Does not define how many colors it can use, thats shader)_