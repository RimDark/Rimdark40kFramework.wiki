The framework allows for apparel and equipment to be customized.

By default the Art bench and the Styling table (Ideology) allow the pawn to customize their apparel given the things are setup correctly.

For starters the ThingDef needs to have the "Core40k.DefModExtension_AvailableDrawerTabDefs" modExtension and should have some tabs defined in its tabDefs list. By default the framework provides 6 tabDefs, 3 for apparel and 3 for equipment which provide the tabs for Coloring, Decorating and alternate texture swapping. 

They are called the following: BEWH_ArmorColoring, BEWH_ArmorDecoration, BEWH_ArmorAlternateBaseForms, BEWH_WeaponColoring, BEWH_WeaponDecoration and BEWH_WeaponAlternateBaseForms.

To get the actual functionality the ThingDefs should also have the appropriate comps. for coloring and alternate texture swapping the "Core40k.CompProperties_MultiColor" is needed and for decorations you need "Core40k.CompProperties_Decorative" for apparel and "Core40k.CompProperties_WeaponDecoration" for weapons.