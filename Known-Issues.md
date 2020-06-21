This is a list of known issues, ordered by the versions. Please read this before posting an issue.

If an issue is not marked as fixed, it persists across all newer versions (starting with the version that mentions the issue).

#### 0.2.0

- [[#20](https://github.com/UnexomWid/eryn/issues/20)] the `local` and `context` objects cannot have their references modified (i.e. directly assigning to either of those will not work)

#### 0.1.0

- [[#3](https://github.com/UnexomWid/eryn/issues/3)] the `render` function segfaults if the output size is 0 (e.g. when the file only contains a conditional template which is false). This results in a crash
    * [[e0f8ace](https://github.com/UnexomWid/eryn/commit/e0f8acebb5c8f5358f2d202d097a5fcc372af3d6)] Fixed in 0.2.0

- [[#4](https://github.com/UnexomWid/eryn/issues/4)] the expression `{}` in a conditional template will be evaluated as `false` instead of `true`