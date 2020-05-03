# Installation

Installing **eryn** is pretty straightforward.

```shell
npm i eryn --save
```

If a prebuild is available for your platform, you're good to go. If not, see below [Compiling the package](#Compiling-the-package).

## Prebuilds

|                    OS                   | Arch |                  Compiler                 |  Node  | ABI |
|:---------------------------------------:|:----:|:-----------------------------------------:|:------:|:---:|
|  Windows 10.0.18362 (SDK 10.0.17763.0)  | ia32 |             MSVC 19.24.28316.0            | 13.0.0 |  79 |
|  Windows 10.0.18362 (SDK 10.0.17763.0)  |  x64 |             MSVC 19.24.28316.0            | 13.0.0 |  79 |
| Fedora 32 (Linux 5.6.8-300.fc32.x86_64) | ia32 | GCC 10.0.1 20200328 (Red Hat 10.0.1-0.11) | 14.0.0 |  83 |
| Fedora 32 (Linux 5.6.8-300.fc32.x86_64) |  x64 | GCC 10.0.1 20200328 (Red Hat 10.0.1-0.11) | 14.0.0 |  83 |

## Compiling the package

If a prebuild isn't available for your platform, the package will need to be compiled. This is automatically done during the installation.

You'll need a C/C++ compiler toolchain for your platform, as well as [CMake](https://cmake.org) (3.0 or newer). If either of those is missing, you'll see an error message.

If you plan on using [Heroku](https://www.heroku.com), and there isn't a prebuild available that works, read [this](https://github.com/cmake-js/cmake-js#heroku).

Here are the requirements for each platform:

|  Platform  |                                                                              Compiler                                                                             | Build Tools                                                                                                                             |
|:----------:|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------:|-----------------------------------------------------------------------------------------------------------------------------------------|
| Windows    | [Visual C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools) or [Visual Studio Community](https://visualstudio.microsoft.com/vs/community) | [CMake](https://cmake.org) (v3.0 or higher)                                                                                             |
| Unix/POSIX | [GCC](https://gcc.gnu.org) or [Clang](https://clang.llvm.org)                                                                                                     | [CMake](https://cmake.org) (v3.0 or higher) + [Ninja](https://ninja-build.org/manual.html) or [Make](https://www.gnu.org/software/make) |

If you want to manually compile the package, run:

```shell
npm run rebuild
```

You can also directly run [cmake-js](https://github.com/cmake-js/cmake-js):

```shell
npx cmake-js compile
```

There's also the option to globally install [cmake-js](https://github.com/cmake-js/cmake-js):

```shell
npm i -g cmake-js

cmake-js compile
```

> If you want to compile for Node.js 10+, use [cmake-js](https://github.com/cmake-js/cmake-js) v6.0.0 or newer.
>
> Otherwise, use [cmake-js](https://github.com/cmake-js/cmake-js) v5.

# Quick examples

Here's an example that shows a glimpse of what **eryn** can do.

> Note: if you don't like the syntax, see below [Changing the syntax](#Changing-the-syntax).

**test.js**

```js
var path = require("path");
var eryn = require("eryn");

// Pass the absolute path to the file. Relative paths might not be safe.
var data = eryn.render(path.join(__dirname, "test.eryn"), {
    firstName: "Tyler",
    lastName: "Bounty",
    greeting: "Hey there",
    numbers: [10, 20, 30, 40]
});
```

**test.eryn**

```js
Welcome, [|context.firstName|] [|context.lastName|]!

[|? context.greeting.length > 5 |]
The greeting has more than 5 characters!
[|end?|]

This is a basic loop:
[|@ num : context.numbers|]
Current number: [|num|]
[|end@|]

There is also support for components!
[|% comp.eryn : {message: "Hello"} |]
This is some content for the component!
It can use the component context: [|context.message|]
[|/|]

And self-closing components too!
[|% comp2.eryn : {test: "world"} /|]
```

**comp.eryn**

```js
This is a component!

It has context which is automatically stringified: [|context|]
...and works as usual: [|context.message|]

And also some content:
[|content|]
```

**comp2.eryn**

```js
Hello, [|context.test|]!
This is a self closing component with no content!
```

The **render** function will return an `ArrayBuffer`, containing:

```
Welcome, Tyler Bounty!


The greeting has more than 5 characters!


This is a basic loop:

Current number: 10

Current number: 20

Current number: 30

Current number: 40


There's also support for components!
This is a component!

It has context which is automatically stringified: {"message":"Hello"}
...and works as usual: Hello

And also some content:

This is some content for the component!
It can use the component context: Hello


And self-closing components too!
Hello, world!
This is a self closing component with no content!
```

You can use this buffer however you want (e.g. write it to a file, use it as-is, etc).

## Changing the syntax

If you don't like the default syntax, you can change it by calling the `setOptions` function before rendering the file. Here's an example:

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

eryn.render(...);
```

> Note: you can call the `setOptions` function as many times as you want.
> Changes will take effect immediately.

The files can now be written using this syntax. Here's how the first file would look:

**test.eryn**

```js
Welcome, {{context.firstName}} {{context.lastName}}!

{{if context.greeting.length > 5 }}
The greeting has more than 5 characters!
{{endif}}

This is a basic loop:
{{for num of context.numbers}}
Current number: {{num}}
{{endfor}}

There is also support for components!
{{component comp.eryn with {message: "Hello"} }}
This is some content for the component!
It can use the component context: {{context.message}}
{{endcomp}}

And self-closing components too!
{{component comp2.eryn with {test: "world"} self}}
```

This will give the exact same result.

> Note: you have to change the syntax in all files.
>
> Also: change the syntax wisely. Otherwise, you might run into some problems (see [here](https://github.com/UnexomWid/eryn/wiki/Options#remarks)).