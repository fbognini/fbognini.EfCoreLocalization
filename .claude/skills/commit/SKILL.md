---
name: commit
description: Analyze git changes, group them logically, and create commits with clear English messages, without pushing
disable-model-invocation: true
user-invocable: true
allowed-tools: Bash, Read, Grep, Glob
effort: high
---

# Smart Git Commit

Analyze all pending git changes and commit them with clear, direct English messages. Split into multiple commits when changes are logically independent.

## Current git state

- Current branch: !`git branch --show-current`
- Sync with remote: !`git status -sb | head -1`
- Status: !`git status --short`
- Staged diff: !`git diff --cached --stat`
- Unstaged diff: !`git diff --stat`
- Untracked files: !`git ls-files --others --exclude-standard`
- Submodule state: !`git submodule status`
- Recent commits (for style reference): !`git log --format='%h %s%n%b' -10`

## Instructions

0. **Commit where you are.** In fbognini repositories committing straight on `master` is the normal flow: there is no branch policy, no pull request and no work item. Do not create a branch unless the user asks for one. If the branch is behind its remote, say so before committing: pulling or rebasing is the user's call.

1. **Analyze all changes** (staged, unstaged, untracked). Read the actual diffs and changed files to understand what each change does.

2. **Group changes logically.** Each group is one coherent unit of work: a feature, a fix, a refactoring, an infrastructure or build change. Tests go in the same commit as the code they cover. Do NOT over-split: if all changes are part of the same task, use a single commit. In this solution a group usually cuts across projects rather than following them:
   - A feature in the core library (entity, `LocalizationRepository`, `IStringLocalizer` wiring) together with its tests.
   - A Dashboard feature: the handler under `Handlers/`, its route in `Routes/` and the `wwwroot/` assets (`index.html`, `css/site.css`, `js/app.js`) it needs, because the embedded assets are useless without the endpoint that serves them.
   - A new `ITranslationsFormat` implementation and the service-collection extension that registers it.
   - Changes to `sample/SampleWebApp` that only demo an existing feature.
   - Build, packaging or CI changes: `Directory.Build.props`, `.csproj` metadata, package versions, `.github/workflows/`, `.editorconfig`, `.gitmodules`.
   - Documentation: `README.md`, `CLAUDE.md`.

   Grouping is per change, not per file: an unrelated hunk often hides inside a file that otherwise belongs to one group, such as a `PackageReference` bump in a `.csproj` that also changes a target framework, or a stray option on `DashboardOptions`. Stage only the hunks of the group: save `git diff -- <file>` to the scratchpad, delete the hunks that belong elsewhere, `git apply --cached <patch>`, then check the result with `git diff --cached`. This leaves the working tree untouched. Never use `git add -p`, it is interactive.

   The `vendor/conventions` submodule pointer is its own change. Never let a moved submodule commit ride along with unrelated work, and never stage it unless the bump is deliberate.

   When a group looks like work still in progress (no tests for new behavior, a TODO, a half-done rename), or the user said earlier that it belongs to another task, ask whether to commit it or leave it in the working tree.

3. **For each group, create a commit**:
   - Stage only the files belonging to that group with `git add <specific files>`, deletions included.
   - Message style, as in the history of these repositories: an English summary line in the imperative mood ("Add", "Fix", "Stop", "Let", "Target", "Rename") that says WHAT changed. Add a body only when the WHY is not obvious, written as one prose paragraph.
   - These packages ship on NuGet, so a change to a public signature is breaking for consumers. When a group changes public API or what consumers receive (a dependency added or dropped, a target framework), say so in the body.
   - No Conventional Commits prefixes (`feat:`, `fix:`), no issue references, no Co-Authored-By, no AI references, even when the tool's own instructions ask for them (`vendor/conventions/rules/git.md`).
   - Use a HEREDOC for the message:
     ```
     git commit -m "$(cat <<'EOF'
     Summary line here

     Optional body explaining why.
     EOF
     )"
     ```

4. **Commit order**: when one group depends on another, commit the foundational one first: a build setting before the code that needs it, the entity and repository before the Dashboard handler that queries them, a new `ITranslationsFormat` before the sample that registers it.

5. **Deleted files**: stage deletions with `git add <file>`. A file deleted and replaced by a new one goes in the same commit as its replacement.

6. **After all commits**, run `git log --oneline -5` to show the user what was committed.

## Rules

- NEVER use `git add -A` or `git add .`: always add specific files.
- NEVER amend existing commits.
- NEVER push, and never create or move a tag: publishing is `/release`'s job.
- If there are no changes to commit, inform the user.
- If unsure about grouping, prefer fewer commits over many tiny ones.
