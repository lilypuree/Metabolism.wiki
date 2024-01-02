# Gameplay

 Being in different dimensions, stepping on ice or magma blocks, sprinting long distances, etc. can make you hot/cold (insert link here). In Metabolism, these effects are called **environment effects**. Environment effects are applied every 40 ticks(2 seconds) by default. It is possible for mods and datapacks to add new effects or modify existing ones. 

***

# Properties

### 1. Conditions

A [predicate](https://minecraft.wiki/w/Predicate), or a list of predicates that must all pass for the effect to be applied. Ranged and local(non- 
ranged) effects use this property differently.

- **Local effects**

    The [loot context type](https://minecraft.wiki/w/Loot_table#Loot_context_types) with which the predicates are invoked is `selector`, which means that 
    you *cannot* use predicates that require the **Damage source**, **Blockstate**, **Tool**, or an **Entity** other than `this`. 

- **Ranged effects**

    For ranged effects, the predicate must be a single **location_check** condition, which will be evaluated for positions surrounding the player within 
    the specified range.

### 2. Additivity

When `is_additive` is `true`, the environment effect will be applied on top of other effects. 

If `is_additive` is `false`, it will only be applied when it is the hottest/coldest/warmest of all effects. This is useful for ranged effects that should not be applied more than once. 

additivity is set to `false` if not specified.

### 3. Resistivity

When `is_resistance` is `true`, the 
 
### 4. Range
 
Set a positive number to create a ranged effect.

### 5. Heat Target

### 6. Warmth effect

### 7. Night multiplier












  

 - Additive
 - Ranged

# List of all Environment Effects 

