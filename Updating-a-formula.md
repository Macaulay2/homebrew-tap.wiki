# Updating a formula

This is the ordinary way to change anything in the tap: bump a version, fix a
build, add a new formula. Bottles for every platform we ship are built by CI as
part of reviewing your pull request, so there is nothing to build or upload by
hand.

If instead you need a bottle for a single platform on a formula that is already
released — backfilling Intel, say — see [[Bottling M2]].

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
[Docker environment](https://github.com/Macaulay2/M2/tree/master/M2/BUILD/docker/brew)
in the M2 repository for testing formulae in isolation.

## 2. Open the pull request

Push your branch and open a pull request against `main`. Pull requests from
forks are fine.

## 3. What CI does

The `brew test-bot` workflow
([`.github/workflows/tests.yml`](https://github.com/Macaulay2/homebrew-tap/blob/main/.github/workflows/tests.yml))
runs on six runners:

| Runner | Platform |
| --- | --- |
| `ubuntu-latest` | Linux x86_64 |
| `macos-14` | Sonoma arm64 |
| `macos-14-large` | Sonoma x86_64 |
| `macos-15` | Sequoia arm64 |
| `macos-15-intel` | Sequoia x86_64 |
| `macos-26` | Tahoe arm64 |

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

**Once every check is green, a maintainer applies the `pr-pull` label.**
Applying the label is what publishes the bottles; only someone with write
access to the repository can do it, so if you are contributing from a fork, ask
in the pull request.

The label triggers
[`.github/workflows/publish.yml`](https://github.com/Macaulay2/homebrew-tap/blob/main/.github/workflows/publish.yml),
which runs `brew pr-pull` to download the bottle artifacts from your run, push
the bottles to `ghcr.io/v2/macaulay2/tap`, add the `bottle do` block to the
formula, and push the commits directly to `main`. Your branch is deleted
afterwards (unless the pull request came from a fork).

> **Do not merge the pull request.** `brew pr-pull` lands the commits itself and
> the pull request closes as a result. Merging it by hand publishes no bottles,
> and leaves the formula pointing at bottles that do not exist.

If the label produces no bottle commits, check the `brew pr-pull` run for
errors. One thing to rule out is a pull request old enough that its bottle
artifacts have expired; if so, push a commit to rebuild them and relabel.