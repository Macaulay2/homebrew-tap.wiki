### Bottling an individual formula

You can build and bottle a package with the following commands:

```
brew uninstall --ignore-dependencies PROGRAM
brew install --build-bottle PROGRAM
brew bottle --no-rebuild PROGRAM
```

Also see: [142](https://github.com/Macaulay2/homebrew-tap/issues/142)

### Bottling all libraries

To make the bottle available for use by others, it needs to be uploaded in a repository and linked to inside the corresponding formula.

0. Build all the necessary bottles
```
PROGRAMS="`brew deps M2 | grep macaulay2`"
for i in $PROGRAMS; do
    brew uninstall --ignore-dependencies $i
    brew install --build-bottle $i
    brew bottle --no-rebuild $i
done
```
1. Open the list of [releases](https://github.com/Macaulay2/homebrew-tap/releases)
2. Search for the program, e.g. `normaliz`, and click to edit the most recent release
3. Upload the correpsonding bottled archive in the release
4. Rename the filename to match the other bottles (i.e. remove extra `-` or `.1` in the extension)
5. Save the release
6. Push the formulas
```
cd $(brew --repo macaulay2/tap)
git push
```

You may need to set up a fork and make a pull request to for the last step.

### Testing the bottle

```
brew update
brew remove M2
brew remove --ignore-dependencies `brew deps M2 | grep macaulay2`
brew install M2
```
