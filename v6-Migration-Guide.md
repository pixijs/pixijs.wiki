# Migration

[PixiJS 6](https://github.com/pixijs/pixi.js/releases/tag/v6.0.0) comes with few surface-level breaking changes. This document is **not complete**.

## `PIXI.resources` and `PIXI.systems`

These namespaces have been deprecated. The classes in them have been lifted to the `PIXI` namespace. For example, `PIXI.resources.VideoResource` → `PIXI.VideoResource`.

## Typings

If you're using TypeScript, make sure the follow is added to your tsconfig.json:

```js
{
  "compilerOptions": {
    "moduleResolution": "node",
    // Required for importing 3rd-party dependencies like EventEmitter3
    "esModuleInterop": true,
    // Loaders needs this to use the more strict mini-signal types
    "paths": {
      "mini-signals": [
        "node_modules/resource-loader/typings/mini-signals.d.ts"
      ]
    },
    "baseUrl": "./",
  }
}
```