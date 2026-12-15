# Outside collaborators

This page describes how the Sana-Labo organization gives repository access to
people who are not organization members, such as people from a customer or
contractors.

## When to use an outside collaborator

- Make a person from outside the organization an outside collaborator when
  they need only specific repositories. Do not invite them as an organization
  member.
- An organization member who comes to need only some repositories can be
  converted to an outside collaborator, for example when their contract is
  about to end.

## Granting access

- **Grant access per repository, to the person.** Only organization members
  can join a GitHub team, so outside collaborators receive individual grants,
  even in repositories that manage access through teams.
- **Grant only the repositories they need.**
  - For customer work, grant only that customer's repositories.
  - Do not grant other customers' repositories or the organization's shared
    repositories.
  - Grant the product's core repository only when it is necessary, and record
    the reason.
- **Roles**
  - Grant Read by default.
  - Grant Triage when they need to manage issues.
  - Do not grant Write or higher. Changes are reviewed and merged by
    organization members.
- **Contribute from a fork.**
  - Outside collaborators open pull requests from forks.
  - A fork of a private repository inherits the upstream repository's team
    permissions, so the reviewing team can access an outside collaborator's
    fork without extra setup.

## Inviting

- **Only organization owners invite outside collaborators.**
  - In this organization, only owners hold Admin on repositories, so this holds
    without a separate setting.
  - The setting that restricts invitations to owners is available only on
    GitHub Enterprise Cloud.
- **Check paid seats before inviting.** Each outside collaborator added to a
  private repository uses one paid seat.
- **Have them turn on two-factor authentication first.** The organization
  requires two-factor authentication, so they cannot accept the invitation
  without it.

## Recording

When you grant access, record the following in the repository's documentation,
such as its `GOVERNANCE.md`:

- The account
- The role
- Why access is granted, and the contract it is based on
- The start date
- The planned end date

## Reviews and ending access

- **Regular review:** GitHub has no expiration date for repository access.
  Organization owners compare the list of outside collaborators with the
  records every quarter, in March, June, September, and December.
- **When a contract ends**
  1. Merge or save the work that should be kept.
  2. Remove the access.
- **What remains after removal:** GitHub deletes the person's private forks,
  but local clones remain. Require deletion of local copies through the
  contract, such as the return and destruction clause of the NDA.

## What we do not do

- **Do not create an organization for each customer.** Organization owners
  consider it only when a customer needs different policies or authentication
  settings, or must be kept completely separate.
