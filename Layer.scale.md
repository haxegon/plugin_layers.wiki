``` haxe
Layer.scale(layername:String, scale:Float, [pivotx = 0, pivoty = 0]);
```

Scales a layer. Default is 1. To set the horizontal scale and vertical scale separately, see [Layer.scalex](https://github.com/haxegon/plugin_layers/wiki/Layer.scalex), [Layer.scaley](https://github.com/haxegon/plugin_layers/wiki/Layer.scaley), and [Layer.scalexy](https://github.com/haxegon/plugin_layers/wiki/Layer.scalexy).
  * `layername`: The name of the layer to check.
  * `scale`: Amount to scale the layer. 1.0 is normal size.
  * `pivotx/pivoty`: Optional. Specify the pivot point to scale around. Default is top left. Can use `Gfx.CENTER`, `Gfx.TOP`, `Gfx.BOTTOM`, `Gfx.LEFT` and `Gfx.RIGHT` constants here.

### Example:
``` haxe
import haxegon.*;

class Main{
  function init(){
    Layer.create("foreground");
    Layer.attach("foreground");

    //Set the scale of the "foreground" layer to half.
    //Pivot around the centre.
    Layer.scale("foreground", 0.5, Gfx.CENTER, Gfx.CENTER);
      
    Layer.drawto("foreground");
    for (i in 0 ... 200){
      //Draw 200 random circles on the "foreground" layer
      Gfx.fillcircle(Random.int(0, Gfx.screenwidth), Random.int(0, Gfx.screenheight), Random.int(50, 80), Col.hsl(Random.int(0, 360), 0.5, 0.5));
    }
    Gfx.drawtoscreen();
  }

  function update(){
    //Press ARROW KEYS to change the scale of the "foreground" layer
    var currentscale:Float = Layer.getscale("foreground");
      
    if (Input.pressed(Key.LEFT) || Input.pressed(Key.DOWN)){
      Layer.scale("foreground", currentscale * 0.9, Gfx.CENTER, Gfx.CENTER);
    }else if (Input.pressed(Key.RIGHT) || Input.pressed(Key.UP)){
      Layer.scale("foreground", currentscale * 1.1, Gfx.CENTER, Gfx.CENTER);
    }
  }
}
```