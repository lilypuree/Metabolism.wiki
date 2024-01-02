# Gameplay

 Being in different dimensions, stepping on ice or magma blocks, sprinting long distances, etc. can make you hot/cold (insert link here). In Metabolism, these effects are called **environment effects**. Environment effects are applied every 40 ticks(2 seconds) by default. It is possible for mods and datapacks to add new effects or modify existing ones. 

# How effects are combined

1. All values are multiplied by each effect's night multiplier at night.
2. Warmth, heat and cold effects and its respective resistances are calculated separately.

    2-1. The strongest base(non-additive) effect is determined. 

    2-2. Additive effects are added on top.

3. Combined heat target = hot target + cold target(negative)
4. Reduce (c) by corresponding resistance. This will not change heat to cold or vice versa.
 

***

# Examples

- [Heat effect (nether)](https://github.com/lilypuree/Metabolism/blob/1.20.1/src/main/resources/data/metabolism/environment_effects/in_nether.json)
- [Additive effect (water)](https://github.com/lilypuree/Metabolism/blob/1.20.1/src/main/resources/data/metabolism/environment_effects/in_water.json)
- [Ranged effect (campfire)](https://github.com/lilypuree/Metabolism/blob/1.20.1/src/main/resources/data/metabolism/environment_effects/campfire.json)
- [Heat resistance (gold armor)](https://github.com/lilypuree/Metabolism/blob/1.20.1/src/main/resources/data/metabolism/environment_effects/has_gold_armor.json)
- [Cold resistance (leather armor)](https://github.com/lilypuree/Metabolism/blob/1.20.1/src/main/resources/data/metabolism/environment_effects/has_leather_armor.json)

# Properties

### 1. `conditions`

A [predicate](https://minecraft.wiki/w/Predicate), or a list of predicates that must all pass for the effect to be applied. Ranged and local(non- 
ranged) effects use this property differently.

- **Local effects**

    The [loot context type](https://minecraft.wiki/w/Loot_table#Loot_context_types) with which the predicates are invoked is `selector`, which means that 
    you *cannot* use predicates that require the **Damage source**, **Blockstate**, **Tool**, or an **Entity** other than `this`. 

- **Ranged effects**

    For ranged effects, the predicate must be a single **location_check** condition, which will be evaluated for positions surrounding the player within 
    the specified range.

### 2. `is_additive`

- When `is_additive` is `true`, the environment effect will be applied on top of other effects. 

    If `is_additive` is `false`, it will only be applied when it is the hottest/coldest/warmest of all effects. This is useful for ranged effects that 
    should not be applied more than once. 

    additivity is set to `false` if not specified.

### 3. `is_resistance`

- Set `is_resistance` to `true` to create resistances. 
- positive heat target = cold resistance (raises temperature)
- negative heat target = heat resistance (lowers temperature)
 
### 4. `range`
 
- Set a positive number to create a ranged effect.

### 5. `heat_target`

### 6. `warmth_effect`

### 7. `night_multiplier`

***

# List of all Environment Effects 

- \* indicates additive effects
- armor resistance is applied when at least one piece is equipped.

## Warmth Effects

- being under the sun: 0.1
- near a campfire(ranged): 1

## Heat Effects

- in nether: +12
- deep (0 > y ≥ -25): +4 
- deeper (-25 > y): +8
- on hot block*: +4
- sprinting*: + 4
- being in hot biomes (defined by the metabolism/hot_biomes tag) with sky visible: + 8


## Cold Effects

- in the end: -10
- in the deep dark: -20
- high (100 ≤ y < 125): -4
- higher (125 ≤ y < 150): -8
- highest (150 < y): -12
- in complete darkness*: -4 
- in snowy weather*: -8
- in water*: -4
- on cold block*: -4
- in cold block(powder snow)*: -8

## Heat Resistance

- gold armor*: -3
- netherite armor*: -6

## Cold Resistance

- leather armor*: +3
