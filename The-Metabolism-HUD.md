# Parts of the HUD

![labelled image of the hud](https://github.com/lilypuree/Metabolism/assets/38712797/ac9e5aed-8d35-484f-a39d-1b6a2e1b324e)

1. Food bar
2. Hydration bar
3. Warmth generation indicator
4. Metabolization progress bar
5. Heat drain indicator

# The Food & Hydration bar

## How to read the bar

 The food and hydration bars can be confusing at first. [See the bars in action] to see how it works. 

Any two-digit number `10a + b` will be represented by `a` tens and `b` ones. Each of the 9 sections of the food / hydration bars can represent both ones and tens at the same time, by the four states in the table below.

 | State | Value |
 | --- | --- |
 | ![Empty Section](https://github.com/lilypuree/Metabolism/assets/38712797/502285bc-3391-4c18-b80d-9d6ce1bd8ff3)| 00 |
 | ![Interior Section Food](https://github.com/lilypuree/Metabolism/assets/38712797/e7d491d8-05ea-48f2-a58f-ff74c380eb55) or ![Interior Section Hydration](https://github.com/lilypuree/Metabolism/assets/38712797/021a4f81-99c5-426f-8f3d-775c4e3d16a8) | 01 |
 | ![Exterior Section Food](https://github.com/lilypuree/Metabolism/assets/38712797/2cc23140-2cba-40a1-b6fd-c71d471d9a4a) or ![Exterior Section Hydration](https://github.com/lilypuree/Metabolism/assets/38712797/e024eb9b-895d-479e-8ce7-0a5082d10b0c) | 10 |
 | ![Full Section Food](https://github.com/lilypuree/Metabolism/assets/38712797/dba7f5de-c8f4-4c20-9cce-cbb6e6836976) or ![Full Section Hydration](https://github.com/lilypuree/Metabolism/assets/38712797/a3450c4b-a7d1-46bc-a68d-410ff64f2941) | 11 |

Thus the HUD in the image above has 48 food and 52 hydration. 

In practice, the actual value of the bar hardly matters, so even if you can't decipher what the bars represent immediately, don't worry. Just take care of it when it is completely empty, full, or if one bar is much higher than another (the more visible tens matter) 










