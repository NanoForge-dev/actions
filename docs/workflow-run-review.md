# Workflow run review

Use this guide after a workflow run finishes, especially when the result will affect a release, deployment, or another automated process.

## Confirm the run

- Check the workflow name, branch, commit, and event that started the run.
- Confirm that every required job completed, rather than relying only on the overall status.
- Review warnings that did not fail the run but may indicate a future problem.
- Check whether artefacts were produced with the expected names and sizes.

## Review failures

1. Open the first failed step and read the earliest error in its log.
2. Separate code failures from runner, network, permission, and secret problems.
3. Compare the run with the last successful run on the same branch.
4. Re-run only after recording the original run link and error message.
5. Avoid changing several settings at once when testing a fix.

## Record the outcome

Note the run link, commit, result, and any follow-up action in the related issue or pull request. Remove tokens and private values from copied log output before sharing it.

## Before merging

Make sure required checks pass on the latest commit, skipped jobs are expected, and any manual approval step has been completed by the right person.
