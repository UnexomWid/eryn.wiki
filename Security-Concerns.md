# Rendering Sanitized Input

Most of the template types use JavaScript blocks of code, in order to provide flexibility. However, this can backfire if you are not careful.

Code execution is present in:

- **normal templates**

- **conditional templates** (the expression)

- **loop templates** (the iterator, and also the array)

- **component templates** (the context)

> While the iterator (in loop templates) is not directly executed, it is assigned to.
>
> However, the name of the iterator is fully controlled by the developer, so nothing bad should happen if you are careful.

Consider the following example:

```js
[|block_of_code|]
```

This simply runs the block of code, and renders the result. Therefore, something like this can be done:

```js
[| var x = 5 |]
The number is [|x|].
[| x = undefined |]
```

...which will be rendered as:

```js

The number is 5.
```

While this allows you to do many things, it is evident that this is dangerous if you trust any input.

Due to performance reasons, and to allow this flexibility, **eryn** trusts your input and only checks for rendering errors.

There are some limitations imposed by [N-API](https://nodejs.org/api/n-api.html) regarding the execution of JavaScript code, which are also listed [here](https://github.com/UnexomWid/eryn/wiki/Templates#code-execution).

The limitations are as follows:

- unlike `eval`, it does not allow the block of code to access the current lexical scope, and therefore also does not allow to access the [module scope](https://nodejs.org/api/modules.html#modules_the_module_scope), meaning that pseudo-globals such as `require` will not be available

- the block of code can access the [global scope](https://nodejs.org/api/globals.html). Function and `var` declarations in the code will be added to the [global](https://nodejs.org/api/globals.html#globals_global) object. Variable declarations made using `let` and `const` will be visible globally, but will not be added to the [global](https://nodejs.org/api/globals.html#globals_global) object

- the value of `this` is [global](https://nodejs.org/api/globals.html#globals_global) within the block of code

However, even with those limitations in place, things can still go wrong.

**!!! Therefore, it is highly recommended to sanitize ALL inputs that come from sources you have no control over. With great power comes great responsibility !!!**

## Disclaimer

As specified in the license of this project:

```
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```