The AlternateBaseFormDef has all of the same fields as DecorationDef and the following fields (Tho not all of those may do something):

* **ShaderTypeDef shaderType** \
_Shader type to use for the extra decoration_

* **List<BodyTypeDef> appliesToBodyTypes** \
_List of bodytypes the deco applies to, this is used to to make sure deco warps correctly with bodytypes, if left empty the same default texture will be used for all bodytypes_