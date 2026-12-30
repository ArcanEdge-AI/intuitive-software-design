# Intuitive Software Design project instructions

Keep GitHub Actions disabled. Follow [local validation](LOCAL_VALIDATION.md)
and use the `local-ci-preflight` skill when available. The same checks apply
to every agent. Never start a paid model evaluation or publish a plugin as
part of CI.

## Before an authorized push

1. Inspect the current branch, staged files and working changes. Preserve
   other agents' work. Stage only reviewed paths and keep credentials,
   evaluation outputs and local configuration out of commits.
2. Run `git isd-ci status` from the configured Windows checkout. Stop if the
   alias is missing or Actions is enabled. Coordinate one operator per candidate.
3. Check the affected files and flows locally. For documentation, verify links,
   commands and `git diff --check`. Commit the complete candidate before
   running `git isd-ci plan head`. Uncommitted edits are excluded.
4. Review the exact commit and run `git isd-ci check head --reviewed SHA`
   once. Replace SHA with the first full hash printed by the plan. Reuse
   matching results instead of starting the individual suites again.

## Before readiness or merge

Keep the PR in draft. Run `git isd-ci plan NUMBER` for the open PR into
`main`. Inspect the proposed merge and both parents, then run
`git isd-ci check NUMBER --reviewed SHA` with that merge commit's SHA.
If either parent moves, plan again. Require a successful exit and all
applicable review and acceptance evidence before proceeding.

Record the commit, tree, results, evidence location and any remaining gaps.
Report blocked checks explicitly. Push, PR creation, readiness, merge, version
changes and marketplace publication each require appropriate authorization.
