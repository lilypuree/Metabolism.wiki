# The Warmth Bar

https://github.com/lilypuree/Metabolism/assets/38712797/08becf99-ef09-49c1-83a5-00f96984ce04

Metabolism replaces the vanilla food bar with the warmth bar. In place of the meat shanks are the yellow warmth orbs. Warmth orbs can be full, half full, empty or be replaced with heat orbs. 

## Regenerating Health with Warmth

Warmth is used to regenerate health naturally. The regeneration speed depends on how much warmth you have relative to the current health.

 | Type | Condition | Description | 
 | --- | --- | --- |
 | Fast Regeneration | warmth > health | 1 warmth -> 1 health every 0.5s |
 | Slow Regeneration | warmth < health | 1 warmth -> 1 health every 2s |


## Gaining Warmth

- [Some environment effects](https://github.com/lilypuree/Metabolism/wiki/Environment-Effects#warmth-effects) give warmth.
- 

# Heat orbs

- When subject to various environment effects, a part of the warmth bar will be converted to heat orbs, impacting health regeneration.
- The amount of heat you have will converge towards the combined heat target(link) of environment effects. 
- Red orbs indicate hotness, Blue orbs coldness. 
- Will go back to 0 if no effects are being applied.

