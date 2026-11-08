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

GitHub-hosted runners cover arm64 on all three supported macOS versions, plus
Linux on both architectures:

| OS | arm64 | x86_64 |
| --- | --- | --- |
| macOS Sequoia (15) | `macos-15` | ❌ |
| macOS Tahoe (26) | `macos-26` | ❌ |
| macOS Golden Gate (27) | `xcode-27` | ❌ |
| Linux | `ubuntu-24.04-arm` | `ubuntu-latest` |

## Building a bottle for chosen platforms

Use **Dispatch build bottle** when a formula is already on `main` and you need
a bottle for a platform it does not have yet, e.g., for adding a newly supported OS version. It adds bottles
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
| `15-arm64` | `macos-15` | Sequoia arm64 |
| `26-arm64` | `macos-26` | Tahoe arm64 |
| `27-arm64` | `xcode-27` | Golden Gate arm64 |

Anything beginning `ubuntu-` or `linux-self-hosted-` is taken as a Linux runner
label and used as-is, inside the `ghcr.io/homebrew/brew:main` container.

So to build a Golden Gate bottle of `fflas-ffpack`, that is `runner: 27-arm64`,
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

With `upload: true` it uploads the rebuilt bottles, pushes the bottle commit to
a branch named `<your-username>/dispatch/<formula>/<run-id>`, and opens a pull
request with your `reason` in its body and you as reviewer. Unlike **Dispatch
build bottle**, it rewrites the whole `bottle do` block with a bumped
`rebuild`; every tag that was there before should still be there. As above, if
opening the pull request fails, the run summary links to a compare view.

Merge it yourself with the ordinary merge button. **Do not label it
`pr-pull`**, for the same reason as above.

Both dispatch workflows share the concurrency key `bottle-<formula>`, so a
rebottle and a build-bottle run for the same formula will never race each
other.

## Building a bottle locally

CI covers every platform the tap ships, so this is a fallback: for debugging a
build failure you cannot reproduce from logs, or for a platform no runner
offers. Bottles built this way are for local use only: nothing uploads them to
ghcr. To publish a bottle, use the dispatch workflow above, which builds its
own.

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
brew unbottled --tag=arm64_tahoe M2
brew unbottled --tag=arm64_golden_gate M2
brew unbottled --tag=x86_64_linux M2
brew unbottled --tag=arm64_linux M2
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

## Updating `macaulay2-common`

`macaulay2-common` builds nothing itself: it unpacks the documentation and
libraries from an existing `macaulay2` bottle on ghcr. So after a new Macaulay2
version has been bottled, point it at one of those bottles:

1. In `Formula/macaulay2.rb`, copy the `sha256` of one of the new bottles.
2. In `Formula/macaulay2-common.rb`, set `version` and rename the resource and
   the paths in `install` to the new version. The resource is the bottle's blob
   on ghcr, addressed directly by its checksum:

   ```ruby
   resource "v1.26.06" do
     url "https://ghcr.io/v2/macaulay2/tap/macaulay2/blobs/sha256:<sha256>",
         header: "Authorization: Bearer QQ=="
     sha256 "<sha256>"
   end
   ```

   The anonymous `Bearer QQ==` header is what ghcr accepts for public
   packages, and `brew audit` wants it there.
3. Open a pull request as usual; CI bottles `macaulay2-common` like any other
   formula.

The git `url` at the top of the formula only exists because Homebrew requires
one; nothing from it is used.
