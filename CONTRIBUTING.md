# Contributing to Sana Labo repositories

This guide sets the rules that apply to every repository in the Sana-Labo
organization. A repository's own `CONTRIBUTING.md` adds its workflow on top of
these rules. GitHub shows this guide only in repositories that do not have
their own `CONTRIBUTING.md`.

## Protected branches

Which branches are protected in every repository, and when the rules can be
bypassed, is described in [Protected branches](docs/protected-branches.md).

## How you contribute depends on your repository role

| Role | How you work | Who merges |
| --- | --- | --- |
| Write, Maintain, Admin | Create a branch in the repository and open a pull request | You can merge your own pull request once required checks pass |
| Read, Triage, Moderate | Fork the repository, push to your fork, and open a pull request from the fork | A member with write access reviews and merges it |

Maintain and Admin do not add merge rights beyond Write. They add repository
settings and administration. When each role is granted is described in
[Repository access](docs/repository-access.md).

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

## Workflow

Each repository defines its own workflow in its `CONTRIBUTING.md`: its branches
and releases, how pull requests are reviewed, and which changes need agreement
before implementation. A repository without its own `CONTRIBUTING.md` follows
only the rules on this page; ask its maintainers about anything else.

## Pull requests

- Keep each pull request to one purpose that can be reviewed and reverted on its
  own.
- Describe what changed, why, and how you verified it.
- Write pull request titles and commit messages in
  [Conventional Commits](https://www.conventionalcommits.org/) format, for
  example `fix(api): …`.
- Keep your branch up to date with the target branch before asking for a merge.
- Do not commit secrets, credentials, or personal data. If you push one by
  mistake, tell a repository maintainer immediately so it can be rotated.

## CI for pull requests from forks

How workflows run on pull requests from forks, and why some changes need a
member with write access, is described in
[CI and runners](docs/ci-and-runners.md#pull-requests-from-forks).

## Writing workflows

Follow the rules in
[Writing workflows](docs/ci-and-runners.md#writing-workflows) on the CI and
runners page.

## Reporting security issues

Do not open a public issue for a security problem. Report it privately to:

- Lim Jeong Un — <jeongun.lim.001@sanalabo.com>
