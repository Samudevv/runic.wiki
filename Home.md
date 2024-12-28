# Runic Wiki

Welcome to the runic wiki! I hope you will enjoy your time here :-).

## Table of Contents

1. [Rune Configuration Documentation](Rune)<br>
   Configuration file which controls everything that runic does.
2. [Runestone Documentation](Runestone)<br>
   Intermediate Language file that stores information about the contents of a library.
3. [Extern System](#extern-system)<br>
   Refer to types that come from other libraries.
4. [Wrapper](#wrapper)<br>
   Create a wrapper for code that is either not exported into the library or not compatible with the C-ABI.
5. [How system include files are handled](#how-system-include-files-are-handled)<br>
   runic tries to be as host independent as possible. This of course also includes ignoring system headers (e.g.: `/usr/include/`) and such from the host system.
6. [Overwrite System](#overwrite)<br>
   Manually overwrite certain types or symbols (or aspects of them) in case runic just won't generate it as you like it.

## Extern System

The extern system can be used to properly reference types that are defined outside of the library from which the runestone is generated. Consider this example:

`draw.h`

```c
#include <cairo.h>

extern void draw_stuff(cairo_t* cr);
```

Here the cairo rendering library is used. Ideally we would not want `cairo_t` to be added as part of our library. Therefore you can make runic detect that this type comes from an external source, like this:

`rune.yml`

```yaml
from:
  language: c
  shared: libdraw.so
  headers: draw.h
  extern:
    - "path_to_cairo/cairo.h"
```

Now runic detects cairo_t as coming from an external source and it will be added to the runestone like this:

```ini
[extern]
cairo_t = "path_to_cairo/cairo.h" #Opaque

[symbols]
func.draw_stuff = #Untyped cr #Extern cairo_t #Attr Ptr 1 #AttrEnd
```

In this case `cairo_t` is an opaque type, but the complete type will be added to the runestone just in the case no source is defined in `from.extern.sources`. So now we come to the `from` side. How do you now deal with extern types when generating bindings. If you generate bindings for odin this works as follows:

`rune.yml`

```yaml
to:
  language: odin
  package draw
  out: draw.odin
  extern:
    sources:
      "path_to_cairo/cairo.h": "vendor:cairo"
```

On the `from` side you can now assign a odin specific import path to the source. `vendor:cairo` does not actually exist, but you can enter any import path and when generating the bindings the package will be imported and the correct prefix (`cairo` in this case) will be prefixed everytime a type from the package is referenced. This is how the generated odin bindings would look like:

`draw.odin`

```odin
package draw

import "vendor:cairo"

foreign import runic_draw "system:draw"

@(default_calling_convention = "c")
foreign runic_draw {
    @(link_name = "draw_stuff")
    draw_stuff :: proc "c" (cr: ^cairo.cairo_t) ---
}
```

But there is an issue. In the theoretical package `vendor:cairo` the type `cairo_t` is actually called `context_t`. So how do you handle this. You just need to make a small addition to the rune file:

`rune.yml`

```yaml
to:
  language: odin
  package draw
  out: draw.odin
  extern:
    sources:
      "path_to_cairo/cairo.h": "vendor:cairo"
    remaps:
      "cairo_t": "context_t"
```

You need to assign a remap to `cairo_t` and then the bindings will look like this and compile perfectly:

`draw.odin`

```odin
package draw

import "vendor:cairo"

foreign import runic_draw "system:draw"

@(default_calling_convention = "c")
foreign runic_draw {
    @(link_name = "draw_stuff")
    draw_stuff :: proc "c" (cr: ^cairo.context_t) ---
}
```
