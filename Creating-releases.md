# Preparation

* Ensure the `CHANGELOG.md` has all updates since the previous release. Follow the recommendations from https://keepachangelog.com/


# Tagging

Tag the appropriate commit with

```
VERSION=5.0.1; git tag -am "Release $VERSION" v$VERSION
```

Substitute `5.0.1` for the correct version number of the format `"<major>.<minor>.<patch>"` (no v-prefix).

Push with

```
git push --follow-tags
```


# Create the distribution artifacts.

Run

```
make dist
```

This will cross-compile multiple versions of the `getignore` executable for different OS and architecture combinations using [gox](https://github.com/mitchellh/gox). View the `Makefile` to see what OS-architecture combinations will be produced.

It will also prepare archival versions of these artifacts (e.g., `.tar.gz` and `.zip`) with accommodating files. These are the distribution artifacts you need to upload to the GitHub Release.

You will find the artifacts in the `dist/` subdirectory.


# Create a GitHub Release

[The GitHub CLI](https://cli.github.com/) can help you quickly upload the artifacts and create the release:

```
VERSION=5.0.1; gh release create v${VERSION} dist/getignore-$VERSION-darwin-{amd64,arm64}.tar.gz dist/getignore-$VERSION-linux-{386,amd64,arm,arm64}.tar.gz dist/getignore-$VERSION-windows-amd64.zip
```

(Substitute `5.0.1` for the correct version number.)

Name the release after the version, `"<major>.<minor>.<patch>"` (no v-prefix).

Add highlights of what has changed in the new release since the last; you can borrow from the Changelog.


# Update the package repositories

Update the package repositories to point to the latest version and appropriate artifacts:

* [Homebrew repository](https://github.com/gotgenes/homebrew-gotgenes)
* [Chocolatey repository](https://github.com/gotgenes/choco-getignore)