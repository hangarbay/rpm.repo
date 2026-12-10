# HangarBay RPM Repository

[![Build](https://github.com/hangarbay/rpm.repo/actions/workflows/publish-rpms.yml/badge.svg)](https://github.com/hangarbay/rpm.repo/actions/workflows/publish-rpms.yml)

Public Yum/DNF repository metadata and RPM packages for HangarBay command-line tools.

The GitHub Actions workflow rebuilds the repository from RPM assets in public HangarBay GitHub Releases. It runs daily and can also be started manually. Release workflows in each package project trigger an immediate rebuild after GoReleaser succeeds. Each source project must define an `RPM_REPO_GITHUB_TOKEN` Actions secret with permission to dispatch workflows in this repository.

GitHub Pages must be enabled for this repository with the source set to **GitHub Actions**. The repository base URL is:

```text
https://hangarbay.github.io/rpm.repo/
```

The workflow needs no source-repository secret because it discovers public organization repositories and downloads public release assets.
