# CI and runners

This page describes how the Sana-Labo organization runs GitHub Actions safely.

## Pull requests from forks

Workflow runs on pull requests from forks start automatically. They get a
read-only token and no secrets. In private repositories and their forks, only
members with write access can push changes to files under `.github/`.
Organization owners grant self-hosted runner groups that are not isolated only
to repositories in which no one works from a fork. See
[CI for pull requests from forks](../CONTRIBUTING.md#ci-for-pull-requests-from-forks).

## Self-hosted runners

Jobs that run pull requests from forks on self-hosted runners must use an
isolated runner group. Other jobs on self-hosted runners must skip pull
requests from forks. Both rules are described in
[Writing workflows](../CONTRIBUTING.md#writing-workflows).

Every self-hosted runner must meet these conditions:

- Each job runs in a clean, single-use environment.
- Network access is limited to what the job needs.
- Runner images do not contain secrets.

Runners in an isolated runner group also cannot reach the internal company
network.

## Deployments

Deployments use a separate runner group from other CI jobs, and run only from
protected branches.

## Secrets

Keep secrets out of repositories. If a secret is exposed, report it to a
repository maintainer so it can be rotated.
