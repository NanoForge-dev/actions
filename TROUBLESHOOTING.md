# Troubleshooting

This guide covers common problems when using or developing the NanoForge actions in this repository.

## An action does not start

Check that the workflow file uses the correct action path and version, that required inputs are present and that the job has the permissions the action needs. Compare your workflow with the examples in the README and the templates folder.

## Inputs are ignored or rejected

Confirm input names match the action metadata exactly, including spelling and case. Check whether values need quoting in YAML, especially values that look like numbers, booleans or lists.

## Permission or token errors

Review the workflow permissions block and any token passed to the action. Release and registry actions may need write access to contents, packages or pull requests. Never print tokens in logs.

## Local development problems

Use the Node and Bun versions named in .nvmrc and .bun-version, install dependencies with the package manager named in package.json and rerun the failing script from a clean checkout if results look stale.

## Release action problems

For the release, prerelease and registry folders, check version inputs, changelog settings and whether a tag or release already exists for the version you are trying to publish.

## Still stuck?

Search existing GitHub issues first. If you open a new issue, include the action name, the workflow snippet with secrets removed, the full error message, a link to the failing run if it is public and what you expected to happen.
