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

## Status

Every project uses the same Status options:

| Status | Meaning | Who moves the issue here |
| --- | --- | --- |
| Backlog | Recorded as work. Whether and when to do it is not decided | Added automatically |
| Proposal | The direction is under discussion before work starts | The decision maker |
| Ready | The direction is decided, and work can start | The decision maker |
| In Progress | Implementation is underway | The assignee |
| In Review | The result is under review | The assignee |
| On Hold | Paused | The decision maker |
| Done | Finished | Moved automatically when the issue is closed |

- An issue with a clear direction goes from Backlog straight to Ready, without
  Proposal.
- Each repository's documentation names its decision maker, for example the
  project's pilots.
- Whether an issue was completed or not planned is recorded by the reason you
  choose when you close it, not by Status.
- A project may add an option it needs. Describe the option in the project's
  README.

GitHub's native issue statuses are in public preview. Do not turn on status
sync between issues and projects. We will review it after it becomes generally
available.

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
organization uses two labels:

| Label | Meaning |
| --- | --- |
| `good first issue` | Good work for someone new to the repository |
| `help wanted` | Looking for someone to take this on |

Do not use labels for what other features already record:

| Instead of | Use |
| --- | --- |
| `bug`, `enhancement`, `documentation`, `question` | The issue type |
| `wontfix`, `invalid` | Close as not planned, with the reason in a comment |
| `duplicate` | A comment `Duplicate of #12`, then close as not planned |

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
| Triage | Table | `status:Backlog,Proposal` | Grouped by Status, sorted by Priority, then oldest first |
| My work | Table | `assignee:@me -status:Done` | Grouped by Status |
| Priority | Table | `is:open` | Grouped by Priority, sorted by Status |

Workflows:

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
   option or field it adds.
