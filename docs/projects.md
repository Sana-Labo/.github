# Issues and projects

This page describes how the Sana-Labo organization tracks work with GitHub
issues and GitHub Projects. It applies to every project in the organization. If
a repository's own documentation, such as its `CONTRIBUTING.md`, sets a
different rule, the repository's rule takes precedence.

## Structure

- The unit of work is a repository issue. A project collects issues to show
  their progress.
- Pull requests are not added to a project as separate items. Link each pull
  request to its issue, and follow it from the issue.
- Split work that needs several pull requests into sub-issues. Each pull
  request then completes one sub-issue, and the parent issue shows the progress.
- Write down an idea whose repository is not decided yet as a draft issue in the
  project. Convert it to a repository issue once the repository is decided.

## Linking pull requests to issues

Write a closing keyword with the issue number in the pull request description,
for example `Closes #12`. `Fixes` and `Resolves` work the same way. When the
pull request is merged into the default branch, GitHub closes the issue.
Keywords are ignored in pull requests that target any other branch.

Use a keyword only when the pull request completes the whole issue. If the work
needs several pull requests, split the issue into sub-issues and close one
sub-issue with each pull request.

A pull request that targets another branch is not linked by a keyword. Someone
with write access can link it from the Development section of the issue. Close
the issue yourself when the work is complete.

## Status

Every project uses GitHub's issue statuses as its Status options and keeps the
two in sync:

| Status | Meaning | When it changes |
| --- | --- | --- |
| Backlog | Recorded as work. Whether and when to do it is not decided | Automatically when the issue is opened or reopened |
| Todo | Assigned, not started yet | Automatically when someone is assigned |
| In progress | Implementation is underway | Automatically when a linked draft pull request is opened. For work without a pull request, the assignee moves it |
| In review | The result is under review | Automatically when a linked pull request is marked ready for review |
| Done | Finished | Automatically when the issue is closed as completed. Merging a linked pull request into the default branch closes the issue |
| Not planned | Decided not to do | Automatically when the issue is closed as not planned |
| Duplicate | Same as another issue | Automatically when the issue is closed as a duplicate |

- Automatic changes happen only for pull requests linked to the issue, as
  described in the section above.
- Do not add or rename Status options. Sync matches options by name, so an
  option with another name is not connected to the issue's status.

### Sync

Turn on "Sync with issue status" in the project's workflows. With sync on:

- When an issue's status changes, its item moves to the same column.
- When you move an item on the board, the issue's status changes too. Moving
  an item to Done, Not planned, or Duplicate closes the issue, and moving a
  closed issue to another column reopens it.
- Changing a status requires the Triage role or higher in the repository.

Issue statuses and sync are in public preview on GitHub. If their behavior
changes, this page is updated.

### When work is blocked or needs a decision

Status shows only how far the work has progressed. Show why work has stopped as
follows:

| Situation | How to show it |
| --- | --- |
| A decision is needed before work continues | Anyone who sees that a decision is needed adds the `needs decision` label. While it is on, keep linked pull requests in draft and do not merge them. The decision maker removes it after deciding |
| Another issue must finish first | Mark the issue as blocked by that issue. The mark clears when the blocking issue is closed |
| The work is set aside for now | Move it back to Backlog |
| The work will not be done | Close it as not planned, with the reason in a comment |

- Each repository's documentation names its decision maker, for example the
  project's pilots.
- An issue can only be blocked by another issue. When work waits for a pull
  request, use the issue that the pull request closes.

## Classifying issues

- Classify each issue with an issue type: Task, Bug, or Feature. Issue types
  are shared across the organization, and each issue has one.
  - Bug: an unexpected problem or behavior.
  - Feature: a new capability or an improvement.
  - Task: any other piece of work, such as documentation or an investigation.
- Do not put a prefix in issue titles. Write a sentence that says what is wrong
  or what is needed.
- Pull request titles and commit messages follow
  [Conventional Commits](https://www.conventionalcommits.org/), for example
  `fix(api): …`. Pull requests and commits have no issue type, and release and
  changelog tools read this format.

## Labels

Use labels only for what an issue type and a close reason cannot express. The
organization uses three labels:

| Label | Meaning |
| --- | --- |
| `good first issue` | Good work for someone new to the repository |
| `help wanted` | Looking for someone to take this on |
| `needs decision` | A decision is needed before work continues. Anyone can add it; the decision maker removes it after deciding |

The organization's default labels are set to these three, so new repositories
get them automatically. Create them in an existing repository when it needs
them.

Do not use labels for what other features already record:

| Instead of | Use |
| --- | --- |
| `bug`, `enhancement`, `documentation`, `question` | The issue type |
| `wontfix`, `invalid` | Close as not planned, with the reason in a comment |
| `duplicate` | Close as a duplicate and choose the original issue |
| `blocked`, `on hold` | A blocked-by link, or the `needs decision` label |

A repository may add labels it needs, such as labels for areas of the code.
Describe them in the repository's documentation.

## Fields

- Use the organization's issue fields. Priority (`Urgent`, `High`, `Medium`,
  `Low`) is how urgent the work is. Effort (`High`, `Medium`, `Low`) is how
  large it is. Start date and Target date are optional.
- Add a project-only field only when that project needs it, for example
  Iteration for sprints. Do not add a project field with the same meaning as an
  organization field, such as Priority or Size.

## The Sana-Labo Projects template

Create every project from the organization template **Sana-Labo Projects**. It
contains the following.

Views:

| View | Layout | Filter | Grouped and sorted by |
| --- | --- | --- | --- |
| Board | Board, one column per Status | None | Sorted by Priority |
| Triage | Table | `status:Backlog` | Grouped by Status, sorted by Priority, then oldest first |
| My work | Table | `assignee:@me is:open` | Grouped by Status |
| Priority | Table | `is:open` | Grouped by Priority, sorted by Status |

Workflows:

"Sync with issue status" is on. With sync on, the built-in workflows below use
the value that matches the issue's status instead of the configured value. For
example, an issue closed as not planned is set to Not planned, not Done.

- An item added to the project is set to Backlog.
- A closed issue is set to Done.
- A reopened issue is set to Backlog.
- Items closed more than two weeks ago are archived automatically. Archived
  items stay available in the project's archive.

A project copies the template only when it is created. When you change the
template, apply the same change to existing projects.

## Creating a project

1. Create the project from the Sana-Labo Projects template.
2. Turn on the auto-add workflow for the project's repositories. The template
   does not copy auto-add workflows.
3. Link the project's repositories and give its teams access.
4. Set the project's base role. New projects start with the base role Write
   for everyone in the organization. For a project that tracks private
   repositories, set the base role to No access and grant access only through
   the project's teams.
5. In the project's README, list its repositories, its decision makers, and any
   field it adds.
