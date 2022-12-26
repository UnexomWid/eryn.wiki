This is a list of known issues, ordered by the versions. Please read this before posting an issue.

If an issue is not marked as fixed, it persists across all newer versions (starting with the version that mentions the issue).

#### 0.3.0

- [[#49](https://github.com/UnexomWid/eryn/pull/49)] Comment templates use the wrong template end marker
    * [[4edc4a5](https://github.com/UnexomWid/eryn/pull/49/commits/5badb8f148dd3999a6cae6a1a0f86efefa4c2a1b)] Fixed in 0.3.3

#### 0.2.2

- [[#29](https://github.com/UnexomWid/eryn/pull/29)] Express engine render path replaces `/` with `\` on Windows, leading to cache misses
    * [[4edc4a5](https://github.com/UnexomWid/eryn/pull/29/commits/4edc4a5484e0ac20cc2c82db6f608acf5010646d)] Fixed in 0.2.3

- [[#28](https://github.com/UnexomWid/eryn/issues/28)] path relativity is not correctly determined on Windows
    * [[375d54d](https://github.com/UnexomWid/eryn/commit/79fa2efc40fe7b199c4e6d386f33b5f3f7e7d64f)] Fixed in 0.2.3

#### 0.2.0

- [[#20](https://github.com/UnexomWid/eryn/issues/20)] the `local` and `context` objects cannot have their references modified (i.e. directly assigning to either of those will not work)

- [[#38](https://github.com/UnexomWid/eryn/issues/38)] very rarely, the process crashes with the SIGSEGV signal when the user uses loops
    * [[802033f](https://github.com/UnexomWid/eryn/commit/802033fc4c3604f74ede8830da78729725ff4497)] Fixed in 0.2.7

#### 0.1.0

- [[#3](https://github.com/UnexomWid/eryn/issues/3)] the `render` function segfaults if the output size is 0 (e.g. when the file only contains a conditional template which is false). This results in a crash
    * [[e0f8ace](https://github.com/UnexomWid/eryn/commit/e0f8acebb5c8f5358f2d202d097a5fcc372af3d6)] Fixed in 0.2.0

- [[#4](https://github.com/UnexomWid/eryn/issues/4)] the expression `{}` in a conditional template will be evaluated as `false` instead of `true`
    * [[2695220](https://github.com/UnexomWid/eryn/commit/2695220aa173f89b17b877dba5253832196124ad)] Fixed in 0.2.8

- [[#39](https://github.com/UnexomWid/eryn/issues/39)] a segfault occurs when a template escape character is used in a context-less component
    * [[1cd7739](https://github.com/UnexomWid/eryn/commit/ee0293cbecc7d9e70a160de0f6f5065ffb011858)] Fixed in 0.2.7

- [[#40](https://github.com/UnexomWid/eryn/issues/40)] object expressions don't work inside templates
    * [[2695220](https://github.com/UnexomWid/eryn/commit/2695220aa173f89b17b877dba5253832196124ad)] Fixed in 0.2.8