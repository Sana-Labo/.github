# Contributing to Sana Labo repositories

This guide applies to every repository in the Sana-Labo organization that does
not have its own `CONTRIBUTING.md`. A repository's own guide takes precedence.

## Protected branches

The default branch, `main`, and `production` are protected in every active
repository:

- Changes land only through pull requests. Direct pushes are rejected.
- Force pushes are blocked.
- The branches cannot be deleted.
- Some repositories also require status checks to pass before merging.

A repository that uses other long-lived branches, such as `develop`, protects
them with its own rules.

These rules apply to everyone, including organization owners. Only organization
owners can bypass the organization-wide branch rules, and only through a pull
request. Rules that a repository adds itself have no bypass. In an emergency,
an owner can merge a pull request that does not meet the requirements, and
GitHub records the bypass. Owners cannot push directly to these branches.
Bypass is not used for normal merges.

## How you contribute depends on your repository role

| Role | How you work | Who merges |
| --- | --- | --- |
| Write, Maintain, Admin | Create a branch in the repository and open a pull request | You can merge your own pull request once required checks pass |
| Read, Triage, Moderate | Fork the repository, push to your fork, and open a pull request from the fork | A member with write access reviews and merges it |

Maintain and Admin do not add merge rights beyond Write. They add repository
settings and administration.

### Working from a fork

1. Fork the repository to your personal account.
2. Create a branch in your fork and push your changes there.
3. Open a pull request against the upstream repository.
4. A member with write access reviews the change and merges it.

Forks of private repositories stay private and are tied to your access. If your
access to the upstream repository is removed, your fork is deleted. Get your
work merged or saved locally before your access ends.

## Issues and projects

Track work with repository issues and GitHub Projects as described in
[Issues and projects](docs/projects.md): issue types, labels, the Status of
each issue, and how to link a pull request to its issue.

## Branches and releases

Follow [Branches and releases](docs/branching-and-releases.md) for the current
workflow, the release flow overview, and the rules for tags and versions. The
workflow is based on GitLab Flow.

## Pull requests

- Keep each pull request to one purpose that can be reviewed and reverted on its
  own.
- Describe what changed, why, and how you verified it.
- Keep your branch up to date with the target branch before asking for a merge.
- Do not commit secrets, credentials, or personal data. If you push one by
  mistake, tell a repository maintainer immediately so it can be rotated.

### Review

The first member with Write access or higher who picks up a pull request
marked ready for review reviews it briefly and merges it. Members with Write
access or higher can also merge their own pull requests. In-depth review of a whole version happens
before release. There are no numeric rules, such as a number of reviewers or a
review deadline. Revisit this when the organization grows into several layers
of teams.

### Changes that need agreement before implementation

Agree with a decision maker in an issue before implementing a change only when
it is hard to reverse or affects security or operations:

- Authentication, authorization, personal data, or data retention
- Actions performed in external systems
- Adding or removing production dependencies, or upgrades that affect
  compatibility
- CI verification scope, required checks, runner permissions, or branch rules
- Deployment, operations, or release policies

Open a pull request for any other change without prior agreement. Mark changes
that affect compatibility, such as a public API, a data format, a schema, or a
migration, and the decision maker reviews their compatibility impact and
rollback before merging. A repository may add items to either list.

## CI for pull requests from forks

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

  Where the `policy-workflows` check is required, it also requires this
  condition on jobs that use isolated runner groups. It will accept isolated
  runner groups once they are set up.

- Deployment jobs run only on pushes to protected branches or on manual
  dispatch, never on `pull_request` events.
- Do not use `pull_request_target` or `workflow_run` to check out or run code
  from a pull request.

## Reporting security issues

Do not open a public issue for a security problem. Report it privately to:

- Lim Jeong Un — <jeongun.lim.001@sanalabo.com>
