# Local plugin validation

Use `git isd-ci status` in the configured Windows repository. Confirm Actions
is off and inspect recent results before starting work. The alias and runner
are local to the workstation. A fresh clone needs setup. No hook, watcher or
GitHub check starts validation automatically.

## Choose the source

| Purpose | Plan | Check after review |
|---|---|---|
| Local committed candidate | `git isd-ci plan head` | `git isd-ci check head --reviewed SHA` |
| Proposed PR merge | `git isd-ci plan NUMBER` | `git isd-ci check NUMBER --reviewed SHA` |
| Current remote main | `git isd-ci plan main` | `git isd-ci check main --reviewed SHA` |

Replace NUMBER with the PR number. Each plan prints a commit SHA followed by
the tree ID. Use the full **first** value for SHA. A plan inspects the source
without running the suite. Review executable changes before validation. WSL
runs without networking during tests but retains local filesystem access.

- `head` selects the checked-out commit. Neither staged nor unstaged edits
  are included. Compare the planned SHA with the intended candidate.
- A PR must be open, from this repository and targeting `main`. Resolve
  conflicts and review a fresh plan if the head or base changes. A feature
  pass alone cannot confirm current merge parents.
- `main` audits the remote default branch. It cannot certify pending work.

## Coverage and limits

The runner uses Python 3.12, Node 22 and the pinned Claude Code 2.1.263
validator. It checks the whole committed tree, including documentation changes.
A new tree requires a check even if only instructions changed.

- Plugin contracts cover structure, skill discovery, references and the
  journey renderer CLI.
- Review integrity and analysis regression tests run before the frozen
  holdout suite and its input hashes are checked.
- Strict validation checks the marketplace and plugin manifests.

These checks use no API key or paid model calls. Keep behavioral evaluation,
fresh-session routing, interactive journey checks, independent review and
publication separate. Preserve frozen evidence and any required manual
acceptance. Do not invoke `claude plugin eval` without explicit model and
budget authorization. A local CI pass grants no release authority.

## Results and retries

The workstation runner stores receipts and logs in
`C:/AIDevelopment/_tools/push-checks/isd/results`. A pass can be reused for
the identical source tree, validation script and tool versions. Always run
the reviewed PR command to confirm source identity. It will reuse eligible
results without repeating the suite.

1. Check the exit status, recorded tree and log. Missing tools, unexpected
   skips, missing required tests or failed checks block acceptance. Changes
   to workflow definitions require review of the local mapping.
2. If a check is running, coordinate with its owner. Never remove a lock or
   receipt to force another run. Preserve logs for review.
3. Fix the first failure locally. Re-plan a changed commit. For a corrected
   prerequisite on the same failed candidate, append `--retry` to the
   reviewed command. Never use a hosted fallback.

GitHub does not enforce these workstation results. Before an authorized
merge, verify that the PR still has the reviewed parents and tree.
