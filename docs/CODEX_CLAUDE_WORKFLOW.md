# Codex Implementation and Claude Code Review Workflow

Use this guide for focused changes in repositories created from this template. It keeps implementation, independent review, automated validation, and Git actions separate and easy to verify.

## Tool roles

- **ChatGPT or the project command center** plans the work and prepares focused prompts.
- **GitHub Desktop** is the primary interface for creating branches, reviewing changes, committing, publishing, and synchronizing with GitHub.
- **Codex** generally implements the requested change and runs local validation.
- **Claude Code** independently reviews important changes. During a read-only review, it must report findings without editing files or fixing anything.
- **GitHub Actions** runs the required automated validation before merge.
- **VS Code** opens the repository, shows files, and provides a terminal for starting Codex and Claude Code.

Small, low-risk changes may not need a separate Claude Code review. Use independent review for important code and for changes involving security, deployment, data, authentication, payments, infrastructure, or reusable templates.

## Standard workflow

1. Open GitHub Desktop, select the repository, and click **Fetch origin**.
2. In **Current branch**, switch to `main`. Confirm GitHub Desktop shows no local changes and that `main` is up to date with the remote repository. If it offers **Pull origin**, pull before continuing.
3. Click **Current branch**, choose **New branch**, enter a short focused name, confirm it is based on `main`, and click **Create branch**.
4. In GitHub Desktop, choose **Repository > Open in Visual Studio Code**.
5. In VS Code, choose **Terminal > New Terminal**. Run `pwd`, `git branch --show-current`, and `git status --short`. Verify the repository directory, the new branch name, and an empty status result. Stop if anything does not match.
6. In that terminal, start Codex from the repository directory by running `codex`.
7. Paste a tightly scoped implementation prompt, using the template below. Name the allowed files, requested outcome, checks, and prohibited actions.
8. Require Codex to read `AGENTS.md`, `CLAUDE.md`, `README.md`, and all applicable repository instructions before changing anything.
9. Require Codex to run the repository's documented validation commands and `git diff --check`, then inspect the status and complete diff.
10. Require Codex to stop after reporting. It must not commit, push, publish, install packages, update dependencies or tools, deploy, or perform other remote actions.
11. Inspect every resulting file in VS Code. In GitHub Desktop, review every line on the **Changes** tab and confirm only expected files changed.
12. Open a new terminal in the same VS Code window with **Terminal > New Terminal**. Verify the path, branch, and status again, then start Claude Code from that repository and branch by running `claude`.
13. Paste the read-only independent-review prompt below. Tell Claude Code not to edit, create, delete, rename, move, format, or fix any file.
14. Require Claude Code to list findings by severity and finish with exactly one verdict: `APPROVE` or `REQUEST CHANGES`.
15. If the verdict is `REQUEST CHANGES`, return to Codex with a focused correction prompt containing only the confirmed findings. Have Codex make the smallest safe corrections, rerun validation and `git diff --check`, and stop without committing. Inspect the diff and repeat the independent review.
16. If the verdict is `APPROVE`, return to GitHub Desktop, confirm the final diff, enter a focused commit summary, and click **Commit to _branch-name_**.
17. Click **Publish branch** in GitHub Desktop.
18. Click **Create Pull Request**, then open the pull request on GitHub. Add a clear summary of what changed and list the validation commands and results.
19. Wait for all required GitHub Actions checks to finish. Investigate failures; do not merge while a required check is failing.
20. When the change is intended for `main`, review the pull request one final time and merge it using **Create a merge commit**.
21. Return to GitHub Desktop, switch to `main`, and click **Fetch origin**. If offered, click **Pull origin**. Confirm the merged commit is present, no local changes remain, and `main` is synchronized.
22. Delete the merged branch locally in GitHub Desktop, then delete its remote branch when GitHub or GitHub Desktop offers that option. Verify that `main` remains selected and clean.

If a branch was only a temporary workflow test, or if its work was rejected, close its pull request without merging. Return to a clean, synchronized `main`, then delete the local and remote test branch. Review uncommitted files carefully before discarding any work because that action can be difficult to undo.

## Codex implementation prompt

Copy, paste, and replace the bracketed fields:

```text
Work only in this repository on the current focused branch.

Goal:
[Describe one specific outcome.]

Allowed files:
- [path/to/file]
- [path/to/another-file]

Requirements:
- [Requirement]
- [Requirement]

Before making changes:
1. Read AGENTS.md, CLAUDE.md, README.md, and all applicable repository instructions.
2. Verify the repository path, current branch, and clean starting state.
3. Inspect the relevant files and state a brief plan.
4. Stop and report if the path, branch, starting state, allowed files, or instructions do not match this prompt.

Make the smallest safe change. Preserve existing behavior and formatting outside the requested scope. Do not access or expose secrets.

After editing:
1. Run [repository validation command(s)].
2. Run git diff --check.
3. Run git status --short and inspect the complete diff.
4. Confirm only the allowed files changed.
5. Report the files changed, what changed, validation results, and any concerns.

Do not commit, push, publish, merge, install packages, update dependencies or tools, deploy, or perform remote actions. Stop after reporting.
```

## Claude Code read-only review prompt

Copy, paste, and replace the bracketed fields:

```text
Perform an independent, read-only review of the current branch compared with main.

Intended change:
[Describe the intended outcome and allowed file scope.]

Read AGENTS.md, CLAUDE.md, README.md, and all applicable repository instructions first. Verify the repository path, current branch, status, and changed files. Stop and report if anything does not match the intended scope.

Do not edit, create, delete, rename, move, format, or fix any file. Do not commit, push, publish, merge, install, update, deploy, or access secrets.

Review the complete diff for correctness, missing requirements, regressions, security or privacy risks, unclear beginner guidance, validation gaps, and unrelated changes. You may run read-only inspection commands and the repository's existing validation commands, but do not change the repository.

Report findings in severity order: CRITICAL, HIGH, MEDIUM, then LOW. For each finding, give the file and line, the problem, its impact, and the smallest recommended correction. If there are no findings, say so clearly.

Finish with exactly one verdict on its own line:
APPROVE
or
REQUEST CHANGES
```

## Safety checklist

- [ ] Never begin from a dirty repository.
- [ ] Never work directly on `main`.
- [ ] Never let an implementation agent commit, push, publish, deploy, install packages, update tools, or handle secrets unless a task explicitly and safely requires it.
- [ ] Never merge with failing checks or an unresolved `REQUEST CHANGES` verdict.
- [ ] Never expose tokens, passwords, credentials, private keys, or secret files in prompts, screenshots, diffs, logs, or commits.
- [ ] Stop when the repository path, branch, expected files, or instructions do not match.
