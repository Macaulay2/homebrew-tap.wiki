# Updating a formula

This is the ordinary way to change anything in the tap: bump a version, fix a
build, add a new formula. Bottles for every platform we ship are built by CI as
part of reviewing your pull request, so there is nothing to build or upload by
hand.

If instead you need a bottle for a single platform on a formula that is already
released, for example when adding a newly supported macOS version, see
[[Bottling M2]].

## 1. Before you open a pull request

Check style and audit the tap:

```
brew style Macaulay2/tap
brew audit Macaulay2/tap
```

and confirm the formula you changed can actually be bottled:

```
brew install --verbose --build-bottle Macaulay2/tap/<formula>
```

If you would rather not disturb your own Homebrew installation, there is a
[Docker environment](https://github.com/Macaulay2/M2/tree/stable/M2/BUILD/docker/brew)
in the M2 repository for testing formulae in isolation.

If your change does not touch `version`, decide whether it needs a `revision`;
see [below](#bumping-the-revision).

## 2. Open the pull request

Push your branch and open a pull request against `main`. Pull requests from
forks are fine.

## 3. What CI does

The `brew test-bot` workflow
([`.github/workflows/tests.yml`](https://github.com/Macaulay2/homebrew-tap/blob/main/.github/workflows/tests.yml))
runs on five runners:

| Runner | Platform |
| --- | --- |
| `ubuntu-latest` | Linux x86_64 |
| `ubuntu-24.04-arm` | Linux arm64 |
| `macos-15` | Sequoia arm64 |
| `macos-26` | Tahoe arm64 |
| `xcode-27` | Golden Gate arm64 |

Both Linux jobs run inside Homebrew's `ghcr.io/homebrew/brew:main` container,
the same image homebrew-core builds its Linux bottles in, so our bottles run on
the same Linux systems as core's.

The matrix is `fail-fast: false`, so one platform failing does not cancel the
others — read every leg before concluding anything.

Each runner checks the tap's syntax, detects which formulae your pull request
touches, and then for each of them builds it with `--build-bottle`, bottles it,
pours the bottle back, and runs `brew linkage --test` and `brew test` against
the poured copy. The resulting bottles are uploaded as an artifact named
`bottles_<runner>`, which is what makes step 4 possible.

Two things worth knowing:

- **Formula builds only happen on pull requests.** A push to `main` runs the
  cleanup, setup, and tap-syntax checks and stops there.
- **A green run means a bottle really exists.** `brew test-bot` exits 0 when it
  *skips* a formula, so a green job used to be compatible with nothing having
  been built. There is now an explicit check: if your pull request was detected
  as touching a formula but no `*.bottle.json` came out, the run fails with
  `<formula> was tested but produced no bottle`. Pull requests that only touch
  workflows or documentation build nothing and stay green, as they should.

### When it fails

Failed runs upload an artifact named `logs (<runner>)` containing Homebrew's
logs, and for Macaulay2 itself also `CMakeCache.txt`,
`CMakeConfigureLog.yaml`, `build.ninja`, and any `example-output/*.errors`.
Push another commit to rerun. See [[Debugging build errors]] and
[[Common Issues]].

## 4. Publishing the bottles

**Once every check is green, a maintainer runs the
[`brew pr-pull`](https://github.com/Macaulay2/homebrew-tap/actions/workflows/publish.yml)
workflow.** Running it is what publishes the bottles; only someone with write
access to the repository can do it, so if you are contributing from a fork, ask
in the pull request.

Start it from the Actions tab (**brew pr-pull** → **Run workflow**) with the
pull request number and, optionally, the head commit SHA you expect the pull
request to have, or from the command line:

```
gh workflow run publish.yml --repo Macaulay2/homebrew-tap -f pull_request=<number> [-f head_sha=<sha>]
```

If you give `head_sha`, `brew pr-pull` refuses to publish when the pull request
has moved on to a different commit since you checked it.

The workflow,
[`.github/workflows/publish.yml`](https://github.com/Macaulay2/homebrew-tap/blob/main/.github/workflows/publish.yml),
runs `brew pr-pull` to download the bottle artifacts from your run, push
the bottles to `ghcr.io/v2/macaulay2/tap`, add the `bottle do` block to the
formula, and push the commits directly to `main`. Your branch is deleted
afterwards (unless the pull request came from a fork).

> **Do not merge the pull request.** `brew pr-pull` lands the commits itself and
> the pull request closes as a result. Merging it by hand publishes no bottles,
> and leaves the formula pointing at bottles that do not exist.

If the workflow produces no bottle commits, check the `brew pr-pull` run for
errors. One thing to rule out is a pull request old enough that its bottle
artifacts have expired; if so, push a commit to rebuild them and run the
workflow again.

## Bumping the revision

`revision` is Homebrew's way of saying "same upstream version, but what we
install has changed, so everyone needs to reinstall." Bumping it forces a
recompile for people who already have the formula installed.

If you are coming from Debian, note that the rule is *not* the same. A Debian
package needs a new version string for every packaging change, so the revision
goes up whether or not the built artifact differs. Homebrew's `revision` is
narrower: it exists to trigger reinstalls, so a change that nobody needs to
reinstall for gets no revision at all. Most formula pull requests carry none.

**The test is: would a user who already has this installed get something
different, or wrong, if they did not reinstall?**

### Bump it when

- **You are rebuilding against a new version of a dependency.** This is far and
  away the most common case in this tap — a library bumps its soname and every
  dependent has to be relinked. Almost every revision in our history is this:
  `Bump normaliz revision (rebuild against flint 3.4.0)`,
  `Bump factory 4.4.1 revision to 1 (rebuild against ntl 11.6.0)`,
  `Bump normaliz revision to 3 (rebuild against nauty 2.9.1)`.
- **You change a patch, a build flag, or the install layout** in a way that
  changes the installed files.
- **You are fixing a security issue** and upstream has not made a release.

### Leave it alone when

- **You are bumping `version`.** A new version supersedes the revision, so the
  `revision` line should be *deleted*, not incremented. `brew bump-formula-pr`
  does this for you. This is the single biggest difference from Debian: the
  counter resets to nothing rather than carrying on upward.
- **Nothing installed changes** — edits to `desc`, `homepage`, `test do`,
  `livecheck`, comments, or style fixes. There is nothing for a user to
  reinstall.
- **You add or remove a build-only dependency** that leaves the output
  identical.

An absent `revision` line means revision 0, so the first bump is
`revision 1`. `brew bump-revision <formula>` will make the edit for you.

### `revision` is not `rebuild`

`rebuild`, which appears inside the `bottle do` block, is a different counter
and not yours to edit: it means "same formula, freshly built bottle," and CI
manages it. Bumping `revision` changes the formula and so rebuilds every
platform's bottle; bumping `rebuild` replaces bottles without the formula
having changed at all.

### Do not bump a revision just to get a bottle built

A missing bottle is not a reason to bump `revision`. Nothing about what gets
installed has changed, so nobody needs to reinstall — and bumping it forces
every *other* platform to rebuild as well, just to add the one that was
missing.

Use the dispatch workflow described in [[Bottling M2]] instead: it adds a
bottle for a single platform without touching the formula's version or
revision.

The history does contain revision bumps made for exactly this reason, such as
`Bump givaro 4.2.1 revision to 1 (build tahoe bottle)`. They are not a pattern
to follow.