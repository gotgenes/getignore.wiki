# Creating releases

Releases are automated using [git-cliff](https://git-cliff.org/) and GitHub Actions. The process is human-gated: you run a local command to trigger the release, and CI handles the rest.

## Prerequisites

- **git-cliff** must be installed locally. Install via:
  ```
  brew install git-cliff
  ```
  or `cargo install git-cliff` or download from [releases](https://github.com/orhun/git-cliff/releases).

- You must be on the `main` branch with a clean working tree.

- Commits must follow the [Conventional Commits](https://www.conventionalcommits.org/) format. The version is determined automatically from commit history:
  - `feat:` commits bump the **minor** version
  - `fix:`, `chore:`, and other types bump the **patch** version
  - Breaking changes (`!` suffix, e.g. `feat!:`) bump the **major** version

## Dry run

Preview what the next release will look like without making any changes:

```
make release-dry-run
```

This shows the computed version, the changelog for the release, and the actions that would be taken.

## Creating a release

```
make release
```

This will:

1. Compute the next semantic version from conventional commit history
2. Regenerate `CHANGELOG.md` from the full git history
3. Commit the changelog update (`chore(release): release <version>`)
4. Create an annotated git tag (`v<version>`)
5. Push the commit and tag to `origin`

The tag push triggers the CI release workflow (`.github/workflows/release.yaml`), which:

1. Extracts release notes for the new version using git-cliff
2. Creates a GitHub Release with those notes
3. Builds and uploads binaries for all platforms (Linux, macOS, Windows)

Monitor CI progress at: https://github.com/gotgenes/getignore/actions

## Update package repositories

After the release is published, update the Homebrew tap to point to the new version:

- [Homebrew repository](https://github.com/gotgenes/homebrew-gotgenes)
