
***
## Overview 

There are cases that cannot be solved with PixiJS API's directly. 

Wait, if we already have one demo, why cant just add the code it to pixi vanilla? The problem is that all those solutions are limited and we cant guarantee that they work in general cases. For some of them we cant even produce documentation because it takes time to explain all the tricks.

Many of those cases exists in limbo for years state because **there is not enough input from community to make stable APIs and docs**. 

Nobody is at fault, its just PixiJS team is small and front of works is very big. If you produce modifications of any demos, please submit them to us through issues or at forums, we'll add it in the list and one day small collection of hacks will be reborn as a feature!

Please look in [Gotchas](v4-Gotchas) too.

## PIXI.Transform

### Ignore parent scale & rotation

Its possible to ignore parts of parent transform, if you know how Matrices work. Method also works in v4 (with TransformStatic).

https://www.pixiplayground.com/#/edit/qjI_XLeNbxnRmI~2Mndwg

## PIXI.Sprite

### Pixel-Perfect interaction

PixiJS cannot detect pixels with alpha=0, so we have to take it in our hands.

[First demo](https://www.pixiplayground.com/#/edit/EOxtz6zy7rsr2ryzzPNBC) allows to generate hitmap, 1 bits per pixel of baseTexture, and use it for perfect mouseover.

[Second demo](https://www.pixiplayground.com/#/edit/E0zWdinWc3u0ay~Qgg3iF) stores all the colors, 4 bytes per pixel, and allows to detect colors, it returns an array of 4 elements, [R,G,B,A], which are converted to hex tint for sample square.