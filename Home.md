# Runic Wiki

Welcome to the runic wiki! I hope you will enjoy your time here :-).

## Table of Contents

1. [Rune Configuration Documentation](Rune)<br>
   Configuration file which controls everything that runic does.
2. [Runestone Documentation](Runestone)<br>
   Intermediate Language file that stores information about the contents of a library.
3. [Runecross](#runecross)<br>
   Generate bindings for multiple platforms properly
4. [Extern System](#extern-system)<br>
   Refer to types that come from other libraries.
5. [Wrapper](#wrapper)<br>
   Create a wrapper for code that is either not exported into the library or not compatible with the C-ABI.
6. [How system include files are handled](#how-system-include-files-are-handled)<br>
   runic tries to be as host independent as possible. This of course also includes ignoring system headers (e.g.: `/usr/include/`) and such from the host system.
7. [Overwrite System](#overwrite)<br>
   Manually overwrite certain types or symbols (or aspects of them) in case runic just won't generate it as you like it.

## Runecross

Runic allows you to generate bindings that respect differences on multiple platforms. This is achieved through the Runecross system which derives its name from crossing multiple runestones. You can use this system by specifying some platforms in the [`platforms` entry](Rune#platforms-entry) of the rune file.

This would, as one would expect, generate bindings for Linux, Windows and Macos on the x86_64 architecture.

```yaml
version: 0
platforms:
  - Linux x86_64
  - Windows x86_64
  - Macos x86_64
from:
  static.linux: lib/linux/libsea.a
  static.windows: lib/linux/sea.lib
  static.macos: lib/macos/libsea.a
```

You can declare different values for different platforms by utilising [multi platform values](Rune#multi-platform-values).

If nothing is specified in the plaforms entry the platform of the host is used. These platform values are then used to generate a runestone per platform for the `from` language. How these multiple runestones are then used on the `to` side depends on the language how it is implemented. When generating bindings to odin it is handled like this:

```odin
// First a build tag is created that ensures that the code is only compilable on the specified platforms.
// One can disable this build tag by using the `to.no_build_tag` entry.
#+build linux amd64, windows amd64, darwin amd64
package sea

// Here is the Any Any code if some parts of the runestones are the same over all specified platforms.
fish :: struct {
    size:   fish_int,
    hunger: fish_float,
}

@(default_calling_convention="c")
foreign runic_sea {
    @(link_name="sea_fish_swim")
    fish_swim :: proc (f: ^fish) ---
}

// Then using the when statements platform-specific parts are separated. The most prominent part are usually the libraries.
when (ODIN_OS == .Linux) || (ODIN_OS == .Macos) {

fish_int :: i64
fish_float :: f64

}

when (ODIN_OS == .Linux) {
foreign import runic_sea "lib/linux/libsea.a"


@(default_calling_convention="c")
foreign runic_sea {
    @(link_name="sea_fish_render_on_linux")
    fish_render_on_linux :: proc(f: ^fish, delta_time: fish_float)
}

}

when (ODIN_OS == .Windows) {

foreign import runic_sea "lib/windows/sea.lib"

fish_int :: i32
fish_float :: f32

@(default_calling_convention="c")
foreign runic_sea {
    @(link_name="sea_fish_render_on_windows")
    fish_render_on_macos :: proc(f: ^fish, delta_time: fish_float)
}

}

when (ODIN_OS == .Macos) {

foreign import runic_sea "lib/macos/libsea.a"

@(default_calling_convention="c")
foreign runic_sea {
    @(link_name="sea_fish_render_on_macos")
    fish_render_on_macos :: proc(f: ^fish, delta_time: fish_float)
}

}
```

You could also generate the when statements a little bit differently by utilising the [`to.use_when_else` entry](Rune#touse_when_else-entry).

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

## Wrapper

Using the `wrapper` entry in the rune file you can generate a wrapper that wraps every function that is not visible in the library or not compatible with the C-ABI in a wrapper function that is visible in the library. For example if you have C code that looks like this:

`calc.h`

```c
static int multiply(int a, int b) {
    return a * b;
}

inline int divide(int a, int b) {
    return a / b;
}

extern int plus(int a, int b);
```

When parsing this code only the `plus` function would appear in the bindings because the other ones are not visible symbols of the library. Now you can use the `wrapper` entry and solve this:

`rune.yml`

```yaml
version: 0
wrapper:
  language: c
  in_headers: calc.h
  out_header: calc-wrapper.h
  out_source: calc-wrapper.c
```

The resulting wrapper will look like this:

`calc-wrapper.h`

```c
#include "calc.h"

extern int multiply_wrapper(int a, int b);
extern int divide_wrapper(int a, int b);
```

`calc-wrapper.c`

```c
#include "calc-wrapper.h"

int multiply_wrapper(int a, int b) {
    return multiply(a, b);
}

int divide_wrapper(int a, int b) {
    return divide(a, b);
}
```

Using the default settings the `wrapper.out_header` is automatically added to `from.headers`. You can disable this behaviour by setting `wrapper.add_header_to_from` to `false`. In case you have differences depending on the platform you can set `wrapper.multi_platform` to `true`. The following example shows how this would look like.

`calc-multi-plat.h`

```c
#ifdef __linux__
inline int divide_linux(int a, int b) {
    // linux specific stuff
}
#elif defined(__WIN32)
inline int divide_windows(int a, int b) {
    // windows specific stuff
}
#else
inline int divide_macos(int a, int b) {
    // macos specific stuff
}
#endif
```

`rune.yml`

```yaml
version: 0
platforms:
  - Linux x86_64
  - Windows x86_64
  - Macos x86_64
wrapper:
  language: c
  in_headers: calc-multi-platform.h
  out_header: calc-wrapper.h
  out_source: calc-wrapper.c
  multi_plaform: true
```

A separate file will be created for every platform. The files will be named in the following convention:

`calc-wrapper-Linux_x86_64.h`

```c
#include "calc-multi-plaform.h"

extern int divide_linux_wrapper(int a, int b);
```

`calc-wrapper-Linux_x86_64.c`

```c
#include "calc-multi-platform.h"

int divide_linux_wrapper(int a, int b) {
    return divide_linux(a, b);
}
```

On the `to` side you can then trim the `_wrapper` suffix:

`rune.yml`

```yaml
version: 0
platforms:
  - Linux x86_64
  - Windows x86_64
  - Macos x86_64
wrapper:
  language: c
  in_headers: calc-multi-platform.h
  out_header: calc-wrapper.h
  out_source: calc-wrapper.c
  multi_plaform: true
from:
  language: c
  headers: calc-multi-platform.h
to:
  language: odin
  out: calc.odin
  trim_suffix:
    functions: _wrapper
```

If you then build the wrapper:

```
cc -c -o calc-wrapper-Linux_x86_64.o calc-wrapper-Linux_x86_64.c
ar rs calc-wrapper-Linux_x86_64.o libcalc-wrapper-Linux_x86_64.a
```

You can add the resulting static library file to the additional libraries when generating bindings for odin:

`rune.yml`

```yaml
to:
  language: odin
  out: calc.odin
  add_libs.linux.x86_64: ./libcalc-wrapper-Linux_x86_64.a
  add_libs.windows.x86_64: ./calc-wrapper-Windows_x86_64.lib
  add_libs.macos.x86_64: ./libcalc-wrapper-Macos_x86_64.a
```
