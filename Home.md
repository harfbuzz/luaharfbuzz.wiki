### Table of Contents
* [Introduction](#introduction)
* [Harfbuzz Documenation](#harfbuzz-documentation)
* [_luaharfbuzz_ documentation](#luaharfbuzz-documentation)
* [Projects using _luaharfbuzz_](#projects-using-luaharfbuzz)
* [API Coverage and Adding Additional APIs](#api-coverage-and-adding-additional-apis)

### Introduction
[HarfBuzz] is an OpenType text shaping engine. It is used in software like Qt, Pango, Firefox, Chromium, XeTeX and LibreOffice.

[Harfbuzz]:http://harfbuzz.org

_luaharfbuzz_ provides Lua bindings for Harfbuzz. It aims to provide a set of lightweight wrappers around the types and functions exposed by the Harfbuzz API. The idea is to stick closely to the API semantics of the original API, but also provide Lua-friendly idioms like optional arguments etc. Wherever possible, helper methods are provided as an addition, without violating the original API semantics.

### Harfbuzz documentation
Documentation for Harfbuzz is hard to come by. There is no definitive source for it. Information is spread over the [API docs][harfbuzz-api], [codebase][harfbuzz-github], the [wiki][harfbuzz-wiki] and the [mailing list archives][harfbuzz-mailing-list-archives].

[harfbuzz-api]:https://harfbuzz.github.io/
[harfbuzz-github]:https://github.com/harfbuzz/harfbuzz
[harfbuzz-wiki]:https://github.com/harfbuzz/harfbuzz/wiki
[harfbuzz-mailing-list-archives]:http://lists.freedesktop.org/archives/harfbuzz/

To get started from the very basics, try the [harfbuzz-tutorial](https://github.com/behdad/harfbuzz-tutorial), along with the [walkthough accompanying that](http://booki.flossmanuals.net/text-layout-with-harfbuzz/_draft/_v/1.0/hello-world-example-walkthrough/). It is recommended to go through the resources on the wiki, and then read the comments in the source files. After that, get on the mailing list and ask questions.

### _luaharfbuzz_ documentation
_luaharfbuzz_ does not do much beyond wrapping the original Harfbuzz API. So it is necessary to have some background in Harfbuzz first. Refer to the following sources for _luaharfbuzz_ specific documentation:

* [API Docs](http://ufytex.github.io/luaharfbuzz/)
* Files in the [examples] folder of the source tree.
* The [specs], which contain a comprehensive overview of the methods and types that have been wrapped so far.

[specs]:https://github.com/ufyTeX/luaharfbuzz/tree/master/spec
[examples]:https://github.com/ufyTeX/luaharfbuzz/tree/master/examples

### Projects using _luaharfbuzz_
* [HarfTeX](https://github.com/khaledhosny/harftex)
* Michal Hoftich’s experimental project [integrating _luaharfbuzz_ with LuaTeX][lua-harfbuzz-luatex].

[lua-harfbuzz-luatex]:https://github.com/michal-h21/luatex-harfbuzz-shaper

### API Coverage and Adding Additional APIs

[API Coverage Status](https://github.com/ufyTeX/luaharfbuzz/blob/master/status/done.txt) file contains a list of all Harfbuzz API methods wrapped by _luaharfbuzz_ so far. If you need to wrap any additional methods or types, [file an issue](https://github.com/ufyTeX/luaharfbuzz/issues/new), or send a pull request.