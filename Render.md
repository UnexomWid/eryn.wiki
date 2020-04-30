# Rendering a file

To render a file, simply use the `render` function. If the file is not present in the cache, it will be compiled and added to the cache.

```js
eryn.render("/path/to/file.eryn", {...});
```

It is recommended to pass the absolute path to the file, for the reasons specified [here](https://github.com/UnexomWid/eryn/wiki/Compiling#Compiling-files).

```js
eryn.render(path.join(__dirname, "file.eryn"), {...});
```

The first argument is the file path, while the second argument is the `context` object (more info [here](https://github.com/UnexomWid/eryn/wiki/Context)).

Please note that you have to pass an object as the second argument for the context, even if it is an empty object. If you don't, an exception will be thrown.

The `render` function returns a `Buffer` containing the rendered data. It returns a buffer instead of a string because the compiler and renderer were purposely designed to work with raw binary data. This means that **eryn** can be also be used with binary files (or any type of files, really), so the engine is not limited to just server-side rendering.