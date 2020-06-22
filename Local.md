# Local Object <sup>since 0.2.0</sup>

A `local` object is an object used to store data locally.

The data can only be accessed in the file/string in which it was stored.

## Examples

The `local` object can be used to store variables. This:

```js
[|# local.name = "Tyler" |]
Hello, [|local.name|]!
```

...will be rendered as:

```js

Hello, Tyler!
```

> Note: the first template is of type `void` (read more [here](https://github.com/UnexomWid/eryn/wiki/Templates#void-template-since-020))

Consider the following example involving components. This:

**file.eryn**

```js
[|# local.name = "Tyler" |]

Main file local before: [| local |]

[|% comp.eryn /|]

Main file local after: [| local |]

Hello, [| local.name |]!
```

**comp.eryn**

```js
Component local: [| local |]
```

...will be rendered as:

```js

Main file local before: {"name":"Tyler"}

Component local: {}

Main file local after: {"name":"Tyler"}

Hello, Tyler!
```

As you can see, the component can't see the local stored in this file. Think of it like this:

```js
var backup = local;
local = {};
// Render the component here.
local = backup;
```

## Loop Iterators

Loop iterators are stored in the `local` object. Consider the following context:

```js
{
    items:  [0, 1, 2],
    items2: ["foo", "bar"]
}
```

This:

```js
[|@ item : context.items |]
[| item |]
[| end |]
```

...will be rendered as:

```js
0
1
2
```

Here, `item` is actually part of the `local` object. Behind the scenes, the compiler converts:

```js
[| item |]
```

...to:

```js
[| local["item"] |]
```

So, the following blocks are equal:

```js
[|@ item : context.items |]
[| item |]
[| end |]
```

```js
[|@ item : context.items |]
[| local["item"] |]
[| end |]
```

This conversion only applies to loop iterators. This:

```js
[|@ item : context.items |]
[| item |]
[| end |]

[| item |]
```

...will actually be:

```js
[|@ item : context.items |]
[| local["item"] |]
[| end|]

[| item |]
```

If you have nested loops with iterators that share the same name, you won't be able to see the iterator in the parent loop. This:

```js
[|# local.x = "Hello" |]

Local: [| local |]
[|@ item : context.items |]
    ----
    Local: [| local |]
    [|@ item : context.items2 |]
        ====
        Local: [| local |]
        ====
    [|end|]
    Local: [| local |]
    ----
[|end|]
Local: [| local |]
```

...will be rendered as:

```js


Local: {"x":"Hello"}

    ----
    Local: {"x":"Hello","item":0}
    
        ====
        Local: {"x":"Hello","item":"foo"}
        ====
    
        ====
        Local: {"x":"Hello","item":"bar"}
        ====
    
    Local: {"x":"Hello","item":0}
    ----

    ----
    Local: {"x":"Hello","item":1}
    
        ====
        Local: {"x":"Hello","item":"foo"}
        ====
    
        ====
        Local: {"x":"Hello","item":"bar"}
        ====
    
    Local: {"x":"Hello","item":1}
    ----

    ----
    Local: {"x":"Hello","item":2}
    
        ====
        Local: {"x":"Hello","item":"foo"}
        ====
    
        ====
        Local: {"x":"Hello","item":"bar"}
        ====
    
    Local: {"x":"Hello","item":2}
    ----

Local: {"x":"Hello"}
```

In the above example, you can see how the `local` object changes.

If the iterator name contains dots, it's still stored at the root of the `local` object. Here's an example:

```js
[|# local.x = {} |]

[|@ x.iterator : context.array |]
    [|x.iterator|]
[|end|]
```

Here's what the `local` object looks like inside the loop:

```
{ "x": {}, "x.iterator": ... }
```

You can see that it's not a property named `iterator` inside of `x`, but a root property instead.

## Remarks

You should always use the `local` object when defining local variables. However, you may also use the `context` object if you need to.

Just like `context`, `local` can be used as a normal JavaScript object. The following code will run just fine.

```js
[|# local.items = [0, 1, 2] |]

[|@ item : local.items |]
    [|item|]
[|end|]
```