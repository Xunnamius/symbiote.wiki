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

### [symbiote][4]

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

- xchangelog and xrelease are invoked with pathspecs to narrow their scope
  depending on the repository structure. As it is with linting/building/testing
  a package, when building a package's changelog and/or releasing a package, any
  multiversal imports will be pulled in and considered as "part of the package".
  This means any commits that touch these "external" intra-project dependencies
  will be considered and included in the pathspecs used to narrow the focus of
  xchangelog/xrelease.

  For example, a hybridrepo root package with source files that import from each
  of the hybridrepo's subroots will cause commits that don't otherwise touch any
  of the root package's files to be included in CHANGELOG.md and when performing
  commit analysis to determine the next release version. If the import
  dependency graph is extensive, it could be the case that our example root
  package's narrowest scope ends up including _almost every commit in the
  repository_.

- `.prettierignore` determines ignored files for xscript format and lint (remark
  and prettier) and `analyzeProjectStructure` as the single source of truth

- Root configs expected

- Next.js build output dir is `build` not `next` (will likely be renamed to
  `dist` soon)

- Files named `test.X` where `X` is some extension are ignored by the testing
  framework. All files containing tests should be of the form `*.test.X` where
  `X` is an extension recognized by said framework.

- Directories named `test` are _not_ ignored by tooling and must not be a
  descendant of a `src` directory at any depth.

- `globPathsExclusiveToRootPackage` describes all root files that, when changed,
  will _not_ be included in pathspecs for sub-packages by xchangelog and
  xrelease when running symbiote. These files belong exclusively to the root
  package.

- Magic environment variables (describe use):
  - `VSCODE_INSPECTOR_OPTIONS`
  - `NODE_ENV`
  - `SYMBIOTE_TEST_JEST_TRANSPILED`
  - `SYMBIOTE_FORMAT_RENUMBER_REFERENCES`
  - `SYMBIOTE_LINT_ALLOW_WARNING_COMMENTS`
  - `SYMBIOTE_LINT_NO_WARNINGS`
  - `SYMBIOTE_RELEASE_UPDATE_CHANGELOG`
  - `SYMBIOTE_SPECIAL_INITIAL_COMMIT`
  - `SYMBIOTE_RELEASE_WITH_FORCE`
  - `JEST_RESOLVE_NO_ESM`

- First non-null `bin` entry value from `package.json` is used as primary run
  target
  - No `bin` entries should have non-string values, if the `bin` is given at all
    (enforced by project lint)

- Root project/package cannot be CLI & NextJs simultaneously

- `build` directory, while ignored at the project/package root level, is _not_
  ignored if it's a descendant of a `src` directory at any depth. That is:
  `root/build` is ignored while `root/src/build` is not

- Refuses to run if not in workspace or project root

- Expects project to be either all `"commonjs"` or all `"module"` type. That is:
  `package.json` files should rarely if ever diverge from the root project
  `package.json` `type` field's value. Most projects will be all `"commonjs"`
  types for the foreseeable future, but with many `*.mjs` files.

- lint-staged format command prettier ignores files unknown to git

- Projects should always start at version 1.0.0 (semver `<1.0.0` has iffy
  support with semantic-release)

- Post-npm-install scripts can appear at any project or package root and will
  all be executed whenever `npm install` (not `npm install X`) is run

- Additional assets exporter (returns either an array of RawAssetMappings or a
  function that receives a ProjectMetadata and an output object (containing
  debug and log functions) and returns an array of RawAssetMappings)

- Changelog patcher (returns either an array of replacements or a function that
  receives a replacement array replacer function and current changelog file
  contents and returns the new changelog file contents)

- Renovations should never be done in an environment where logs are publicly

- Releases should never be done on a non-Linux system accessible (such as a CI
  environment like GitHub Actions)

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
  much (perhaps note this in symbiote docs)

- Don't mess with revert messages (except subject); husky should not allow
  incorrectly formatted revert commits to succeed (perhaps move this to symbiote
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
  assets by the symbiote build distributables command

- Pinned dependencies, ncurc, and super-pinned dependencies (preferred)

- Pseudodecorators, how they work, and why they're useful

- 'package.json' and 'package' specifiers are always entry points for all
  packages

- Since the semantic-release namespace is shadowed by xrelease (@-xun/run),
  semantic-release ecosystem plugins cannot be reliably installed by consumers
  of symbiote as a dependency (or dev dependency) alongside symbiote. This is
  because semantic-release ecosystem plugins will attempt to install the real
  semantic-release over `"semantic-release": "npm:@-xun/release@^..."` if
  semantic-release's latest version is greater than @-xun/release's. To work
  around this, symbiote bundles all of the official semantic-release ecosystem
  plugins as its own package.json dependencies. This means, in addition to
  semantic-release's [default plugins][8] which are always available, the
  following plugins are available to consumers of symbiote without having to
  install them separately:
  - `@semantic-release/git`
  - `@semantic-release/exec`

Also note that the internal symbiote plugin for semantic-release functionally
replaces `@semantic-release/release-notes-generator` and
`@semantic-release/changelog `.

- Presence or absence of commands informs certain tags, which in turn informs
  certain behavior, such as: buildable, lintable, testable, releasable,
  generable-docs, generable-changelog vs not-buildable, not-lintable,
  not-testable, not-releasable

- `.shared` files at package roots that tell symbiote if the package's commits
  should be considered global when releasing and building changelog

- xrelease commands in subjects of commits \[WIP] \[NOPUSH] \[SKIPCI] \[INIT]
  (and \[skip release]/\[release skip] from xrelease) etc and what they do (init
  determines which commit is considered the "first" commit for the purposes of
  changelog generation and determining the next release version; the tag version
  of init is the "0.0.0-init" version suffix)

- Hybridrepo with root package with compat tag versions cannot have compat tag
  range overlap with monorepo tag range for the same package

- A couple ways to promote a fork into a personal project: the \[INIT] method to
  if it's a fork of a large project with a bunch of tags and branches/releases
  and we want to start fresh vs the tag aliasing method for when we want to
  preserve old releases and old versions and perhaps the old tags themselves as
  well; we can also use the "0.0.0-init" version suffix (i.e.
  `package-name@0.0.0-init`)

- Breaking changes that do not also include "!" after the scope are not
  technically xpipeline compliant and are not fully supported by all tooling

- `conventional.config.cjs` patches global `Proxy` and `spawn` objects via a
  side-effect to hack around odd design decisions in upstream
  conventional-changelog-\* packages. As a result, conventional.config.cjs needs
  to be imported and fully loaded (i.e. appropriate globals patched) before any
  conventional-changelog-\* packages are imported. For the changelog and release
  commands, this happens at the top of their respective files. Manual invocation
  looks like this:
  `bash NODE_OPTIONS='--require @-xun/scripts/assets/conventional.config.cjs' SYMBIOTE_SPECIAL_INITIAL_COMMIT='N/A' NPM_TOKEN="$(npx --yes dotenv-cli -p NPM_TOKEN)" GH_TOKEN="$(npx --yes dotenv-cli -p GITHUB_TOKEN)" HUSKY=0 UPDATE_CHANGELOG=true GIT_AUTHOR_NAME="$(npx --yes dotenv-cli -p GIT_AUTHOR_NAME)" GIT_COMMITTER_NAME="$(npx --yes dotenv-cli -p GIT_COMMITTER_NAME)" GIT_AUTHOR_EMAIL="$(npx --yes dotenv-cli -p GIT_AUTHOR_EMAIL)" GIT_COMMITTER_EMAIL="$(npx --yes dotenv-cli -p GIT_COMMITTER_EMAIL)" npx --no-install semantic-release --no-ci --extends "$(pwd)/release.config.cjs" --dry-run `

- Adding `.ignore` to the end of a package's root directory (e.g.
  `/my/repo/packages/pkg-1` => `/my/repo/packages/pkg-1.ignore`) causes most
  tooling (test, release, lint, build distributables unless importing from
  ignored package) to pretend as if the package, its root directory, and its
  contents do not exist.

- A mapping between symbiote commands and the configuration files those commands
  require (due to the executables used); do an env check for the existence of
  these files before allowing the command to proceed; additionally, this lets us
  create pared-down repositories such as when cloning a large project with a
  build/test/release flow that we want to bolt symbiote onto (see xchangelog and
  xrelease for examples)

- Never modify package.json `version` by hand

- Codecov "well-known flag" syntax: `project.<branch>` (root package only) and
  `package.<branch>_<package-id>`. Special rule: any upload from a polyrepo or
  hybridrepo root package must use both the `project.main` and
  `package.main_root` flags. All other uploads must use only a single
  `package.<branch>_<package-id>` flag. Well-known flags will be truncated to 44
  characters. Additional "not well-known" unrelated flags are allowed.

- Exclude/ignore globs in tsconfig files should use wide syntax (e.g.
  `**/something/**/*`) so that negations can be done properly; package-specific
  lint files coming from packages that are not the root package (in a
  hybridrepo) must not ignore the packages/ dir, since their exclude patterns
  are used when linting

- Everything outside of a src/ dir, if included in distributables, is considered
  an asset

- Important to specify all package.json::files, including implicit ones like
  package.json for the benefit of tooling (specifically changelog generation)

- `git config remote.upstream.tagopt --no-tags` to prevent tags coming from
  upstream when we're working on a downstream fork (see
  [https://gist.github.com/Xunnamius/e14923f87fee948b174e400a144a371d][9] for
  more)

- Accidental publication is not a concern because it would require manually
  bumping the version (meaning it wasn't an accident even if very ill-advised)

- When calculating coverage, all build targets will be included including those
  imported from other packages.

- "standard-protect" restricts deletions of, requires signed commits for, and
  blocks force pushes to the repository's main branch and any maintenance
  branches; "canary-protect" restricts deletions of and requires signed commits
  for the repository's canary branch(es), but does NOT block force pushes to
  these branches

- Orphaned assets? Do we have any? If so, they should be listed somewhere

- Terminology: asset (the real thing in the project) vs asset path (its path) vs
  transformer (the things in ./src/assets/transformers)

- Assumption: all packages in a monorepo are using the same license (and license
  file)

- Assumption: all (technically: at least one) reference definitions, if they
  exist, are at the bottoms of their Markdown files

- Packages that should not be built (e.g. should not generate a `.dist/` dir)
  should exclude related "build" scripts from their package.json. Packages that
  should not be released should exclude the "release" script from their
  package.json. Same with building changelog, docs, and the other scripts.

- "Multiversal imports" are imports of local files from packages other than the
  package doing the importing. Multiversal imports do not use the package's real
  name, but instead use the "multiversal" alias. When a package is built, its
  multiversal imports will be included in the released distributables as if they
  were part of the package's own source code. Multiversal imports are not
  allowed when symbiote is not operating in multiversal mode and will cause an
  error if encountered.

  Symbiote's multiversal mode can be activated/deactivated by using
  \--multiversal or --not-multiversal or omitting multiversal flags entirely
  (--not-multiversal is default).

- When an error occurs and the error message is not verbose enough, use debug
  mode to see the complete error message, its stack, and related context.
  (should also go into cli-utils docs)

- Polyrepo: releasable root package and no others. Hybridrepo (hybrid monorepo):
  releasable root package and zero or more workspace packages. Monorepo
  (non-hybrid monorepo): non-releasable root package and zero or more workspace
  packages that are releasable.

- Releases rely on package.json's repository field to determine where new GitHub
  releases should be created, which remotes get updated, etc.

- Templates support the following syntax:
  - **`{{contextVariable}}`** is replaced with the value of `contextVariable` or
    the literal string `{{contextVariable}}` if `contextVariable` is falsy
  - **`{{contextVariable.with.props}}`** is replaced with the value of
    `contextVariable.with.props`, or the literal string
    `{{contextVariable.with.props}}` if `contextVariable` or
    `contextVariable.with.props` is falsy
  - **`{{contextVariable:link text}}`** is replaced with
    `[link text](the value of contextVariable)`
  - **`{{contextVariable|default text}}`** is replaced with the value of
    `contextVariable` or the literal string `default text` if `contextVariable`
    is falsy
  - **`{{contextVariable|}}`** is replaced with the value of `contextVariable`
    or an empty string if `contextVariable` is falsy
  - **`{{contextVariable+/}}`** is replaced with the value of
    `contextVariable + "/"` or an empty string if `contextVariable` is falsy

- `import-aliases.mjs`

- Adding a new package to a monorepo should be accompanied by a commit with a
  message indicating the creation of the new "stub" package, then a
  `npm install --force`, then a regeneration of the configuration files that
  contain the project's aliases, and then finally a `...@0.0.0-init` tag for the
  recently created "stub" package commit. The `project init` command should do
  this automatically when creating/initializing a new subroot package.

## `--assets-preset` Choices

No deletions with these presets yet, but here are the presets currently:

**`"basic"`:**

- `codecovConfigProjectBase`
- `editorConfigProjectBase`
- `dotEnvDefaultConfigPackageBase`
  > Will also pull in .env (dummy file)
- `gitattributesConfigProjectBase`
- `directoryGithubConfigProjectBase`
  > Will pull in different .github configuration files depending on preset
- `gitignoreConfigProjectBase`
- `directoryHuskyProjectBase`
- `ncuConfigProjectBase`
- `prettierIgnoreConfigProjectBase`
- `remarkConfigProjectBase`
- `spellcheckIgnoreConfigProjectBase`
- `directoryVscodeProjectBase`
- `babelConfigProjectBase`
- `changelogPatchConfigPackageBase`
- `commitlintConfigProjectBase`
- `xchangelogConfigProjectBase`
- `eslintConfigProjectBase`
- `gacConfigPackageBase`
- `jestConfigProjectBase`
- `lintStagedConfigProjectBase`
- `packageJsonConfigPackageBase`
- `prettierConfigProjectBase`
- `markdownReadmePackageBase`
- `xreleaseConfigProjectBase`
- `markdownSecurityProjectBase`
- `directorySrcPackageBase`
- `directoryTestPackageBase`
- `Tsconfig.ProjectBase`
  > Will also pull in the other tsc\*.json files when necessary
- `tstycheConfigProjectBase`
- `directoryTypesProjectBase`

**`"lib"` (and `"lib-esm"` and, currently, `"cli"`):**

- _`...basic`_
- `allContributorsConfigProjectBase`
- `markdownArchitectureProjectBase`
- `markdownContributingProjectBase`
- `markdownLicensePackageBase`
  > Will be generated for every package including monorepo root packages
- `markdownMaintainingProjectBase`

**`lib-"web"`:**

- _`...lib`_
- `browserslistrcConfigProjectBase`

**`"react"`:**

- _`...basic`_
- `browserslistrcConfigProjectBase`
- `postcssConfigProjectBase`
- `tailwindConfigProjectBase`
- `vercelConfigProjectBase`
- `webpackConfigProjectBase`

**`"nextjs"`:**

- _`...react`_ (without `webpackConfigProjectBase`)
- `nextjsConfigProjectBase`

[1]: https://www.rfc-editor.org/info/bcp14
[2]: https://www.rfc-editor.org/info/rfc2119
[3]: https://www.rfc-editor.org/info/rfc8174
[4]: https://github.com/Xunnamius/symbiote
[5]: https://github.com/Xunnamius/xchangelog
[6]: https://github.com/Xunnamius/xrelease
[7]: https://github.com/Xunnamius/xpipeline
[8]:
  https://github.com/semantic-release/semantic-release/blob/master/docs/usage/plugins.md#default-plugins
[9]: https://gist.github.com/Xunnamius/e14923f87fee948b174e400a144a371d
