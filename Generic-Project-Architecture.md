> The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
> "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this
> document are to be interpreted as described in [BCP 14][1] > \[[RFC2119][2]]
> \[[RFC8174][3]] when, and only when, they appear in UPPERCASE.

Brief description of the intent of this document here.

<!-- TODO: re-enable linting later -->
<!-- lint disable -->

<br />

---

\<TOC here>

<!-- TODO -->

## 🥇 Overarching Goals

<!-- TODO -->

TODO

## 📑 Terminology

- Source (`src/`) is the pre-build mirror of (`dist/`); anything that shows up
  in `dist/` needs to be in `src/` with few exceptions (specifically:
  `package.json`, `README.md`, `LICENSE`).
- TODO

## 🧭 Filesystem Structure

<!-- TODO -->

TODO (also need to note the differences between projects with different
"attributes" and what goes into determining a project's attributes (which is
typically the existence of certain files))

## 🗜️ Tooling

<!-- TODO -->

TODO

### [Xscripts][4]

<!-- TODO -->

TODO

### [Xchangelog][5]

<!-- TODO -->

TODO

### [Xrelease][6]

<!-- TODO -->

TODO

### [Xpipeline][7]

<!-- TODO -->

- `XPIPE_MATRIX_NODE_VERSION` (move into xpipe's docs; also ensure name change)

TODO

## 📦 Dependency Glossary

<!-- TODO -->

TODO

## Todos (Delete This Pseudo-Section!)

- `.prettierignore` determines ignored files for xscript format and lint (remark
  and prettier) and `analyzeProjectStructure` as the single source of truth
- Root configs expected
- Next.js build output dir is `build` not `next`
- Files named `test.X` where `X` is some extension are ignored by the testing
  framework. All files containing tests should be of the form `*.test.X` where
  `X` is an extension recognized by said framework.
- Directories named `test` are _not_ ignored by tooling and must not be a
  descendant of a `src` directory at any depth.
- Magic environment variables (describe use):
  - `VSCODE_INSPECTOR_OPTIONS`
  - `NODE_ENV`
  - `XSCRIPTS_TEST_JEST_TRANSPILED`
  - `XSCRIPTS_FORMAT_RENUMBER_REFERENCES`
  - `XSCRIPTS_LINT_ALLOW_WARNING_COMMENTS`
  - `XSCRIPTS_LINT_NO_WARNINGS`
  - `XSCRIPTS_RELEASE_UPDATE_CHANGELOG`
  - `XSCRIPTS_SPECIAL_INITIAL_COMMIT`
- First non-null `bin` entry value from `package.json` is used as primary run
  target
  - No `bin` entries should have non-string values, if the `bin` is given at all
    (enforced by project lint)
- Root project/package cannot be CLI & NextJs simultaneously
- "Early lint" (lint) vs "late lint" (project lint)
- `build` directory, while ignored at the project/package root level, is _not_
  ignored if it's a descendant of a `src` directory at any depth. That is:
  `root/build` is ignored while `root/src/build` is not
- Refuses to run if not in workspace or project root
- Format works differently if given one or more absolute paths (should probably
  go in xscripts docs instead)
- Expects project to be either all `"commonjs"` or all `"module"` type. That is:
  `package.json` files should rarely if ever diverge from the root project
  `package.json` `type` field's value. Most projects will be all `"module"`
  types. (monorepos?)
- lint-staged format command prettier ignores files unknown to git
- Projects should always start at version 1.0.0 (semver `<1.0.0` has iffy
  support with semantic-release)
- Changelog patcher (returns either an array of replacements or a function that
  receives a replacement array replacer function and current changelog file
  contents and returns the new changelog file contents)
- Releases should never be done on a non-Linux system
- Breaking change text is part of footer; always must be preceded by trailer +
  colon (enforced by commit-lint)
- Source code is in `src`, `src` is the opposite of `dist`, distributes located
  in `dist`, `src` ==> build ==> `dist`, if it needs to be in `dist` it needs to
  be in `src` first (with some exceptions). And, except for `package.json` and
  the other contents of `package.json::files`, nothing can ever live outside of
  `dist`. Nothing. If it needs to be shipped, it's in `dist`.
- Docs are not touched by formatting (prettier, remark) or linting (remark) by
  default
- All test files should have prefixes that identify their scope; should be one
  of "unit," "integration," "e2e"; for example: `unit-assertions.test.ts`.
- Note that conventional changelog types first match wins, so order matters very
  much (perhaps note this in xscripts docs)
- Don't mess with revert messages (except subject); husky should not allow
  incorrectly formatted revert commits to succeed (perhaps move this to xscripts
  docs)
- Neither `dist` nor its contents are ever considered permanent; it can be
  deleted at any time by anyone and should be treated as entirely ephemeral
- In filesystem structure, need to differentiate between what can only appear at
  project root, what can only appear at package root (are there any files like
  this?), and what can appear at either project or package root (technically
  "sub-root", right?); it is likely that .prettierignore should only be at the
  project root (or, at least, it is the project root .prettierignore that is the
  single source of truth for several tools and other .prettierignore files are
  not consistently taken into account)
- `JEST_SKIP_SLOW_TESTS` set to `1` or `2` and the reason why this is useful
  (`1` still lets you launch the debugger with F5 from within the test while `2`
  prevents any file with "-slow." in its name from ever being executed within
  vscode; "-slow." files should be rare since they're only necessary when a file
  has several hundred tests (usually generated) and using this form means tests
  might be silently ignored whereas with `1` there will be an indication that
  tests were skipped in the output which is usually ideal)
- lint:source:all (npmla) lints entire project (including packages) while
  test:all (npmta) is still limited to the package in which it was executed by
  default
- test/fixtures is ignored by most of the tooling. If you have files that need
  to be type checked (like helper functions for the fixtures), move them into
  something like test/helpers which is type checked like normal
- Nested workspaces are not supported
- Non-typescript files (.ts, .mts, .cts, .tsx) under src are always considered
  assets by the xscripts build distributables command
- Pinned dependencies, ncurc, and super-pinned dependencies (preferred)
- Pseudodecorators, how they work, and why they're useful
- 'package.json' and 'package' specifiers are always entry points for all
  packages
- Presence or absence of commands informs certain tags, which in turn informs
  certain behavior, such as: buildable, lintable, testable, releasable,
  generable-docs, generable-changelog vs not-buildable, not-lintable,
  not-testable, not-releasable
- `.shared` files at package roots that tell xscripts if the package's commits
  should be considered global when releasing and building changelog
- xrelease commands in subjects of commits \[WIP] \[NOPUSH] \[SKIPCI] \[INIT]
  etc and what they do (init determines which commit is considered the "first"
  commit for the purposes of changelog generation and determining the next
  release version)
- Hybridrepo with root package with compat tag versions cannot have compat tag
  range overlap with monorepo tag range for the same package
- A couple ways to promote a fork into a personal project: the \[INIT] method to
  if it's a fork of a large project with a bunch of tags and branches/releases
  and we want to start fresh vs the tag aliasing method for when we want to
  preserve old releases and old versions and perhaps the old tags themselves as
  well
- Breaking changes that do not also include "!" after the scope are not
  technically xpipeline compliant and are not fully supported by all tooling

[1]: https://www.rfc-editor.org/info/bcp14
[2]: https://www.rfc-editor.org/info/rfc2119
[3]: https://www.rfc-editor.org/info/rfc8174
[4]: https://github.com/Xunnamius/xscripts
[5]: https://github.com/Xunnamius/xchangelog
[6]: https://github.com/Xunnamius/xrelease
[7]: https://github.com/Xunnamius/xpipeline
