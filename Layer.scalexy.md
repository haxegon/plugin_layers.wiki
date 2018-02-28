``` haxe
Layer.scalexy(layername:String, xscale:Float, yscale:Float, [pivotx = 0, pivoty = 0]);
```

Scales a layer *horizontally* and *vertically*. Default is 1 for both. This is the same as calling both [Layer.scalex](https://github.com/haxegon/plugin_layers/wiki/Layer.scalex) and [Layer.scaley](https://github.com/haxegon/plugin_layers/wiki/Layer.scaley) separately. If you want to scale evenly, use [Layer.scale](https://github.com/haxegon/plugin_layers/wiki/Layer.scale) instead.
  * `layername`: The name of the layer to check.
  * `xscale`: Amount to scale the layer horizontally. 1.0 is normal size.
  * `yscale`: Amount to scale the layer vertically. 1.0 is normal size.
  * `pivotx/pivoty`: Optional. Specify the pivot point to scale around. Default is top left. Can use `Gfx.CENTER`, `Gfx.TOP`, `Gfx.BOTTOM`, `Gfx.LEFT` and `Gfx.RIGHT` constants here.

### Example:
See [Layer.scalex](https://github.com/haxegon/plugin_layers/wiki/Layer.scalex) and [Layer.scaley](https://github.com/haxegon/plugin_layers/wiki/Layer.scaley) for examples.
