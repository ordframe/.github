# Contributing to Ordframe

Start with the README and any AGENTS.md in the project you are changing. Project-specific checks take precedence over this guide.

## Describe the change

For a bug, include the version, environment, smallest reproduction, expected result and actual result. For a feature, describe the user, the task and one observable acceptance criterion. Never include credentials, customer data or private logs. Report vulnerabilities through the affected project's private security channel.

## Prepare a branch

Start from an up-to-date default branch in a clean checkout. Use a fork for external contributions. The commands below assume a collaborator working on issue 42 with main as the default branch.

```sh
git fetch origin
git switch -c fix/42-keyboard-focus origin/main
git status --short
```

Keep one task per branch. Reproduce the problem, add a regression check and run the project's documented checks. Review the diff, stage only intended paths and check the staged changes before committing.

```sh
git diff --cached --check
git diff --cached
git commit -m "Restore focus after closing the dialog"
git push -u origin HEAD
gh pr create --draft --base main
```

Alternatively open **Compare & pull request** on GitHub, verify the base and head branches, fill in the [template](PULL_REQUEST_TEMPLATE.md) and choose **Create draft pull request**. Link the issue with `Refs #42`. Use `Closes #42` only when merging resolves the whole issue.

## Review and handoff

- Explain the observable change and its limits. List the exact commands run, results and any checks skipped.
- Include before and after evidence for visible changes. Remove identifying information from screenshots and logs.
- Recheck the latest commit after review edits. Update the existing branch and PR instead of creating duplicates.
- For agent-assisted changes, record the scope, files touched and the next decision. Obtain authorization before pushing or opening a PR. Leave approval, merge and release to the maintainer.
