### Building M2 from git repository

GitHub does not allows building a bottle for M1 chips yet, so Macaulay2 must be built from source:
```
brew tap macaulay2/tap
brew install $(brew deps --1 --include-build macaulay2/tap/M2)
deps=$(brew deps --1 --include-optional macaulay2/tap/M2 | tr '\n' ';')
paths=$HOMEBREW_PREFIX/opt/${deps//;/;$HOMEBREW_PREFIX/opt/}

git clone https://github.com/Macaulay2/M2.git
cmake -GNinja -S M2/M2 -B M2/M2/BUILD/build \
      -DBUILD_NATIVE=OFF \
      -DCMAKE_PREFIX_PATH=$paths \
      -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_INSTALL_PREFIX=/usr

cd M2/M2/BUILD/build
ninja
```

### Building M2 bottle with `--head`


If you are having issues with slow builds or errors while generating the documentation, you can instead try building the development version of Macaulay2 with:
```
brew install macaulay2 --HEAD
```
then installing the package documentation files with:
```
brew install macaulay2-common
```

Possibly relevant issues:
- [#67](https://github.com/Macaulay2/homebrew-tap/issues/67)
- [#69](https://github.com/Macaulay2/homebrew-tap/issues/69)