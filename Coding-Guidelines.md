## General Guidelines

- Prefer code that is easy to read and understand to code that is "elegant" or clever.
- When in doubt, leave a comment.
- If you change code near a comment, check to make sure the comment and the code still agree.
- Tests are good. If you are removing or disabling a test, there had better be a good reason for it.
- Avoid lots of nested conditions. Three is probably the most you should ever use. Prefer early returns if possible.


## Concrete Guidelines

- When constructing or parsing URLs, use [golang's url library](https://pkg.go.dev/net/url).
- For http requests, you should probably use [baton-sdk's http wrapper library](https://github.com/ConductorOne/baton-sdk/tree/main/pkg/uhttp). Here is an example of a connector being ported over to it: https://github.com/ConductorOne/baton-celigo/pull/3.
- Boolean variables should be named `isThing`, `hasThing`, etc.
- When creating/copying new slices, arrays, use [`make([]T, 0, len(expectedSize))` with `append`](https://go.dev/play/p/vVgN_JuJin6) for maximum safety. Don't use direct index assignment.
