# Bottling M2

Bottles for this tap are built by GitHub Actions and stored on the GitHub
Container Registry at `ghcr.io/v2/macaulay2/tap` — that URL is the `--root-url`
passed to `brew test-bot`, `brew bottle`, and `brew pr-upload` throughout our
workflows.

**If you are changing a formula, you do not need this page.** Bottles for every
platform are built and published as part of reviewing your pull request; see
[[Updating a formula]]. This page is for maintainers who need to bottle a
formula outside that flow.

To download a bottle tarball for inspection, see
[[Downloading the Bottle Tarfile]].

## Which platforms are bottled

GitHub-hosted runners now cover both architectures on all three supported macOS
versions, plus Linux:

| macOS | arm64 | x86_64 |
| --- | --- | --- |
| Sonoma (14) | `macos-14` | `macos-14-large` |
| Sequoia (15) | `macos-15` | `macos-15-intel` |
| Tahoe (26) | `macos-26` | `macos-26-intel` |

Intel bottles are built by CI like every other platform. (An older version of
this page said Intel bottles had to be built by volunteers and uploaded by
hand; that has not been true since GitHub began offering Intel runners again.)

Pull request CI uses all of these except `macos-26-intel`; Intel Tahoe users
are served by the Intel Sequoia bottle, which Homebrew pours for them. A
`macos-26-intel` bottle can still be built on demand with the dispatch workflow
below.

### The one Intel wrinkle

`brew test-bot` refuses to bottle a formula unless every one of its build and
runtime dependencies already has a bottle for *this exact* OS tag — see
`build_bottle?` in homebrew-test-bot's `lib/tests/formulae.rb`. homebrew-core
builds its x86_64 macOS bottles on Sonoma, so almost nothing carries a
`sequoia` (x86_64) tag, and on `macos-15-intel` test-bot therefore skips nearly
every formula in this tap — `fflas-ffpack`, for instance, on account of
`libomp`. Worse, test-bot exits 0 when it skips, so the job goes green having
built nothing.

Homebrew is perfectly happy to pour an older-OS bottle at install time, and
`brew bottle` has no such restriction, so both `tests.yml` and
`dispatch-build-bottle.yml` drive `brew install --build-bottle` and
`brew bottle` directly on that runner, bypassing the policy check. The result
is a Sequoia bottle built against the same Sonoma dependencies every Intel
Sequoia user already has installed — and it serves Intel Tahoe users too, via
the same older-bottle fallback.

Both workflows also fail loudly now if a step finishes without producing a
`*.bottle.json`, rather than silently reporting success.

## Building a bottle for chosen platforms

Use **Dispatch build bottle** when a formula is already on `main` and you need
a bottle for a platform it does not have yet — backfilling `macos-15-intel`
after the fact, say, or adding a newly supported OS version. It adds bottles
without touching the ones that already exist.

> Requires write access to the repository. GitHub only shows the **Run
> workflow** button to users who have it.

Go to the [Actions tab](https://github.com/Macaulay2/homebrew-tap/actions),
pick **Dispatch build bottle (for chosen OS versions)**, and click **Run
workflow**.

### Inputs

| Input | Required | Default | Meaning |
| --- | --- | --- | --- |
| `runner` | yes | — | Which platform(s) to build on; see the table below. Comma-separate for several. |
| `formula` | yes | — | Formula name, e.g. `fflas-ffpack`. |
| `timeout` | no | `60` | Build timeout in minutes. Macaulay2 itself needs far more than the default. |
| `issue` | no | — | Issue number; a failure gets a comment there from BrewTestBot. |
| `upload` | no | `false` | Whether to publish the bottle. See below. |

The `runner` values are short keys, not runner labels:

| `runner` | Runs on | Platform |
| --- | --- | --- |
| `14` | `macos-14-large` | Sonoma x86_64 |
| `14-arm64` | `macos-14` | Sonoma arm64 |
| `15` | `macos-15-intel` | Sequoia x86_64 |
| `15-arm64` | `macos-15` | Sequoia arm64 |
| `26` | `macos-26-intel` | Tahoe x86_64 |
| `26-arm64` | `macos-26` | Tahoe arm64 |

Anything beginning `ubuntu-` or `linux-self-hosted-` is taken as a Linux runner
label and used as-is, inside the `ghcr.io/homebrew/brew:main` container.

So to build an Intel Sequoia bottle of `fflas-ffpack`, that is `runner: 15`,
`formula: fflas-ffpack`.

Before building anything, the workflow checks whether the formula already has a
bottle for each requested tag and refuses the run if it does
(`<formula> already has a bottle for <tag>!`). If you genuinely want to replace
an existing bottle, bump the formula's `revision` and go through the normal
pull request flow instead, or use **Dispatch rebottle** below.

`brew dispatch-build-bottle` triggers this same workflow from the command line
if you would rather not use the web form; run `brew dispatch-build-bottle
--help` for its flags.

### Publishing what it built

With `upload: false` the bottle is built, tested, and left as a run artifact —
useful for checking that a formula builds somewhere before committing to it.

With `upload: true` the workflow additionally runs `brew pr-upload --keep-old`,
which pushes the bottle to `ghcr.io/v2/macaulay2/tap` and commits the added
`sha256` line to a branch named `<your-username>/dispatch/<formula>/<run-id>`,
then opens a pull request for it. Opening the pull request may fail — it needs
the organisation's "Allow GitHub Actions to create and approve pull requests"
setting, which is off by default — but this is not fatal: the branch has
already been pushed, and the run summary links to a compare view you can open
the pull request from yourself.

Review it: you should see **exactly one added `sha256` line**, with `rebuild`
and every other checksum untouched. Then merge it normally.

> **Do not label that pull request `pr-pull`.** `publish.yml` runs `brew
> pr-pull` *without* `--keep-old`, which regenerates the entire `bottle do`
> block from the artifacts of that pull request — and a dispatch branch has
> none, so you would lose the bottles for every other platform. `--keep-old` is
> the whole point of this workflow; the ordinary merge button is the right one
> here.

Note also that the bottle is on ghcr as soon as `brew pr-upload` runs, before
the branch exists. Merging is what makes the formula *reference* it.

## Rebuilding all of a formula's bottles

Use **Dispatch rebottle (for all currently bottled OS versions)** when a
formula's source has not changed but its bottles need rebuilding — most often
because a dependency changed in a way that breaks linkage. Rather than taking a
`runner` input, it asks `brew determine-rebottle-runners` which OS versions the
formula is currently bottled for and rebuilds exactly those.

| Input | Required | Default | Meaning |
| --- | --- | --- | --- |
| `formula` | yes | — | Formula name. |
| `reason` | yes | — | Why you are rebottling; goes into the body of the resulting pull request. |
| `timeout` | no | `60` | Build timeout in minutes. |
| `issue` | no | — | Issue number for a failure comment. |
| `upload` | no | `false` | Whether to publish the rebuilt bottles. |
| `fail-fast` | no | `true` | Whether one platform failing cancels the rest. Set to `false` when you expect trouble and want to see all of it at once. |

With `upload: true` it uploads the rebuilt bottles, opens a pull request
labelled `CI-published-bottle-commits` carrying your `reason`, approves it,
enables automerge, and waits for the merge before releasing its lock.

Both dispatch workflows share the concurrency key `bottle-<formula>`, so a
rebottle and a build-bottle run for the same formula will never race each
other.

## Building a bottle locally

CI covers every platform the tap ships, so this is a fallback: for debugging a
build failure you cannot reproduce from logs, or for a platform no runner
offers. Bottles built this way still have to get to ghcr somehow, and the
supported route for that is the dispatch workflow above.

Build and bottle a single formula:

```
brew uninstall --ignore-dependencies PROGRAM
brew install --build-bottle PROGRAM
brew bottle --no-rebuild PROGRAM
```

See also [#142](https://github.com/Macaulay2/homebrew-tap/issues/142).

To find which of Macaulay2's dependencies lack a bottle for a given tag:

```
brew unbottled --tag=arm64_sequoia M2
brew unbottled --tag=sequoia M2
brew unbottled --tag=arm64_tahoe M2
brew unbottled --tag=x86_64_linux M2
```

See also [#339](https://github.com/Macaulay2/homebrew-tap/issues/339).

To work through all of them at once:

```
PROGRAMS=`brew unbottled M2 | grep unbottled | cut -d':' -f3`
for i in $PROGRAMS; do
    brew uninstall --ignore-dependencies $i
    brew install --build-bottle $i
    brew bottle --no-rebuild $i
done
```

## Testing a bottle

```
brew update
brew remove M2
brew remove --ignore-dependencies `brew deps M2 | grep macaulay2`
brew install M2
```

## Building the `macaulay2-common` bottle

**Warning: this is likely outdated.**

Get the location of a recent `macaulay2` bottle:

```
$ curl --request GET -H'Authorization: Bearer QQ==' https://ghcr.io/v2/macaulay2/tap/macaulay2/blobs/sha256:291a38fff0ca8431a44b2f0a153d3c41b8b88d049b6e73e5206d28e4c435b458 --head

HTTP/2 307
content-length: 0
content-type: application/vnd.oci.image.layer.v1.tar+gzip
docker-distribution-api-version: registry/2.0
location: https://pkg-containers.githubusercontent.com/ghcr1/blobs/sha256:291a38fff0ca8431a44b2f0a153d3c41b8b88d049b6e73e5206d28e4c435b458?se=2024-07-17T23%3A35%3A00Z&sig=dJwipWJQsnSEG4rkFi9b87olzkkspJTlqVKUgKJ7InY%3D&sp=r&spr=https&sr=b&sv=2019-12-12
date: Wed, 17 Jul 2024 23:29:50 GMT
x-github-request-id: C2E4:375B22:156AECA:161286A:669853EE
```

Use this to update the content of `macaulay2-common.rb`.