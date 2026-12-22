# CI and runners

This page describes how GitHub Actions runs in the Sana-Labo organization, how
to write workflows, and the rules for self-hosted runners and deployments.

## Pull requests from forks

Workflows on pull requests from forks start automatically, without approval.
Runs from forks use a read-only `GITHUB_TOKEN` and receive no repository secrets
or variables. Organization settings enforce this, and a repository cannot loosen
it. Checks that need secrets run after the change is merged.

In private repositories and their forks, only members with write access can
push changes to files under `.github/`, such as workflows. If your change needs
one, ask a member with write access to make it.

The workflows still run the build and test scripts from the pull request, so a
pull request from a fork can run any code. What keeps that code away from
internal systems is which repositories may use self-hosted runners:

- Organization owners grant a runner group that is not isolated only to
  repositories in which no one works from a fork.
- Isolated runner groups, described in [Writing workflows](#writing-workflows),
  may be granted to any repository.

## Writing workflows

A workflow run for a pull request from a fork runs the code in that pull
request. Write workflows so that this code cannot reach trusted infrastructure:

- A job that runs pull requests from forks on a self-hosted runner must use an
  isolated runner group. Every runner in an isolated runner group:

  - runs each job in a new virtual machine created from a reviewed base image
    and discards the machine when the job ends;
  - cannot reach the internal company network, and reaches only the external
    services the build needs, such as GitHub and package registries;
  - keeps no long-lived credentials on the host or in the base image.

  Organization owners create isolated runner groups and keep other runners out
  of them.

- Every other job that runs on a self-hosted runner must skip pull requests
  from forks. Add this condition to the job:

  ```yaml
  jobs:
    build:
      runs-on: [self-hosted, linux]
      if: >-
        github.event_name != 'pull_request' ||
        github.event.pull_request.head.repo.full_name == github.repository
  ```

- Deployment jobs run only on pushes to protected branches or on manual
  dispatch, never on `pull_request` events.
- Do not use `pull_request_target` or `workflow_run` to check out or run code
  from a pull request.

## Self-hosted runners

Every self-hosted runner must meet these conditions:

- Each job runs in a clean, single-use environment.
- Network access is limited to what the job needs.
- Runner images do not contain secrets.

## Deployments

Deployments use a separate runner group from other CI jobs, and run only from
protected branches.
