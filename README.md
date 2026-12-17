<!--
Copyright 2026 Astitv Singh <https://github.com/astitvsingh>.
SPDX-License-Identifier: Apache-2.0
-->

# 🐶 UdawgOrg/.github

[![CI](https://github.com/UdawgOrg/.github/actions/workflows/ci.yml/badge.svg)](https://github.com/UdawgOrg/.github/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

This repository holds the public face of the [UpDawg organization](https://github.com/UdawgOrg) on GitHub.

## 🗂️ Table Of Contents

- [🐶 UdawgOrg/.github](#-udawgorggithub)
  - [🗂️ Table Of Contents](#️-table-of-contents)
  - [📦 What lives here](#-what-lives-here)
  - [✏️ Change the profile](#️-change-the-profile)
  - [📄 License](#-license)

## 📦 What lives here

| Path                                                        | What GitHub does with it                                                                                                   |
| :---------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------- |
| `profile/README.md`                                         | Shown on the organization page, https://github.com/UdawgOrg                                                                |
| `profile/assets/`                                           | Images the profile README uses                                                                                             |
| `.github/*.md`                                              | Default `CODE_OF_CONDUCT`, `CONTRIBUTING`, `SECURITY` and `SUPPORT` for every UdawgOrg repository that has none of its own |
| `.github/ISSUE_TEMPLATE/`, `.github/PULL_REQUEST_TEMPLATE/` | Default issue forms and pull request template for those repositories                                                       |

GitHub reads all of these from the default branch, `main`, so a change shows up once a release merges into `main`.

The package is private and never goes to npm. A `v*` tag only creates a GitHub Release.

## ✏️ Change the profile

```bash
npm run setup
npm run gf:feature:start -- <issue>-<slug>
npm run check
npm run gf:feature:publish -- --body-file .git/pr-body.md
```

After review, the pull request merges into `develop` with a merge commit, and the next release carries it to `main`. [`.github/CONTRIBUTING.md`](.github/CONTRIBUTING.md) has the full flow.

## 📄 License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
