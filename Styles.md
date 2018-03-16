# Styles
## The style engine
The style engine makes it easy to update the appearance of elements without
having to update the code. You can set properties for a group of elements, and
even switch between stylesheets on-the-fly.

Keep in mind that style parsing is memory-intensive, and you may get out of
memory errors on low-end setups.

By default, a document creates a blank stylesheet. Obsiously, you can set your
own one. The `wonderful.Wonderful:addDocument` method accepts the `style`
keyword argument, which can be a string, a stream, or a position-aware text
buffer.

```lua
local wmain = Wonderful()


local document = wmain:addDocument {
  style = io.open("/usr/share/my-program/my-program.wsf", "r")
}
```

If you pass a stream, it'll be closed automatically.

More control can be achieved by using a style instance. The `wonderful.style`
module exports two similar classes: `Style` and `WonderfulStyle`. The latter is
a `Style` subclass that adds the built-in properties and selectors (we'll talk
about them later). So use it unless you need to go crazy.

There are two ways of constructing an instance: building and initializing.

Building means that you set options by chaining methods, like `addTypes`,
`addVars`, etc. Load the stylesheet after you're done setting parsing options,
using one of the `parse` functions (`parseFromString`, `parseFromStream`, and
others).

```lua
local wstyle = require("wonderful.style")

local components = require("my-program.components")
local myprogram = require("my-program")

local style = wstyle.WonderfulStyle():addTypes({
  Rect = components.Rectangle
}):addProperties({
  test = myprogram.TestProperty
}):parseFromStream(io.open("/usr/share/my-program/style.wsf", "r"))
```

It's worth noting that `parseFromStream` automatically closes the passed stream.

The same can be achieved with the initializer way: You pass the options as
keyword arguments to the constructor.

```lua
local wstyle = require("wonderful.style")

local components = require("my-program.components")
local myprogram = require("my-program")

local style = wstyle.WonderfulStyle {
  types = {
    Rect = components.Rectangle
  },
  properties = {
    test = myprogram.TestProperty
  },
  stream = io.open("/usr/share/my-program/style.wsf", "r")
}
```

The returned instance will contain the interpreter context (the AST, variables,
types, and so on) by default. It allows the instance to be imported in other
stylesheets, but it also consumes quite a lot of memory. To strip the context
information, use `stripContext` method.

You can make the document use the instance by passing it as the `style` keyword
argument, just like you do with strings and streams.

```lua
local wmain = Wonderful()
local document = wmain:addDocument {
  style = WonderfulStyle {
    types = {
      Rect = components.Rectangle
    },
    properties = {
      test = myprogram.TestProperty
    },
    stream = io.open("/usr/share/my-program/style.wsf", "r")
  }:stripContext()
}
```

## The style language
**TODO**
