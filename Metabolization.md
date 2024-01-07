# The HUD

![labelled image of the hud](https://github.com/lilypuree/Metabolism/assets/38712797/ac9e5aed-8d35-484f-a39d-1b6a2e1b324e)

1. Food bar
2. Hydration bar
3. Warmth generation indicator
4. Metabolization progress bar
5. Heat drain indicator

# Overview

Activities such as mining, sprinting, attacking or taking damage increases `foodExhaustionLevel` in vanilla Minecraft. In metabolism gain in exhaustion is replaced by gain in `progress`, shown in the hud by the metabolization progress bar. When `progress` reaches 1, the value will decrease by 1, and cause metabolization to occur. 

## Metabolization

When the progress bar is full and the warmth bar is not, food and hydration is consumed to generate warmth. By default the metabolization equation is

1 food + 1 hydration ->  1 warmth

If it is not possible to generate warmth, food and hydration will not be consumed. If metabolization happened, The warmth generation indicator will light up for 1 second. 

# The Metabolism Effect

