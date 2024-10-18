# Standard Aliases

<!-- TODO: re-enable linting later -->
<!-- lint disable -->

## Raw Alias Syntax Rules

<!-- TODO -->

1. Each key contains no path separators (excluding rule #3)
2. Each key starts with word character or ^
3. Each key ends with "/(.+)$" (open-ended) or "$" (exact) or word character
4. Each value starts with "./" (relative path) or "<rootDir>" (repo root)
5. Each value ends with "/$1" or any other character except "/"
6. Values representing directory paths end with "/$1"
7. Values ending with "/$1" have corresponding keys ending with "/(.+)$"

Aliases referring to files that will eventually be transpiled, such as path that
end with ".ts", will have their extensions changed to ".js" where appropriate.

Examples of supported aliases:

- `"universe"` (root ./index.ts)
- `"universe some/path/index.ts"` (root ./src/some/path/index.ts)
- `"multiverse#package-id"` (package ./src/index.js)
- `"multiverse#package-id some/path.js"` (package ./src/some/path.js)
- `"testverse some/path.ts"` (root ./test/some/path.ts)
- `"testverse#package-id some/path.ts"` (package ./test/some/path.ts)
- `"typeverse global.ts"` (root ./types/global.ts)
- `"# some/path.js"` (root ./some/path.js)
- `"#package-id some/path.ts"` (package ./some/path.ts)
