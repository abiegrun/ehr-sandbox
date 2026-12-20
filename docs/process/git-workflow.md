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
3. Always branch from the latest `origin/main`, in a new worktree (section 7).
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
- A rebase rewrites the branch's commits, so updating the PR needs a force-push. **Plain `--force` is never allowed.** Use the lease procedure below.
- **Never rewrite `main`:** no force-push, no `reset`, no amending published commits. To undo a merged change, open a `revert` PR.

### What `--force-with-lease` does and doesn't protect

A bare `git push --force-with-lease` overwrites the remote branch only if it still points where your **remote-tracking ref** (`origin/<branch>`) says it does. That makes it safer than `--force`, but weaker than it looks:

- **A fetch silently renews the lease.** The check compares against `origin/<branch>`, not against commits you've actually looked at or integrated. If anything fetches after someone else pushes (you, an agent, or an IDE with background auto-fetch), `origin/<branch>` moves to their commit, the lease passes, and the push **deletes their work**.
- **It doesn't check that you integrated the remote commits.** The lease says "the remote is where I last saw it", not "my branch contains what's on the remote".
- **On a shared branch it isn't enough.** If two people or agents push to the same feature branch, any rebase and force-push can drop the other's commits, even with a lease.

### Safe procedure (run in the issue's worktree)

```bash
git fetch origin

# 1. The remote branch must contain nothing you don't have.
#    If this prints commits, stop: integrate them first (git rebase @{u}), then start again.
git log --oneline HEAD..@{u}

# 2. Pin the lease to the exact remote commit you just checked, before rewriting anything.
lease=$(git rev-parse @{u})

# 3. Rebase onto main and resolve any conflicts.
git rebase origin/main

# 4. Push with an explicit lease, plus --force-if-includes (Git 2.30+). That flag also
#    refuses the push if the remote tip was never part of your local branch's history.
git push --force-with-lease="$(git branch --show-current):$lease" --force-if-includes
```

If the push is rejected, **don't retry with `--force`**. Someone pushed after your check: fetch, look at what they pushed, and start again at step 1.

Set this once per machine so every lease push also checks inclusion:

```bash
git config --global push.useForceIfIncludes true
```

### Rules for force-pushing

1. Force-push (with the procedure above) **only to a feature branch you own**: one branch, one owner, one worktree (section 7).
2. **Don't rebase or force-push a branch someone else has pushed to.** Agree on a hand-off first: they stop pushing, you integrate their commits (step 1), rebase, push, then tell them. Afterwards they must run `git fetch && git reset --hard @{u}` (after checking they have nothing unpushed) before continuing.
3. Never use a bare `--force-with-lease`. Background auto-fetch (in editors, Git GUIs or agent tooling) is exactly what makes a bare lease unsafe. The explicit lease plus `--force-if-includes` stays safe even when auto-fetch is on.
4. The M2 ruleset (ABI-13) blocks force-pushes to `main` completely. Feature branches stay force-pushable for their owner.

## 6. Linking work to Linear and monday

Linear is the **source of truth** for requirements and status. monday is a **parallel tracking mirror** for portfolio and sprint views. Every PR must link to both.

### Required PR description lines

```
Closes ABI-<n>
Monday Item ID: <numeric monday item ID>
```

| Line | Purpose |
|---|---|
| `Closes ABI-<n>` | Linear "magic word". It links the PR and moves the issue to **Done** when the PR merges. Use `Refs ABI-<n>` when the PR is only part of the issue. |
| `Monday Item ID: <id>` | Lets monday's GitHub integration find the matching task. Without it, monday's automations don't fire. **Use the numeric item ID** (e.g. `13825762990`), not the *monday ID* display key (e.g. `TABI-012`). |

To find the numeric item ID, look up the **Linear ID** column (e.g. `ABI-2`) on the monday **Tasks** board and copy the item's ID (it's also the number at the end of the item's URL), or ask an agent to look it up through the monday MCP. ABI-4 adds both lines to the PR template.

**Verified on PR #1 (ABI-2, 2026-12-20):** with `Monday Item ID: 13825762990` in the description, opening the PR linked it to the monday task (the *GitHub PR* column filled in) and moved the task to **In Review** automatically. Linear linked the PR to ABI-2 and moved the issue to **In Review** automatically at the same time. The *monday ID* display key (`TABI-nnn`) was not tested, so don't use it.

### How the links and status changes happen automatically

| Event | Linear | monday Tasks board | Verified? |
|---|---|---|---|
| Start work | Move to **In Progress** by hand, until ABI-5 automates this from branch creation | Set **In Progress** by hand | Manual step |
| Branch pushed whose name contains `abi-<n>` | Branch linked to the issue | — | Not yet |
| PR opened | PR linked (title, branch or description contains `ABI-<n>`); status → **In Review** | Status → **In Review**, PR link added to the *GitHub PR* column (needs the Monday Item ID line) | **Yes**, both tools, on PR #1 |
| PR reopened, or marked ready for review | Status → **In Review** | Status → **In Review** | Not yet |
| PR merged | **Done** (because of `Closes ABI-<n>`) | Status → **Done** | **Not yet**: to be confirmed when PR #1 merges |
| PR closed without merging | No change | No change | Not yet |

Until the merge transition has been seen working, check both tickets after a merge. If either isn't **Done**, fix the integration instead of moving the ticket by hand, and record the result here.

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
6. **The main checkout stays on `main`.** Use it only to pull `main` (`git pull --ff-only`), review, and create or remove worktrees. Never switch it to a feature branch and never commit in it. Every issue, even a one-line docs change, gets its own worktree.

## 8. Releases and tags

- Releases are **annotated SemVer tags** on `main`: `vMAJOR.MINOR.PATCH`, e.g. `v0.3.0`.
- While this is a sandbox, versions stay at `0.y.z`. MINOR goes up for new capabilities and PATCH for fixes.
- Tags are created only on commits that are already on `main`. There are no release branches.
- How tags trigger builds, promotion between environments, generated release notes and Linear Releases is **finalized in M5**.

## 9. Hotfixes

A hotfix is an ordinary change with higher priority. It follows **the same rules**:

1. Create (or reuse) a Linear issue with **Urgent** priority. No issue, no branch.
2. Branch from the latest `origin/main` in a new worktree, using Linear's branch name.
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
| PR description | `Closes ABI-42` and `Monday Item ID: <numeric item ID>` |
| Squash commit on `main` | `feat(patients): add directory search (ABI-42)` |

### Example B: fix

| | |
|---|---|
| Linear issue | ABI-57 *Appointment list shows cancelled visits* |
| Branch | `abiegrun/abi-57-appointment-list-shows-cancelled-visits` |
| Branch commits | `fix(scheduling): exclude cancelled appointments from list`, `test(scheduling): add regression test for cancelled filter` |
| PR title | `fix(scheduling): exclude cancelled appointments from list (ABI-57)` |
| PR description | `Closes ABI-57` and `Monday Item ID: <numeric item ID>` |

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

All issue work happens in a dedicated worktree (section 7). The main checkout only runs steps 1, 2 and 5; everything else runs inside the worktree.

```bash
# 1. refresh main (main checkout, which stays on main)
git pull --ff-only                    # the main checkout is always on main

# 2. start an issue in its own worktree (run from the main checkout)
git fetch origin
git worktree add -b <linear-branch-name> ../ehr-sandbox.worktrees/abi-<n> origin/main
cd ../ehr-sandbox.worktrees/abi-<n>

# 3. publish and open the PR (from the worktree)
git push -u origin HEAD
# PR title:       <type>(<scope>): <summary> (ABI-<n>)
# PR description: Closes ABI-<n> / Monday Item ID: <numeric monday item ID>

# 4. stay current (from the worktree; full procedure in section 5)
git fetch origin
git log --oneline HEAD..@{u}          # must print nothing
lease=$(git rev-parse @{u})
git rebase origin/main
git push --force-with-lease="$(git branch --show-current):$lease" --force-if-includes

# 5. clean up after the PR merges (from the main checkout)
git worktree remove ../ehr-sandbox.worktrees/abi-<n>
git branch -D <linear-branch-name>
git worktree prune
```
