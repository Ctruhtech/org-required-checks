# org-required-checks

Central GitHub Actions workflow used by the Ctruhtech organization ruleset.

Every pull request targeting a protected default branch must pass the
`required-status-check` job before merge.

This repository is internal so the workflow can run on private and internal
repositories in the organization.
