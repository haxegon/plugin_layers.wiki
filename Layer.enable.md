``` haxe
Layer.enable();
```

Manually enable the Layers plugin.

All Haxegon plugins have an `enable()` function, which is optional. You normally don't need to call this unless you're doing something complicated.

### Example:
``` haxe
import haxegon.*;

class Main{
  function init(){
    //Manually enable the Layers plugin.
    Layer.enable();
  }

  function update(){
  }
}
```