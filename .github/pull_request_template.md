<!-- Keep each section focused. Use bullets for independent facts, numbered lists for sequence or priority, and a short paragraph for one connected explanation. Delete optional sections that do not apply. -->

## Problem and evidence

<!-- Explain the problem and the evidence that confirms it. If this PR completes an issue and targets the default branch, link it with "Closes #<issue>". When the work needs several PRs, split the issue into sub-issues and close one sub-issue with each PR. For a small fix without an issue, explain why no prior decision was needed. -->

## Changes

<!-- Describe the main changes and what deliberately remains out of scope. -->

## Verification and result

- [ ] I ran the relevant tests or reproduction steps.
- [ ] `git diff --check` passes.
- [ ] Any failed or skipped checks include their reason, substitute evidence, and remaining risk.

Summary:

<!-- Summarize the verified scope and outcome. Group related checks instead of listing every command. Include an exact command only when it is needed to reproduce a result or explain environment-specific behavior. If a check failed or was skipped, state its reason, substitute evidence, and remaining risk. -->

## Dependencies and merge order

<!-- Optional: delete this entire section when the PR is independent. Otherwise list the prerequisite PR, why it is required, and the bottom-up merge order. An upper layer may be reviewed in parallel but cannot merge until its prerequisite is merged and its base is updated. -->

## Review and risk

<!-- Identify only material review focus, compatibility impact, or follow-up work. -->

- [ ] This needed agreement before implementation: authentication or authorization, personal data or data retention, actions in external systems, a production dependency, CI or branch rules, or deployment and release policy.
- [ ] This affects compatibility: a public API, a data format, a schema, or a migration.
- [ ] This changes generated output or a lockfile.

<!-- If you checked the first box, link the issue where the change was agreed. If you checked the second box, state the compatibility impact and how to roll it back. Merge requirements are in the repository's contributing guide; the organization defaults are in https://github.com/Sana-Labo/.github/blob/main/CONTRIBUTING.md. -->
