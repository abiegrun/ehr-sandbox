# Git workflow: branching, commits and merging

| | |
|---|---|
| **Status** | Accepted |
| **Owner** | Engineering (solo developer simulating a team) |
| **Linear issue** | [ABI-2](https://linear.app/ehr-sandbox/issue/ABI-2) |
| **Applies to** | Every change to `abiegrun/ehr-sandbox`, whether a person or an AI agent makes it |
| **Enforced by** | Convention and review for now. Rulesets and CI checks arrive in M2 (see [Enforcement](#11-enforcement)) |

This document defines how work moves from a Linear issue to a merged commit on `main`. Everything in it must work the same for a person and for a Claude Code agent running in its own worktree.

---

## 1. Trunk-based development

- **`main` is the trunk and is always releasable.** Every commit on `main` passes CI (from M2) and could be deployed (from M5).
- **One Linear issue → one short-lived branch → one pull request.** Feature branches live **under 2 days**. If an issue can't be finished in that time, split it in Linear instead of letting the branch grow.
- **There are no other long-lived branches:** no `develop`, `release/*` or per-environment branches. Environments are promoted by deploying the same build artifact (M5), not by merging between branches.
- **Nothing is committed straight to `main`.** All changes, including docs and hotfixes, go through a pull request.
- **Unfinished work** can be merged only if it's invisible to users and safe, for example behind a feature flag or not yet wired into routing. Otherwise it waits on its branch.

## 2. Branch naming

**Decision: keep Linear's default format, including the username prefix.**

```
<linear-username>/abi-<issue-number>-<slug>
e.g. abiegrun/abi-2-define-git-branching-strategy-and-commit
```

Why we keep the prefix:

- It's Linear's default, so there's nothing to configure, and the name Linear generates always matches the one we use.
- The prefix shows who owns the branch. That matters once more people join, and it keeps branch lists grouped by person.
- The `abi-<n>` part is all Linear needs to link the branch, so the prefix costs nothing.

Rules:

1. **Never type a branch name by hand.** Copy it from Linear (issue → *Copy git branch name*, `Ctrl/Cmd + Shift + .`). An agent reads it from the issue's `gitBranchName` field through the Linear MCP.
2. One branch per issue. Don't reuse a branch for a second issue.
3. Always branch from the latest `origin/main`.
4. Delete the branch after it's merged. GitHub's *Automatically delete head branches* setting is planned in ABI-13.

## 3. Commits and pull request titles

We follow [Conventional Commits 1.0](https://www.conventionalcommits.org/en/v1.0.0/). Because we **squash-merge** (section 4), the **PR title becomes the commit message on `main`**. That makes the PR title the one message that must be right.

### PR title format (required)

```
<type>(<scope>): <imperative summary> (ABI-<n>)
```

| Part | Rule |
|---|---|
| `type` | One of `feat`, `fix`, `docs`, `refactor`, `test`, `perf`, `build`, `ci`, `chore`, `revert` |
| `scope` | The area of the code, lowercase: `process`, `api`, `web`, `db`, `infra`, `ci`, or a module such as `patients`, `notes`, `scheduling`, `identity`, `audit` |
| summary | Imperative mood ("add", not "added"), lowercase, no trailing period |
| `(ABI-<n>)` | The Linear issue ID, always last |
| Length | 72 characters or fewer if possible. The ID comes before readability |
| Breaking change | Add `!` after the scope, e.g. `feat(api)!: ...`, and explain it in a `BREAKING CHANGE:` footer in the PR description |

### Commits on a feature branch

- Use the same Conventional Commits style for commits on your branch. It makes review easier, but those commits are squashed, so only the PR title is binding.
- Keep commits focused. Don't mix unrelated changes, even inside one branch.
- AI-assisted commits keep their `Co-Authored-By:` trailer. GitHub carries trailers into the squash commit.

## 4. Merging

- **Squash-merge only.** Merge commits and rebase-merges will be disabled in the repository settings (ABI-13).
- The squash commit message is the PR title. The body is the PR description's summary, and the trailers are kept.
- Before merging, the branch must be up to date with `main` (section 5), CI must be green (from M2), and the review steps in the Definition of Done (ABI-3) must be complete.
- Never merge your own PR without completing the independent review step. The solo-developer review model is defined in ABI-13.
- After merging, delete the remote and local branch and remove its worktree (section 7).

## 5. Keeping a branch up to date

- **Rebase onto `main`. Don't merge `main` into your branch.** This keeps the history linear and makes the squash diff exactly the change under review.

  ```bash
  git fetch origin
  git rebase origin/main
  # resolve any conflicts, then
  git push --force-with-lease
  ```

- `--force-with-lease` is allowed **only on your own feature branch**. It refuses to overwrite commits you haven't seen.
- **Never rewrite `main`:** no force-push, no `reset`, no amending published commits. To undo a merged change, open a `revert` PR.

## 6. Linking work to Linear and monday

Linear is the **source of truth** for requirements and status. monday is a **parallel tracking mirror** for portfolio and sprint views. Every PR must link to both.

### Required PR description lines

```
Closes ABI-<n>
Monday Item ID: <monday item ID>
```

| Line | Purpose |
|---|---|
| `Closes ABI-<n>` | Linear "magic word". It links the PR and moves the issue to **Done** when the PR merges. Use `Refs ABI-<n>` when the PR is only part of the issue. |
| `Monday Item ID: <id>` | Lets monday's GitHub integration find the matching task. Without it, monday's automations don't fire. |

To find the monday item ID, look up the **Linear ID** column (e.g. `ABI-2`) on the monday **Tasks** board, or ask an agent to look it up through the monday MCP. **ABI-2's own PR is the test of which format monday recognizes:** the numeric item ID (e.g. `13825762990`) or the *monday ID* display key (e.g. `TABI-012`). The result is recorded in ABI-4, which also adds both lines to the PR template.

### How the links and status changes happen automatically

| Event | Linear | monday Tasks board |
|---|---|---|
| Start work | Move to **In Progress** by hand, until ABI-5 automates this from branch creation | Set **In Progress** by hand |
| Branch pushed whose name contains `abi-<n>` | Branch linked to the issue | — |
| PR opened, reopened or marked ready for review | PR linked (title, branch or description contains `ABI-<n>`); status set by the ABI-5 automation (**In Review**) | Status → **In Review**, PR link added to the *GitHub PR* column (needs the Monday Item ID line) |
| PR merged | **Done** (because of `Closes ABI-<n>`) | Status → **Done** |
| PR closed without merging | No change | No change |

Rules:

- **Don't move tickets to In Review or Done by hand.** Let the integrations do it, and if one fails to fire, fix the cause.
- If Linear and monday disagree, **Linear wins**. Correct monday from Linear, matching on the *Linear ID* column.
- Never put PHI or secrets in branch names, commit messages or PR descriptions. Every one of these is copied into Linear and monday.

## 7. Parallel work with Git worktrees

Several agents (or an agent and a person) can work at the same time, each in its own **worktree**: a separate working directory that shares one `.git` store.

**Convention: one issue = one branch = one worktree = one agent session.**

### Layout

```
Projects/
├── ehr-sandbox/                       # main checkout: stays on `main`, used for reviews and pulls
└── ehr-sandbox.worktrees/
    ├── abi-3/                         # branch abiegrun/abi-3-define-definition-of-ready-...
    └── abi-6/                         # branch abiegrun/abi-6-write-product-requirements-...
```

Worktree directories are siblings of the repository, named `abi-<n>`, so they're never committed and are easy to find from the issue ID.

### Create, use, clean up

```bash
# from the main checkout
git fetch origin
git worktree add -b abiegrun/abi-3-define-definition-of-ready-and-definition-of \
    ../ehr-sandbox.worktrees/abi-3 origin/main

# work, commit and push from inside ../ehr-sandbox.worktrees/abi-3,
# and start the agent session in that directory

# after the PR is merged
git worktree remove ../ehr-sandbox.worktrees/abi-3
git branch -D abiegrun/abi-3-define-definition-of-ready-and-definition-of   # -D: squash merges aren't ancestors of main
git worktree prune
```

Claude Code can create and clean up its own worktrees. Agents must still use the Linear branch name and the layout above.

### Running two agents without interference

1. **Pick independent issues.** Check the *Blocked by* / *Blocks* relations in Linear (mirrored in monday). Never run an issue in parallel with one that blocks it.
2. **Stay within the issue's scope.** An agent edits only the files its issue names. If two issues need the same file, run them one after the other, not in parallel.
3. **A branch belongs to one worktree.** Git refuses to check out the same branch twice. Don't work around that.
4. **Each worktree has its own runtime state:**
   - Dependencies are installed per worktree (`node_modules`, `.venv`).
   - From M2, each worktree gets its own Docker Compose project name and ports, e.g. `COMPOSE_PROJECT_NAME=abi-3`.
   - Integration tests use throwaway Testcontainers databases, so test runs never share a database.
5. **Shared generated files are resolved by rebasing, never by hand-merging.** For Alembic migrations or the generated OpenAPI client, rebase onto `main` and regenerate. CI (M2) rejects multiple migration heads and stale clients.
6. **The main checkout stays on `main`.** Use it to pull and review, not to develop.

## 8. Releases and tags

- Releases are **annotated SemVer tags** on `main`: `vMAJOR.MINOR.PATCH`, e.g. `v0.3.0`.
- While this is a sandbox, versions stay at `0.y.z`. MINOR goes up for new capabilities and PATCH for fixes.
- Tags are created only on commits that are already on `main`. There are no release branches.
- How tags trigger builds, promotion between environments, generated release notes and Linear Releases is **finalized in M5**.

## 9. Hotfixes

A hotfix is an ordinary change with higher priority. It follows **the same rules**:

1. Create (or reuse) a Linear issue with **Urgent** priority. No issue, no branch.
2. Branch from the latest `origin/main` using Linear's branch name.
3. PR title `fix(<scope>): <summary> (ABI-<n>)`, plus the same description lines, CI and review.
4. Squash-merge, then release with a PATCH tag (from M5).

There is no separate hotfix branch, no cherry-picking onto a release branch and no skipping review.

## 10. Worked examples

ABI numbers other than ABI-2 in these examples are illustrative.

### Example A: feature

| | |
|---|---|
| Linear issue | ABI-42 *Add patient directory search* |
| Branch | `abiegrun/abi-42-add-patient-directory-search` |
| Branch commits | `feat(patients): add search query to repository`, `test(patients): cover search filters and tenant isolation` |
| PR title | `feat(patients): add directory search (ABI-42)` |
| PR description | `Closes ABI-42` and `Monday Item ID: <id>` |
| Squash commit on `main` | `feat(patients): add directory search (ABI-42)` |

### Example B: fix

| | |
|---|---|
| Linear issue | ABI-57 *Appointment list shows cancelled visits* |
| Branch | `abiegrun/abi-57-appointment-list-shows-cancelled-visits` |
| Branch commits | `fix(scheduling): exclude cancelled appointments from list`, `test(scheduling): add regression test for cancelled filter` |
| PR title | `fix(scheduling): exclude cancelled appointments from list (ABI-57)` |
| PR description | `Closes ABI-57` and `Monday Item ID: <id>` |

### Example C: docs (this document's own PR)

| | |
|---|---|
| Linear issue | ABI-2 *Define Git branching strategy and commit conventions* |
| Branch | `abiegrun/abi-2-define-git-branching-strategy-and-commit` |
| Branch commit | `docs(process): define Git branching and commit conventions (ABI-2)` |
| PR title | `docs(process): define Git branching and commit conventions (ABI-2)` |
| PR description | `Closes ABI-2` and `Monday Item ID: 13825762990` |

## 11. Enforcement

| Rule | Now (M0) | Enforced from |
|---|---|---|
| No direct pushes or force-pushes to `main` | Convention | M2 ruleset (ABI-13) |
| Squash-merge only, delete branch after merge | Convention | M2 repository settings (ABI-13) |
| Linear Git history (no merge commits) | Convention | M2 ruleset (ABI-13) |
| PR title format and Linear ID present | Review | M2 CI check |
| `Closes`/`Refs` and Monday Item ID lines | Review | PR template (ABI-4), then M2 CI check |
| Up to date with `main` before merge | Review | M2 ruleset (ABI-13) |

## 12. Quick reference

```bash
# start an issue (main checkout)
git fetch origin
git switch -c <linear-branch-name> origin/main

# ...or in a parallel worktree
git worktree add -b <linear-branch-name> ../ehr-sandbox.worktrees/abi-<n> origin/main

# stay current
git fetch origin && git rebase origin/main && git push --force-with-lease

# publish and open the PR
git push -u origin HEAD
# PR title:       <type>(<scope>): <summary> (ABI-<n>)
# PR description: Closes ABI-<n> / Monday Item ID: <id>
```
