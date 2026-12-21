# Branches and releases

This page describes the default collaboration workflow for repositories in the
Sana-Labo organization. It is based on GitLab Flow, adds git-flow's release
branch as a verification step before deployment, and keeps work branches
short-lived as in trunk-based development.

The page has two parts. [Current workflow](#current-workflow) and
[Tags and versions](#tags-and-versions) are rules to follow now.
[Release flow overview](#release-flow-overview) is the direction we have
chosen; each repository settles the detailed procedure when it prepares its
first production release, and this page is updated then. A repository's own
rules take precedence.

## Current workflow

```mermaid
flowchart LR
  I["issue"] --> W["work branch<br/>feat/…, fix/…"]
  W -->|"draft PR → ready for review"| R{"light review by<br/>Write or higher"}
  R -->|merge| M["main"]
```

1. Open an issue. Statuses and labels follow [Issues and projects](projects.md).
   A small fix can go straight to a draft pull request.
2. Create a short-lived work branch from the latest `main`. Name it according
   to the repository's rules.
3. Open a draft pull request, and mark it ready for review when it is prepared.
4. The first member with Write access or higher who picks it up reviews it
   briefly and merges it into `main`. See [Pull requests](../CONTRIBUTING.md#pull-requests) in the
   contributing guide.

`main` is the default branch and the integration branch. All work lands there.

## Release flow overview

Once a repository starts production releases, it uses the structure below.
Release branches are created when a release actually happens, not in advance.

```mermaid
flowchart LR
  M["main<br/>integration"] -->|"cut at release time"| R["release/vX.Y.Z<br/>pre-release verification"]
  R -->|"PR · in-depth review · merge commit"| P["production<br/>deployment"]
  P --> T(["tag vX.Y.Z"])
  P -->|"branch from the deployed version"| H["hotfix/vX.Y.Z<br/>urgent fix"]
  H -->|"PR"| P
  H -.->|"also applied to main"| M
```

| Branch | Role | Lifetime |
| --- | --- | --- |
| `main` | Default and integration branch | Permanent |
| `release/vX.Y.Z` | Pre-release verification. Cut from `main` at release time; the version is reviewed in depth and tested here | Deleted after it merges into `production` |
| `production` | Deployment branch. Only verified versions enter it, through merge commits, and each merge is tagged. The organization's branch rules protect it like `main` | Permanent, created at the first production release |
| `hotfix/vX.Y.Z` | Urgent fix for a deployed version, named after the version it releases, for example `hotfix/v0.3.1`. Branched from `production`, merged into `production`, and also applied to `main` | Deleted after merging |

- A version is not assembled feature by feature. Everything on `main` at the
  time of the cut is the version; work merged into `main` afterward goes to the
  next version.
- Urgent fixes start from the deployed version, as in GitLab Flow. Even when
  `main` has moved far from the deployed version, the fix is written against
  the deployed code. Apply the same fix to `main`, or adapt it if the code
  there has changed.
- To be decided at the first production release: where to fix problems found
  during verification, the verification items and reviewers, approval
  requirements for `production`, support for earlier versions, and what counts
  as a breaking change.

## Tags and versions

These rules apply from the first tag.

- Tag versions as `v` followed by a semantic version: `vX.Y.Z`. The SemVer FAQ
  describes the `v` prefix as a common convention, and Go modules require it in
  version tags.
- Tag the commit that was deployed. Once a `production` branch exists, that is
  its merge commit.
- Create a GitHub Release for each tag, with automatically generated release
  notes. Pull request titles follow Conventional Commits, so the notes stay
  readable.
- Never delete a tag or move it to another commit. Fix a faulty version by
  releasing a new one. When the first tag is created, a repository rule blocks
  deleting and moving tags.
- While the version is `0.y.z`, no compatibility is promised. Increase the
  numbers as follows:
  - MINOR for a release that adds functionality or breaks compatibility.
  - PATCH for any other release, such as bug fixes, urgent fixes, and
    refactoring, dependency upgrades, or performance improvements that keep
    compatibility.
- From `1.0.0`, follow SemVer as is. Within the same MAJOR version, MINOR and
  PATCH upgrades stay compatible, and breaking changes happen only in a new
  MAJOR version. Each repository decides when to release `1.0.0`.
- A Go module published for other modules to import also follows Go's own tag
  rules. A module in a subdirectory of the repository prefixes its tags with
  that path, for example `sdk/v0.1.0`.

## Basis

This workflow takes its skeleton from GitLab Flow's production branch: changes
flow one way from `main` to `production`, every deployment is tagged, and an
urgent fix is made against the deployed version and merged into `production`
first. It adds git-flow's release branch as the verification step before
deployment and keeps work branches short-lived as in trunk-based development.
Unlike git-flow, it has no separate integration branch (`develop`), and it does
not use GitLab Flow's environment branches (`pre-prod`) or long-lived release
branches (`2.3-stable`).

- GitLab Flow: [Introduction to GitLab Flow, GitLab 16.0 documentation](https://gitlab.com/gitlab-org/gitlab/-/blob/v16.0.0-ee/doc/topics/gitlab_flow.md).
  Later documentation versions replaced this page with a pointer to a blog post.
- git-flow: [A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/)
- Trunk-based development: [Branch for release](https://trunkbaseddevelopment.com/branch-for-release/),
  [Short-lived feature branches](https://trunkbaseddevelopment.com/short-lived-feature-branches/)
- [Semantic Versioning 2.0.0](https://semver.org/)
- [Go Modules Reference](https://go.dev/ref/mod)
- [About releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)
