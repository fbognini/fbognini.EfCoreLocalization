---
name: release
description: Commit pending changes, bump the version of fbognini.EfCoreLocalization, .Dashboard and .Excel and publish all three to nuget.org through the tag-triggered workflow
disable-model-invocation: true
user-invocable: true
argument-hint: "[version, e.g. 0.3.0 or 0.4.0-alpha.1]"
allowed-tools: Bash, Read, Edit, Grep, Glob
effort: high
---

# Release fbognini.EfCoreLocalization

Commit what is pending, pick the next SemVer version, bump it and publish the packages. Publishing is the `publish` workflow in `.github/workflows/publish.yml`: pushing a `v*` tag builds, tests and packs the whole solution with the version taken from the tag, checks that `fbognini.EfCoreLocalization`, `fbognini.EfCoreLocalization.Dashboard` and `fbognini.EfCoreLocalization.Excel` were all produced, and pushes them to nuget.org with their symbol packages, the core package first. The three packages always share one version, even when only one of them changed.

Requested version: `$ARGUMENTS` (empty means: propose one from the changes).

## Current state

- Current branch: !`git branch --show-current`
- Sync with remote: !`git status -sb | head -1`
- Status: !`git status --short`
- Staged diff: !`git diff --cached --stat`
- Unstaged diff: !`git diff --stat`
- Untracked files: !`git ls-files --others --exclude-standard`
- Latest tag: !`git describe --tags --abbrev=0`
- VersionPrefix in Directory.Build.props: !`grep -o '<VersionPrefix>[^<]*' Directory.Build.props`
- Commits since the latest tag: !`git log --oneline "$(git describe --tags --abbrev=0)..HEAD"`
- Recent commits (for style reference): !`git log --format='%h %s%n%b' -10`

## Instructions

0. **Check the starting point.** Releases are cut from `master`, and in this repo committing straight on `master` is the normal flow.
   - If the current branch is not `master`, stop and ask the user how to proceed.
   - Run `git fetch origin --tags`. If `master` is behind `origin/master`, stop and tell the user: pulling or rebasing is their call.
   - If there are no pending changes and no commits since the latest tag, say there is nothing to release and stop.

1. **Commit the pending changes**, if any. Read `.claude/skills/commit/SKILL.md` and follow its instructions and rules: grouping, hunk-level staging, message style. The release does not change them, so they live in that one file. Its ban on pushing and tagging covers this step only: steps 7 and 8 below push and tag.

2. **Pick the version.** Read `git log <latest tag>..HEAD` and `git diff <latest tag>..HEAD -- src Directory.Build.props` to judge the impact on consumers of the three packages. `Directory.Build.props` matters too: it holds the shared target frameworks and `ExtensionsVersion`, the EF Core version of each framework. The packages are still on `0.x`, where SemVer lets the minor carry breaking changes:
   - Minor: a public type or member removed, renamed or with a changed signature, a default behavior consumers rely on changed, a target framework added or dropped, a dependency added, dropped or moved to a new major, a new public type, member or option. Example: adding export and import with the Excel package produced 0.2.0; adding `net10.0` and moving to the ASP.NET Core shared framework produced 0.3.0.
   - Patch: fixes only, with no new public surface and nothing consumers have to change.
   - `1.0.0` is a product decision: never propose it, use it only when the user asks for it.
   - A prerelease (`0.4.0-alpha.1`) is allowed when the user asks for one.
   - If `$ARGUMENTS` carries a version, validate it against the rules above and say so if it looks wrong, but let the user decide.
   - The version must be greater than the latest tag, and `v<version>` must not exist locally (`git tag -l`) or on the remote (`git ls-remote --tags origin`), nor on nuget.org for any of the three packages (`https://api.nuget.org/v3-flatcontainer/<lowercase id>/index.json`).
   - Present the version with a one-line reason per bump-driving change, and wait for the user to confirm it.

3. **Check the scope of the packages.** Only `fbognini.EfCoreLocalization`, `fbognini.EfCoreLocalization.Dashboard` and `fbognini.EfCoreLocalization.Excel` are published. `sample/SampleWebApp` and `tests/` set `IsPackable` to false: if commits since the latest tag touched only them, tell the user those changes do not ship with this release.

4. **Verify the build.** Run `dotnet build --configuration Release`, `dotnet test --configuration Release` and `dotnet pack --configuration Release --output <scratchpad>`, the same steps the workflow runs; the tests use SQLite in memory and need no database server. In Git Bash write MSBuild properties as `-p:`, because `/p:` is rewritten into a Windows path. Check that the pack produced all three packages, and read the nuspec of each one for its framework groups and dependency versions. On failure stop and report the decisive error: a red build here is a red publish later.

5. **Bump the version.** Edit `<VersionPrefix>` in `Directory.Build.props` to the version without its prerelease suffix, nothing else, and commit only that file as `Bump version to <version>`. Skip the commit when `VersionPrefix` already matches. `VersionPrefix` only serves local builds: the published version always comes from the tag.

6. **Ask for the go-ahead before anything leaves the machine.** Show `git log --oneline origin/master..HEAD` and the version, and state plainly that pushing the tag publishes all three packages to nuget.org right away: the workflow publishes through trusted publishing, and the `nuget` environment has no required reviewer, only a policy that admits `v*` tags. A version published on nuget.org cannot be deleted, only unlisted, and its number can never be reused. Wait for an explicit yes given in this run.

7. **Push `master` and wait for CI.**
   - `git push origin master`.
   - Find the `build` run for the pushed commit with `gh run list --workflow build --branch master --commit <sha> --json databaseId,status` (it may take a few seconds to appear), then `gh run watch <id> --exit-status` with a timeout of at least 10 minutes.
   - If the run fails, show `gh run view <id> --log-failed` trimmed to the decisive lines and stop: do not tag.

8. **Tag and publish.**
   - Create an annotated tag on the bump commit, or on `HEAD` when step 5 skipped it, whose message is the bare version: `git tag -a v<version> -m <version>`. Tags up to `v0.2.0` are lightweight; from `v0.3.0` on they are annotated, as in fbognini and fbognini.WebFramework.
   - Push that tag alone: `git push origin v<version>`.
   - Find the `publish` run for the tag and watch it with `gh run watch <id> --exit-status`.
   - If it fails, show the failing step and stop. Do not delete or move the tag without asking. A failure in the NuGet login step, or a push rejected with 401 or 403, points at the setup outside the repo: the trusted publishing policy on nuget.org, which must name this repository, `publish.yml` and the `nuget` environment, or the `NUGET_USER` secret of that environment. The user has to fix those. After a partial failure the escape hatch is a manual dispatch of the same workflow on the tag, `gh workflow run publish --ref v<version> -f version=<version>`, safe because each push uses `--skip-duplicate`. Dispatching from `master` does not work: the `nuget` environment admits only `v*` tags.

9. **Report.** Show `git log --oneline -5`, the tag, the two run URLs and the three package pages, `https://www.nuget.org/packages/fbognini.EfCoreLocalization/<version>`, `https://www.nuget.org/packages/fbognini.EfCoreLocalization.Dashboard/<version>` and `https://www.nuget.org/packages/fbognini.EfCoreLocalization.Excel/<version>` (indexing can take a few minutes). List the consumer-facing changes in two or three lines, including anything consumers must do to adopt them, such as a package to add or a framework reference they now need.

## Rules

- NEVER use `git add -A` or `git add .`: always add specific files.
- NEVER amend, rebase or force-push.
- NEVER push before the explicit go-ahead of step 6. An approval from an earlier run does not count.
- NEVER use `git push --tags`: push the one release tag by name.
- NEVER move, delete or reuse a version tag that already exists.
- NEVER release one package without the others: the three always ship together with one version.
- If unsure about grouping, prefer fewer commits over many tiny ones.
