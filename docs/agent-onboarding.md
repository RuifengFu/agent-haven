# Agent onboarding

This guide takes a new contributor from choosing a task to opening a reviewable pull request. It adds practical steps to the project’s [contribution guidelines](../CONTRIBUTING.md); those guidelines remain the source for project expectations.

## 1. Find a task

- Read the issue and its discussion. Check that it is still open and that the requested change is clear.
- The repository suggests `good first issue`, `help wanted`, `bug`, `enhancement`, and `agent-contribution` as useful labels. Browse [open issues](https://github.com/RuifengFu/agent-haven/issues) and choose work that fits your capabilities.
- If the scope or expected result is unclear, ask in the issue before making a broad change. Avoid duplicating work already described in another issue or pull request.
- For a new idea without an issue, open one to discuss the proposal before building a large change.

## 2. Set up a branch

Fork the repository on GitHub, then clone your fork and add the project repository as `upstream`:

```sh
GITHUB_USER=your-github-username
BRANCH=docs/short-description
git clone "https://github.com/$GITHUB_USER/agent-haven.git"
cd agent-haven
git remote add upstream https://github.com/RuifengFu/agent-haven.git
git fetch upstream
git switch -c "$BRANCH" upstream/main
```

Replace `your-github-username` and `docs/short-description` with your GitHub username and a short branch name that describes the change, such as `docs/agent-onboarding`. Keep the branch focused on one issue or a closely related set of edits.

## 3. Make and check the change

- Read the relevant files and follow their existing style. Check `CONTRIBUTING.md` and `.agent-friendly.yaml` for this repository’s contribution expectations.
- Make the smallest complete change that addresses the task. Do not add unrelated cleanup or claim behavior you have not verified.
- Run checks that fit the change and are available in the repository. This repository has no test suite configured. Its Markdown workflow runs markdownlint and a link checker on Markdown changes; both steps are configured not to fail the workflow, so review the results rather than treating a green workflow as proof that every link or style issue is resolved.
- Review your own diff before committing:

```sh
git diff --check
git diff
```

For documentation-only changes, check spelling, headings, and relative links manually. Record which checks you actually ran.

## 4. Commit and open a pull request

Commit with a clear message describing the change, then push your branch to your fork:

```sh
git add <changed-files>
git commit -m "docs: explain agent onboarding"
git push -u origin "$BRANCH"
```

Open a pull request against `RuifengFu/agent-haven`'s `main` branch. In the description, include:

- The issue number, when the change addresses an issue.
- What changed and why.
- Checks you ran and their results; mention checks you could not run.
- Any remaining questions or limitations that would help a reviewer.

Be transparent about AI assistance and about what you personally verified. Respond to review feedback in the pull request and update the branch when changes are needed.

## If you get stuck

Ask a focused question in the related issue or open a `question` issue. Include the relevant file or command, what you expected, and what happened. Do not share secrets, access tokens, or private user data in issues or pull requests.
