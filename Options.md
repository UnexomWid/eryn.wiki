# Changing Options

The behavior of the compiler and renderer can be changed through various options.

Simply use the `setOptions` function.

```js
eryn.setOptions({
    optionName: "value",
    someBool: true,
    ....
});
```

It only accepts one parameter: an `Object` containing properties in the form `optionName: newValue`.

## Exceptions

If an option name or value is invalid (e.g. option name doesn't exist, value is `String` instead of `bool`), it is ignored. No exceptions are thrown.

# List of options

Below is a list of all available options.

|           Name           |  Type  | Default | Description                                                                                                                                                                                                                                                                                                                                                                                                  |
|:------------------------:|:------:|:-------:|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|        bypassCache       |  bool  |  false  | If true, the `render` function will always (re)compile files, even if they are present in the cache. This is useful while developing, as you can edit files on the fly. If the file is present in the cache, the old compiled data is deleted                                                                                                                                                                |
|    throwOnEmptyContent   |  bool  |  false  | If true, the `render` function will throw an exception if you attempt to use `content` when it is undefined (e.g. in a self-closed component)                                                                                                                                                                                                                                                                |
|    throwOnMissingEntry   |  bool  |  false  | If true, the `render` function will throw an exception if a file is not present in the cache when rendering that file. This is useful if you want to manually compile all files and prevent path-related errors (i.e. not the same path as in the cache, which results in recompilation). In other words, the `render` function will no longer automatically compile files that are not present in the cache |
|  throwOnCompileDirError  | bool   |  false  | If true, the `compileDir` function will throw an exception, instead of showing an error, when a file in the directory fails to compile                                                                                                                                                                                                                                                                       |
|   ignoreBlankPlaintext   |  bool  |  false  | If true, the compiler will ignore plaintext that only contains whitespace characters (i.e. `\r`, `\n`, `\t` and space). This is useful if you write consecutive templates on new lines for clarity, but you want them to be rendered directly one after the other with no spaces or lines between. You can use this for rendering binary files                                                               |
|       logRenderTime      |  bool  |  false  | If true, the render time (in microseconds) will be logged every time the `render` function is executed                                                                                                                                                                                                                                                                                                       |
|     workingDirectory     | string |    .    | The working directory used for compiling and rendering via relative paths                                                                                                                                                                                                                                                                                                                                    |
|      templateEscape      |  char  |    \\   | The character which escapes a `templateEnd` marker                                                                                                                                                                                                                                                                                                                                                           |
|       templateStart      | string |   [\|   | The string which marks the start of a template                                                                                                                                                                                                                                                                                                                                                               |
|        templateEnd       | string |   \|]   | The string which marks the end of a template                                                                                                                                                                                                                                                                                                                                                                 |
|      commentTemplate     | string |    //   | The string which marks the template as a comment template                                                                                                                                                                                                                                                                                                                                                    |
|    commentTemplateEnd    | string |  //\|]  | The string which marks the end of a comment template                                                                                                                                                                                                                                                                                                                                                         |
|       voidTemplate       | string |    #    | The string which marks the template as a void template                                                                                                                                                                                                                                                                                                                                                       |
|     conditionalStart     | string |    ?    | The string which marks the template as a conditional template start (like `if`)                                                                                                                                                                                                                                                                                                                              |
|      conditionalEnd      | string |   end?  | The string which marks the template as a conditional template end (like `endif`)                                                                                                                                                                                                                                                                                                                             |
| invertedConditionalStart | string |    !    | The string which marks the template as an inverted conditional template start                                                                                                                                                                                                                                                                                                                                |
|  invertedConditionalEnd  | string |   end!  | The string which marks the template as an inverted conditional template end                                                                                                                                                                                                                                                                                                                                  |
|         loopStart        | string |    @    | The string which marks the template as a loop template start (like `for`)                                                                                                                                                                                                                                                                                                                                    |
|          loopEnd         | string |   end@  | The string which marks the template as a loop template end (like `endfor`)                                                                                                                                                                                                                                                                                                                                   |
|       loopSeparator      | string |    :    | The string which separates the iterator from the array (like `of` in `for ... of ...`)                                                                                                                                                                                                                                                                                                                       |
|        loopReverse       | string |    ~    | The string which marks the loop as a reverse loop (i.e. will iterate in reverse order)                                                                                                                                                                                                                                                                                                                       |
|      componentStart      | string |    %    | The string which marks the template as a component template start                                                                                                                                                                                                                                                                                                                                            |
|       componentEnd       | string |    /    | The string which marks the template as a component template end                                                                                                                                                                                                                                                                                                                                              |
|    componentSeparator    | string |    :    | The string which separates the component name from the context                                                                                                                                                                                                                                                                                                                                               |
|       componentSelf      | string |    /    | The string at the end of the template which marks the component as self-closing                                                                                                                                                                                                                                                                                                                              |

## Example

By using the `setOptions` function, you can change the syntax however you like.

Here's an example which was previously shown.

```js
eryn.setOptions({
    templateStart: "{{",
    templateEnd: "}}",

    conditionalStart: "if",
    conditionalEnd: "endif",

    loopStart: "for",
    loopEnd: "endfor",
    loopSeparator: "of",
    
    componentStart: "component",
    componentEnd: "endcomp",
    componentSeparator: "with",
    componentSelf: "self"
});
```

After setting those options, the syntax looks like this:

```js
{{block_of_code}}

{{if expression}}
body
{{endif}}

{{for iterator of array}}
body
{{endfor}}


{{component comp_path}}
content
{{endcomp}}

{{component comp_path self}}

{{component comp_path with context}}
content
{{endcomp}}

{{component comp_path with context self}}
```

This is just an example. You can change the syntax however you want.

## Remarks

When changing the syntax, you need to be careful, especially with the `templateEnd` option.

Consider `templateEnd = "}}"`. Here's an example of what could go wrong:

```js
{{component comp.eryn with { test: { hello: "world"}} }}
```

Due to performance reasons, the compiler looks for the first occurrence of `}}`, starting after the component template start marker. The first occurrence is here:

```js
{{component comp.eryn with { test: { hello: "world"}} }}
                                                   ^^
```

So, the compiler marks that as the template end, which may lead to problems.

The solution is to use the `templateEscape` marker:

```js
{{component comp.eryn with { test: { hello: "world"\}} }}
```

Now, that occurrence will be marked as escaped, so the next occurrence will be chosen:

```js
{{component comp.eryn with { test: { hello: "world"\}} }}
                                                    ^^ (escaped)
{{component comp.eryn with { test: { hello: "world"\}} }}
                                                       ^^
```

Here's another example:

```js
{{component comp.eryn with { test: { hello: "world"}}}}
                                                   ^^
```

The escape will be done as follows:

```js
{{component comp.eryn with { test: { hello: "world"}\}}}
                                                     ^^ (escaped)
{{component comp.eryn with { test: { hello: "world"}\}}}
                                                      ^^
```

> Tip: the escape character advances the index by **1**.
>
> Therefore, placing the escape character like this:
> 
> ```js
> {{component comp.eryn with { test: { hello: "world"\}}}}
>                                                     ^^ (escaped)
> {{component comp.eryn with { test: { hello: "world"\}}}}
>                                                      ^^
> ```
>
> ...will still lead to problems.

The escape character can be used in all template types in order to escape `templateEnd`:

- Normal / Comment / Void templates

- Conditional / Inverted Conditional templates

- Loop templates (the array part)

- Component templates

## Syntax Tips

In general, you need to be careful about these things:

- `templateEnd`: should not appear anywhere in the template (can be solved with `templateEscape`)

- `loopSeparator`: should not appear anywhere in the iterator

- `componentSeparator`: should not appear anywhere in the component path

- `conditionalEnd`: should not begin with `conditionalStart` (as the conditional start is checked first, so a template will always be marked as a conditional template start in this case)

- `invertedConditionalEnd`: should not begin with `invertedConditionalStart` (as the inverted conditional start is checked first, so a template will always be marked as an inverted conditional template start in this case) <sup>since 0.2.0</sup>

- `loopEnd`: should not begin with `loopStart` (as the loop start is checked first, so a template will always be marked as a loop template start in this case)

- `componentEnd`: should not begin with `componentStart` (as the component start is checked first, so a template will always be marked as a component template start in this case)

- `commentTemplateEnd`: should not be equal to `templateEnd` <sup>since 0.2.0</sup>