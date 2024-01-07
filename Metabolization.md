# Overview

Activities such as mining, sprinting, attacking or taking damage increases `foodExhaustionLevel` in vanilla Minecraft. In metabolism gain in exhaustion is replaced by gain in `progress`, shown in the hud by the metabolization progress bar. When `progress` reaches 1, the value will decrease by 1, and cause metabolization to occur. 

# Metabolization

When the progress bar is full and the warmth bar is not, food and hydration is consumed to generate warmth. By default the metabolization equation is

1 food + 1 hydration ->  1 warmth

If it is not possible to generate warmth, food and hydration will not be consumed. If metabolization happened, The warmth generation indicator will light up for 1 second. 

## Gaining `progress`

*Other gains in exhaustion will be replaced by an equivalent gain in `progress`, except the hunger effect which will drain food and hydration directly.*


 | Action | Progress Increase | Units |
 |---|---|---|
 | Swimming | 0.025 | per meter |
 | Sprinting | 0.025 | per meter |
 | Walking | 0.001 | per meter |
 | Crouching | 0.002 | per meter |
 | Climbing | 0.002 | per meter |
 | Jumping | 0.01 | per jump |
 | Attacking an entity | 0.05 | per attack landed |
 | Taking [damage](https://minecraft.wiki/w/Damage) that is normally [protected by armor](https://minecraft.wiki/w/Armor#Damage_types) | 0.05 | per distinct instance of damage being received |
 | Breaking a block | 0.005 | per block broken |


# The Metabolism Effect

Metabolism adds a new effect called metabolism, obtained by eating foods that give warmth. Having this effect will cause `progress` to increase continuously. 

Unlike other effects, the metabolism effect will not be overridden when gaining another metabolism effect. All effects are saved and will be executed consecutively, stronger effects first. For an example, if the following effects are gained,

- Effect A: level 0, duration 10s
- Effect B: level 0, duration 20s
- Effect C: level 1, duration 5s

The resulting metabolism effect will last 35 seconds in total, level 1 for the first 5 seconds then dropping to a level 0 effect.

Higher level effects give more progress per tick, causing more frequent metabolizations. The effective warmth generated each second increases linearly with the level. 

 | Effect Sources | Effect Level | Effective Warmth/s |
 | --- | --- | --- |
 | normal food | 0 | 0.5 |
 | golden carrots/apples | 1 | 1.0 |
 | enchanted golden apples | 2| 1.5 |
 | no in-game sources | 3 | 2.0 |

and so on.



