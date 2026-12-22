# Protected branches

This page describes the branch rules that the Sana-Labo organization applies to
every active repository.

## Organization rules

The default branch and `main` are protected in every active repository:

- Changes land only through pull requests. Direct pushes are rejected.
- Force pushes are blocked.
- The branches cannot be deleted.

A repository may add its own rules, such as required status checks. A
repository that uses other long-lived branches, such as `develop` or
`production`, protects them with its own rules.

## Bypass

The organization rules apply to everyone, including organization owners. Only
organization owners can bypass them, and only through a pull request. In an
emergency, such as an urgent fix while a required check is broken, an owner can
merge a pull request that does not meet the requirements, and GitHub records
the bypass. Owners still cannot push directly to these branches. Bypass is not
used to merge routine work.

Rules that a repository adds itself have no bypass.
