The rank def have the following fields:

* **string rankIconPath** \
_(Path to icon of the rank as shown in the tree)_
* **RankCategoryDef rankCategory** \
(The rank catergory it belongs to)
* **List\<RankData> rankRequirements** \
(Other requires ranks, before this rank can be chosen)
* **List\<RankDef> incompatibleRanks** \
(Other ranks which if chosen, prevents this rank from being chosen)
* **List\<Aptitude>**  \
(Required skill level before it can be chosen)
* **List\<GeneDef> requiredGenesAll** \
(Requires all of the genes before the rank can be taken)
* **List\<GeneDef> requiredGenesOneAmong** \
(Requires at least one of the genes before the rank can be taken) 
* **List\<TraitData> requiredTraitsAll** \
(Requires all of the traits before the rank can be taken)
* **List\<TraitData> requiredTraitsOneAmong** \
(Requires at least one of the genes before the rank can be taken)
* **List\<StatModifier> statOffsets** \
(Stat offsets given when rank is chosen)
* **List\<StatModifier> statFactors** \
(Stat factorsgiven when rank is chosen)
* **List\<ConditionalStatAffecter> conditionalStatAffecters** \
(Conditial stat affecters given when rank is chosen)
* **List\<AbilityDef> givesAbilities** \
(Ability given when rank is chosen)    
* **List\<VEF.Abilities.AbilityDef> givesVFEAbilities** \
(Ability given when rank is chosen - this is for abilities using VEFs abilityDef)  
* **List\<string> customEffectDescriptions** \
(Text added to the effect text on the rank info page, this is mostly for when you do custom code that does stuff)    
*** Vector2 colonyLimitOfRank** \
(This limits the amount of pawns in the colony that can have this rank, it uses a vector where x defines the starting amount allowed and y how many pawns is needed before another "slot" is available)      
* **Vector2 displayPosition** \
(position in the tree (0,0) is set as in the middle all the way to the left)
* **bool defaultFirstRank** \
(Whether this is the default rank to have selected when changing trees - usually the "starting rank")
* **int rankTier** \
(Mostly used in custom code where it could be relevant, currently used to determine if a new unlocked rank should overwrite the pawns title - higher rank than current means it will);
* **bool specialistRank** \
(Also only used in custom code other places (Mankinds Finest))

When a rank is unlocked and it is higher rank tier than the pawn current highest rank tier, it will replace the pawns title with the rank label.