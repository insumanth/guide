# Modern Git Power User Guide

An opinionated, practical guide to the most useful modern Git features, workflows, and configuration for advanced daily use.

---

## Table of Contents

1. [What “Modern Git” Means](#what-modern-git-means)
2. [Core Modern Commands](#core-modern-commands)
   - [git switch](#git-switch)
   - [git restore](#git-restore)
   - [git worktree](#git-worktree)
3. [Clean History Workflows](#clean-history-workflows)
   - [Fixup commits](#fixup-commits)
   - [Autosquash](#autosquash)
   - [Rebase with update-refs](#rebase-with-update-refs)
   - [Rebase merges](#rebase-merges)
   - [Range-diff](#range-diff)
4. [Conflict Resolution Power Tools](#conflict-resolution-power-tools)
   - [rerere](#rerere)
   - [zdiff3 conflict style](#zdiff3-conflict-style)
   - [remerge diff](#remerge-diff)
5. [Investigation and Recovery Tools](#investigation-and-recovery-tools)
   - [git bisect](#git-bisect)
   - [git blame with ignored revisions](#git-blame-with-ignored-revisions)
   - [reflog](#reflog)
   - [restore vs reset vs revert](#restore-vs-reset-vs-revert)
6. [Large Repository and Monorepo Features](#large-repository-and-monorepo-features)
   - [git maintenance](#git-maintenance)
   - [commit-graph](#commit-graph)
   - [sparse-checkout](#sparse-checkout)
   - [partial clone](#partial-clone)
   - [FSMonitor and untracked cache](#fsmonitor-and-untracked-cache)
   - [parallel checkout](#parallel-checkout)
   - [Scalar](#scalar)
   - [bundle URI](#bundle-uri)
7. [Modern Daily Workflows](#modern-daily-workflows)
   - [Trunk-based development](#trunk-based-development)
   - [Stacked diffs / stacked PRs](#stacked-diffs--stacked-prs)
   - [Release workflow](#release-workflow)
8. [Recommended Git Configuration](#recommended-git-configuration)
9. [Power Aliases](#power-aliases)
10. [Best Practices](#best-practices)
11. [What to Stop Doing](#what-to-stop-doing)
12. [Adoption Plan](#adoption-plan)
13. [Copy-Paste Command Recipes](#copy-paste-command-recipes)
14. [Reference Links](#reference-links)

---

## What “Modern Git” Means

Modern Git is not about using every command. It is about using a smaller set of sharper tools with clearer intent.

The main ideas:

- Use **`git switch`** for branch movement.
- Use **`git restore`** for file restoration.
- Use **`git worktree`** instead of stash-heavy or reclone-heavy workflows.
- Use **fixup commits + autosquash** instead of messy cleanup commits.
- Use **rebase with `--update-refs`** when working with dependent local branches.
- Use **`rerere`** to reuse conflict resolutions.
- Use **`range-diff`** to compare patch series revisions.
- Use **maintenance, commit-graph, sparse-checkout, partial clone** for large repos.
- Prefer **small, reviewable commits and branches** over giant PRs.

---

## Core Modern Commands

### git switch

`git switch` is the branch-focused replacement for many `git checkout` uses.

#### Why it matters

`git checkout` historically did too many unrelated things:

- switch branches
- detach HEAD
- restore files
- create branches

`git switch` makes branch operations clearer and safer.

#### Examples

```bash
# switch to an existing branch
git switch main

# create and switch to a new branch
git switch -c feature/api-cleanup

# switch to previous branch
git switch -

# detach HEAD
git switch --detach HEAD~3
```

#### When to use it

Use `git switch` whenever your goal is about **branches**, not files.

---

### git restore

`git restore` is the file/content-focused replacement for many file-oriented `git checkout` cases.

#### Why it matters

It makes restoration intent explicit:

- restore file from index to working tree
- unstage file
- restore from another commit
- patch-selective restore

#### Examples

```bash
# discard unstaged changes in a file
git restore path/to/file

# unstage a file
git restore --staged path/to/file

# restore both index and working tree to HEAD
git restore --source=HEAD --staged --worktree path/to/file

# restore from another commit
git restore --source=HEAD~1 -- path/to/file

# interactively restore selected hunks
git restore -p path/to/file
```

#### Rule of thumb

- Use `switch` for branches.
- Use `restore` for files.

---

### git worktree

`git worktree` is one of the best Git features most developers still underuse.

It lets you check out multiple branches from the same repository **at the same time**, in different directories, without recloning.

#### Why it matters

Without worktrees, people often:

- stash constantly
- make unnecessary temporary commits
- reclone the repo
- lose context switching between tasks

With worktrees, you can keep separate directories for:

- current feature
- hotfix
- release branch
- code review reproduction
- risky history rewrite

#### Examples

```bash
# create a new worktree and new branch from main
git worktree add ../hotfix -b hotfix main

# add a worktree for an existing branch
git worktree add ../release release/2026.03

# list worktrees
git worktree list

# remove a worktree
git worktree remove ../hotfix
```

#### Great use cases

- urgent production fix without disturbing current feature work
- testing two branches side by side
- stacked branch development
- long rebase or conflict resolution in isolation

---

## Clean History Workflows

### Fixup commits

Fixup commits are the modern way to refine earlier commits without manually restructuring history later.

#### Why they matter

Instead of making a vague commit like:

```bash
git commit -m "misc fixes"
```

You can explicitly attach a change to the commit it belongs to.

#### Examples

```bash
# content fix for an earlier commit
git commit --fixup=<sha>

# replace the target commit's message too
git commit --fixup=amend:<sha>

# reword only
git commit --fixup=reword:<sha>
```

This produces structured fixup commits that `rebase --autosquash` can automatically reorder and squash.

---

### Autosquash

Autosquash automatically places fixup and squash commits where they belong during interactive rebase.

#### Example

```bash
git rebase -i --autosquash main
```

#### Why it matters

It avoids manual editing of the rebase todo list for common cleanup.

#### Best use

During review or just before pushing a cleaned-up branch.

---

### Rebase with update-refs

`git rebase --update-refs` is a huge improvement when you maintain dependent local branches.

#### What it does

When a rebase rewrites commits, Git can automatically update other local branch refs that pointed into the rewritten range.

#### Example

```bash
git rebase --update-refs main
```

#### Why it matters

Without it, rebasing one branch in a local stack can leave downstream branches pointing to old commit history.

#### Especially useful for

- stacked branches
- patch stacks
- long-lived feature decompositions

---

### Rebase merges

By default, rebase flattens merge commits. `--rebase-merges` preserves branch topology where useful.

#### Example

```bash
git rebase --rebase-merges main
```

#### Use it when

Your branch has meaningful internal merge structure that should survive rebasing.

#### Avoid it when

Your branch is simple and linear. Do not add complexity unless topology matters.

---

### Range-diff

`git range-diff` compares **two versions of a patch series** or commit range.

#### Why it matters

After rewriting or updating a series of commits, a normal diff between final branch tips often does not explain what changed at the patch level.

`range-diff` does.

#### Example

```bash
git range-diff origin/main...v1 origin/main...v2
```

#### Great for

- comparing v1 vs v2 of a patch series
- reviewing changes after rebase cleanup
- understanding what changed between PR revisions

---

## Conflict Resolution Power Tools

### rerere

`rerere` stands for **reuse recorded resolution**.

#### What it does

Git records how you resolved a conflict. If the same conflict appears again, Git can reuse that resolution automatically.

#### Enable it

```bash
git config --global rerere.enabled true
```

#### Why it matters

It saves huge amounts of time when:

- repeatedly rebasing a long-lived branch
- working on stacked branches
- replaying cherry-picks
- resolving recurring conflict patterns in active files

---

### zdiff3 conflict style

Set conflict style to `zdiff3` for better conflict markers.

#### Enable it

```bash
git config --global merge.conflictStyle zdiff3
```

#### Why it matters

It preserves useful ancestor context while trimming redundant matching lines, making conflicts easier to understand than classic conflict markers.

---

### Remerge diff

You can inspect merge commits more intelligently with remerge diff.

#### Example

```bash
git show --remerge-diff <merge-commit>
```

#### Why it matters

This helps answer:

- What did this merge actually introduce?
- Which conflict resolution choices were made?
- Why does the merge commit differ from simply taking one side?

This is especially good for debugging or reviewing non-trivial merges.

---

## Investigation and Recovery Tools

### git bisect

`git bisect` uses binary search over history to find the commit that introduced a bug.

#### Manual flow

```bash
git bisect start
git bisect bad
git bisect good <known-good-commit>
```

Then test each commit Git chooses and mark it as `good` or `bad`.

#### Automated flow

```bash
git bisect run ./test-regression.sh
```

#### Why it matters

This can turn a 400-commit search into around 9 tests.

#### Best for

- performance regression discovery
- build break root-cause analysis
- subtle behavior changes

---

### git blame with ignored revisions

Mass formatting, import shuffles, and generated code updates can ruin blame usefulness.

Use an ignore list.

#### Example file

`.git-blame-ignore-revs`

```text
abc1234deadbeef000000000000000000000000
1234567deadbeef000000000000000000000000
```

#### Config

```bash
git config blame.ignoreRevsFile .git-blame-ignore-revs
```

#### Why it matters

It restores useful authorship history by skipping mechanical commits.

---

### reflog

`reflog` is your recovery parachute.

#### Why it matters

Even if you “lost” commits with reset, rebase, or branch movement, reflog often still knows where HEAD and refs used to point.

#### Examples

```bash
# show recent HEAD movements
git reflog

# recover after accidental reset
git switch -c rescue HEAD@{3}

# inspect previous position
git show HEAD@{1}
```

#### Use it for

- recovering dropped commits
- undoing bad resets
- finding pre-rebase state
- restoring deleted local branch tips

---

### restore vs reset vs revert

These are commonly confused.

#### `git restore`

Use for restoring file contents or index/worktree state.

#### `git reset`

Use for moving refs and optionally changing index/worktree state.

Common forms:

```bash
# unstage file
git reset HEAD path/to/file

# move branch pointer, keep worktree
git reset --soft HEAD~1

# move branch pointer and reset index
git reset --mixed HEAD~1

# destroy local worktree/index changes too
git reset --hard HEAD~1
```

#### `git revert`

Use for **creating a new commit that reverses an earlier commit**, especially on shared history.

```bash
git revert <sha>
```

#### Safe rule

- local cleanup: `restore` or `reset`
- public/shared history rollback: `revert`

---

## Large Repository and Monorepo Features

### git maintenance

Git maintenance automates repository optimization tasks in the background or on schedule.

#### Why it matters

Instead of relying on occasional manual `gc`, maintenance handles tasks like:

- commit-graph updates
- prefetch
- loose object cleanup
- incremental repack

#### Examples

```bash
# start scheduled maintenance
git maintenance start

# register the current repo
git maintenance register

# run a specific task now
git maintenance run --task=commit-graph
```

#### Use this if

- your repo is large
- your fetch/log/status performance is degrading
- you work in monorepos or active repos all day

---

### commit-graph

The commit-graph stores metadata that speeds up commit graph traversal.

#### Why it matters

It improves operations involving history walks, especially in large repos.

#### Useful config

```bash
git config --global fetch.writeCommitGraph true
```

This lets fetch update commit-graph information automatically.

---

### sparse-checkout

Sparse checkout limits the working tree to only selected directories or files.

#### Why it matters

Huge repos become much more manageable when you only check out what you need.

#### Example

```bash
git sparse-checkout init --cone --sparse-index
git sparse-checkout set backend/ api/ docs/
```

#### Best for

- monorepos
- focused service ownership
- CI/debugging on one subsystem

---

### partial clone

Partial clone avoids downloading all blobs up front.

#### Example

```bash
git clone --filter=blob:none --sparse <repo>
cd <repo>
git sparse-checkout set backend/ api/
```

#### Why it matters

This dramatically reduces clone size and startup time for giant repositories.

---

### FSMonitor and untracked cache

These help with worktree performance, especially `git status`.

#### Config

```bash
git config --global core.fsmonitor true
git config --global core.untrackedCache true
```

#### Why they matter

- FSMonitor reduces expensive filesystem scanning on supported platforms.
- Untracked cache speeds up untracked file discovery.

#### Best fit

- large repos
- many-file working trees
- frequent status/add operations

---

### parallel checkout

Checkout-like operations can use multiple workers.

#### Config

```bash
git config --global checkout.workers 0
```

`0` means auto-detect available cores.

#### Why it matters

This can reduce checkout/switch/restore cost in large repos or fast storage setups.

---

### Scalar

Scalar is a Git helper focused on large repository performance and usability.

#### Why it matters

It configures and manages several large-repo optimizations in one tool.

#### Best for

- very large repos
- organizations standardizing Git performance defaults
- developers who want sensible large-repo setup without manual tuning

---

### bundle URI

Bundle URI allows clone/bootstrap flows to fetch repository bundles from alternative locations, such as CDN-backed infrastructure, before contacting the main remote for the rest.

#### Why it matters

It is niche, but extremely valuable for:

- very large repositories
- geographically distributed teams
- bootstrap optimization
- mirrored distribution setups

---

## Modern Daily Workflows

### Trunk-based development

This is the most broadly useful default workflow.

#### Flow

```bash
git switch main
git pull --rebase
git switch -c feature/small-change

# work, commit in small steps

# attach cleanup to earlier commits
git commit --fixup=<sha>

# clean before push/review
git rebase -i --autosquash --update-refs main

git push -u origin HEAD
```

#### Why it works well

- encourages small branches
- keeps history clean
- reduces merge drift
- fits most hosted PR systems

---

### Stacked diffs / stacked PRs

This workflow breaks large features into smaller dependent branches.

#### Example structure

```bash
git switch main
git switch -c feat/base

# later
git switch -c feat/api-layer

# later
git switch -c feat/ui
```

Here:

- `feat/api-layer` is based on `feat/base`
- `feat/ui` is based on `feat/api-layer`

#### Why it matters

Instead of one giant PR, you get:

- smaller reviews
- faster feedback
- easier testing
- safer merges

#### Features that make this practical

- `git worktree`
- `git rebase --update-refs`
- `git rerere`
- `git range-diff`

#### When to use it

Use this for multi-layer features or large refactors that can be split into logically independent review steps.

---

### Release workflow

For releases, use **annotated tags**, preferably signed.

#### Example

```bash
git tag -s v1.4.0 -m "Release v1.4.0"
git verify-tag v1.4.0
```

#### Why it matters

Annotated tags carry metadata and are better suited to durable release markers than lightweight tags.

---

## Recommended Git Configuration

A strong power-user baseline:

```ini
[init]
    defaultBranch = main

[pull]
    rebase = true
    autoStash = true

[rebase]
    autoSquash = true
    updateRefs = true

[branch]
    autoSetupRebase = remote

[fetch]
    prune = true
    writeCommitGraph = true

[push]
    default = simple
    autoSetupRemote = true

[merge]
    conflictStyle = zdiff3

[rerere]
    enabled = true

[diff]
    colorMoved = zebra

[blame]
    ignoreRevsFile = .git-blame-ignore-revs
```

### Why these are good defaults

- `defaultBranch = main` keeps repo initialization modern.
- `pull.rebase = true` avoids unnecessary merge commits during pull.
- `autoStash = true` reduces friction when pulling with local changes.
- `autoSquash = true` makes fixup workflow seamless.
- `updateRefs = true` improves stacked/dependent branch rebasing.
- `fetch.prune = true` keeps stale remote-tracking branches cleaned up.
- `writeCommitGraph = true` helps history performance.
- `autoSetupRemote = true` reduces friction on first push.
- `zdiff3` improves conflict readability.
- `rerere` saves repeated conflict work.

### Large-repo extras

```ini
[feature]
    manyFiles = true

[core]
    fsmonitor = true
    untrackedCache = true

[checkout]
    workers = 0
```

Use these selectively, especially in large repositories.

---

## Power Aliases

Useful aliases for daily speed:

```ini
[alias]
    st = status -sb
    co = switch
    br = branch
    ci = commit
    last = log -1 --stat
    lg = log --graph --decorate --oneline --all
    unstage = restore --staged --
    discard = restore --
    amend = commit --amend
    fix = commit --fixup
    rbm = rebase --rebase-merges
    rbi = rebase -i
    wt = worktree
```

These are optional, but they reduce friction once you are comfortable with the commands.

---

## Best Practices

### 1. Keep commits small and meaningful

A good commit should answer:

- what changed
- why it changed
- whether it is independently reviewable

### 2. Prefer explicit intent

Use:

- `switch` instead of ambiguous `checkout`
- `restore` instead of overloaded `checkout`
- `revert` instead of rewriting public history

### 3. Use fixup commits while developing

Do not wait until the end for “cleanup”. Attach changes where they belong.

### 4. Turn conflict repetition into automation

Enable `rerere` early.

### 5. Use worktrees instead of stash ping-pong

If you regularly stash, switch, unstash, repeat, you probably want a worktree.

### 6. Optimize large repos on purpose

Do not treat slow Git as inevitable. Use:

- maintenance
- commit-graph
- sparse-checkout
- partial clone
- FSMonitor
- untracked cache

### 7. Keep shared history safe

Never casually force-push shared branches.

If you must rewrite public history, coordinate clearly and use:

```bash
git push --force-with-lease
```

Prefer `--force-with-lease` over raw `--force`.

---

## What to Stop Doing

Stop doing these unless you have a very specific reason:

- using `git checkout` for everything
- recloning repos for parallel tasks
- making giant “final cleanup” commits
- resolving the same conflicts repeatedly without `rerere`
- fully cloning huge repos when sparse/partial clone is enough
- relying only on manual `git gc`
- using `git reset --hard` casually without checking reflog safety
- creating massive PRs that mix unrelated changes

---

## Adoption Plan

If you want the highest payoff with the least effort, adopt these in order:

### Tier 1: immediate payoff

1. `git switch`
2. `git restore`
3. `git worktree`
4. `git commit --fixup`
5. `git rebase --autosquash`

### Tier 2: power-user level

6. `git rebase --update-refs`
7. `git rerere`
8. `git range-diff`
9. `merge.conflictStyle=zdiff3`
10. `git bisect`

### Tier 3: large repo / monorepo excellence

11. `git maintenance`
12. `fetch.writeCommitGraph=true`
13. `git sparse-checkout`
14. `git clone --filter=blob:none`
15. `core.fsmonitor`, `core.untrackedCache`, `checkout.workers`
16. Scalar

---

## Copy-Paste Command Recipes

### Start a new feature cleanly

```bash
git switch main
git pull --rebase
git switch -c feature/my-change
```

### Create a hotfix without disturbing your current work

```bash
git worktree add ../hotfix -b hotfix main
cd ../hotfix
```

### Make a fixup commit for an earlier commit

```bash
git commit --fixup=<sha>
git rebase -i --autosquash main
```

### Enable recurring conflict reuse

```bash
git config --global rerere.enabled true
```

### Improve conflict markers

```bash
git config --global merge.conflictStyle zdiff3
```

### Recover after a bad reset

```bash
git reflog
git switch -c rescue HEAD@{1}
```

### Find the commit that introduced a bug

```bash
git bisect start
git bisect bad
git bisect good <known-good-commit>
git bisect run ./test-regression.sh
```

### Optimize a large repo

```bash
git maintenance start
git config --global fetch.writeCommitGraph true
git config --global core.untrackedCache true
git config --global checkout.workers 0
```

### Clone a giant repo efficiently

```bash
git clone --filter=blob:none --sparse <repo>
cd <repo>
git sparse-checkout init --cone --sparse-index
git sparse-checkout set backend/ api/
```

### Safer force push

```bash
git push --force-with-lease
```

---

## Reference Links

Official and primary references:

- Git documentation home: https://git-scm.com/docs
- `git switch`: https://git-scm.com/docs/git-switch
- `git restore`: https://git-scm.com/docs/git-restore
- `git worktree`: https://git-scm.com/docs/git-worktree
- `git rebase`: https://git-scm.com/docs/git-rebase
- `git commit`: https://git-scm.com/docs/git-commit
- `git range-diff`: https://git-scm.com/docs/git-range-diff
- `git maintenance`: https://git-scm.com/docs/git-maintenance
- `git sparse-checkout`: https://git-scm.com/docs/git-sparse-checkout
- `git clone`: https://git-scm.com/docs/git-clone
- `git bisect`: https://git-scm.com/docs/git-bisect
- `git blame`: https://git-scm.com/docs/git-blame
- `git tag`: https://git-scm.com/docs/git-tag
- `git config`: https://git-scm.com/docs/git-config
- `git fsmonitor--daemon`: https://git-scm.com/docs/git-fsmonitor--daemon
- `commit-graph`: https://git-scm.com/docs/commit-graph
- `scalar`: https://git-scm.com/docs/scalar
- `bundle URI`: https://git-scm.com/docs/bundle-uri

Workflow/context references:

- Stacked diffs overview: https://graphite.com/guides/stacked-diffs

---

## Final Notes

If you only adopt a handful of things from this guide, make them these:

- `git worktree`
- `git switch`
- `git restore`
- fixup commits + autosquash
- `git rebase --update-refs`
- `git rerere`
- `git range-diff`
- `git maintenance`

Those features alone make Git feel dramatically more modern, faster, and less frustrating.
