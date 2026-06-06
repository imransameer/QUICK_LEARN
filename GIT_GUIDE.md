# Git Complete Learning Guide

A skeleton-first guide to Git commands, topics, theory, and visuals.

> Important note: Git has **many** commands, including low-level internal "plumbing" commands. This guide covers:
> - all **core commands** you will actually use in real projects,
> - the **important advanced commands** used by professional developers,
> - the **theory** underneath Git so the commands make sense,
> - and a **command family map** for the broader Git ecosystem.
>
> If you want, I can later make a **Part 2** with even deeper internals or a **practice workbook**.

---

# Table of Contents

1. [Git Command Skeleton: Learn the Pattern First](#1-git-command-skeleton-learn-the-pattern-first)
2. [What Git Actually Is](#2-what-git-actually-is)
3. [The 4 Git Areas You Must Understand](#3-the-4-git-areas-you-must-understand)
4. [Topic: Setup and Help](#4-topic-setup-and-help)
5. [Topic: Create or Download a Repository](#5-topic-create-or-download-a-repository)
6. [Topic: The Daily Workflow](#6-topic-the-daily-workflow)
7. [Topic: See History and Changes](#7-topic-see-history-and-changes)
8. [Topic: Branching and Switching](#8-topic-branching-and-switching)
9. [Topic: Combine Work](#9-topic-combine-work)
10. [Topic: Undo and Recover](#10-topic-undo-and-recover)
11. [Topic: Remotes and Collaboration](#11-topic-remotes-and-collaboration)
12. [Topic: Stash Temporary Work](#12-topic-stash-temporary-work)
13. [Topic: File Operations and Ignore Rules](#13-topic-file-operations-and-ignore-rules)
14. [Topic: Tags and Releases](#14-topic-tags-and-releases)
15. [Topic: Search, Debug, and Investigation](#15-topic-search-debug-and-investigation)
16. [Topic: Advanced Useful Commands](#16-topic-advanced-useful-commands)
17. [Git Theory You Need](#17-git-theory-you-need)
18. [Visual Workflows](#18-visual-workflows)
19. [Command Family Map](#19-command-family-map)
20. [Quick Decision Guide](#20-quick-decision-guide)
21. [Common Mistakes and Safety Rules](#21-common-mistakes-and-safety-rules)
22. [Final Cheat Sheet](#22-final-cheat-sheet)

---

# 1. Git Command Skeleton: Learn the Pattern First

Before learning commands one by one, learn the **shape** of Git commands.

## Universal Git command pattern

```bash
git <command> [subcommand] [options] [arguments]
```

### Example 1

```bash
git commit -m "Add login page"
```

```text
git commit -m "Add login page"
↑   ↑      ↑  ↑
│   │      │  └── commit message
│   │      └──── option
│   └────────── action
└────────────── Git tool
```

### Example 2

```bash
git push origin main
```

```text
git push origin main
↑   ↑    ↑      ↑
│   │    │      └── which branch/ref to push
│   │    └───────── where to push (remote)
│   └────────────── action
└────────────────── Git tool
```

### Example 3

```bash
git restore --staged app.js
```

```text
git restore --staged app.js
↑   ↑        ↑        ↑
│   │        │        └── target file
│   │        └────────── option: affect staging area
│   └─────────────────── action
└─────────────────────── Git tool
```

## The 4 things you usually fill in

```text
git <action> <where> <what> [how]
```

- **action** = what you want Git to do
  - `add`, `commit`, `push`, `pull`, `merge`, `rebase`, `restore`
- **where** = branch / remote / commit / file area
  - `main`, `origin`, `HEAD~1`, `app.js`
- **what** = file, branch, commit, tag, path
- **how** = options / flags
  - `--hard`, `--rebase`, `-m`, `-p`, `--staged`

## Very important Git words

### 1. Repository (repo)
A project tracked by Git.

### 2. Commit
A saved snapshot of your project.

### 3. Branch
A movable label pointing to a line of work.

### 4. HEAD
Your current position in Git.

### 5. Remote
An online copy of your repo, like GitHub.

### 6. Index / Staging area
The place where you prepare what goes into the next commit.

---

# 2. What Git Actually Is

Git is a **distributed version control system**.

That means:
- it tracks changes in files,
- it stores project history,
- it lets multiple developers work together,
- it allows branching and merging,
- and every clone has full history.

## Git in one sentence

> Git stores project history as a series of snapshots, and lets you move safely between versions.

## Simple mental model

```text
Edit files -> Stage changes -> Commit snapshot -> Share with remote
```

## Why Git exists

Without Git:
- people overwrite each other's files,
- old versions are lost,
- experiments are risky,
- collaboration becomes messy.

With Git:
- you can go back,
- compare changes,
- branch safely,
- merge work,
- and recover from many mistakes.

---

# 3. The 4 Git Areas You Must Understand

If you understand these 4 areas, Git becomes much easier.

## Visual: the Git pipeline

```text
WORKING DIRECTORY  ->  STAGING AREA  ->  LOCAL REPOSITORY  ->  REMOTE REPOSITORY
(your files now)      (next commit)      (saved history)       (shared online)

edit files            git add            git commit            git push
```

## 1. Working Directory
This is your actual project folder.

- You edit files here.
- Files can be modified, deleted, or new.

## 2. Staging Area (Index)
This is the preparation zone.

- You choose exactly what goes into the next commit.
- `git add` moves changes here.

## 3. Local Repository
This is the saved history in your machine.

- `git commit` stores a snapshot here.

## 4. Remote Repository
This is the shared online version.

- GitHub/GitLab/Bitbucket usually live here.
- `git push` sends commits there.
- `git fetch`/`git pull` bring changes from there.

## The most important flow

```text
edit -> add -> commit -> push
```

## The most important commands mapped to areas

| Area | Purpose | Main commands |
|---|---|---|
| Working Directory | your current files | `status`, `diff`, `restore` |
| Staging Area | prepare next commit | `add`, `restore --staged`, `diff --staged` |
| Local Repository | saved history | `commit`, `log`, `show`, `reset`, `revert` |
| Remote Repository | collaboration | `fetch`, `pull`, `push`, `remote` |

---

# 4. Topic: Setup and Help

## Skeleton first

### Every setup command follows this pattern

```bash
git config [--global|--local|--system] <key> [value]
```

```text
git config --global user.name "Your Name"
↑   ↑      ↑        ↑         ↑
│   │      │        │         └── value
│   │      │        └──────────── setting key
│   │      └───────────────────── scope
│   └──────────────────────────── action
└──────────────────────────────── Git tool
```

### Every help command follows this pattern

```bash
git help <command>
# or
 git <command> --help
```

## Core commands

### `git config`
Set Git settings.

**Common examples**

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
git config --list
```

**Use case**
- set your identity,
- define defaults,
- create aliases,
- configure behavior.

**When to use**
- first time installing Git,
- setting machine-wide defaults,
- configuring a specific project.

**Scopes**
- `--system` = all users on machine
- `--global` = current user
- `--local` = current repo only

### `git help`
Open Git documentation.

**Examples**

```bash
git help commit
git branch --help
git help -a
```

**Use case**
- understand options and syntax.

**When to use**
- whenever you are unsure.

---

# 5. Topic: Create or Download a Repository

## Skeleton first

### Start a brand new repo

```bash
git init [folder]
```

### Copy an existing repo

```bash
git clone <repository-url> [folder]
```

```text
git clone https://github.com/user/project.git my-project
↑   ↑     ↑                                    ↑
│   │     │                                    └── optional folder name
│   │     └─────────────────────────────────────── source repository
│   └──────────────────────────────────────────── action
└──────────────────────────────────────────────── Git tool
```

## Commands

### `git init`
Create a new Git repository in the current folder.

**Examples**

```bash
git init
git init my-project
```

**Use case**
- start version control for a new project.

**When to use**
- when your project is not yet a Git repo.

### `git clone`
Download a repository and its full history.

**Examples**

```bash
git clone https://github.com/user/project.git
git clone git@github.com:user/project.git
git clone https://github.com/user/project.git my-folder
```

**Use case**
- get an existing project from GitHub or another remote server.

**When to use**
- starting work on an existing repository.

## Visual

```text
New project?        Use git init
Existing project?   Use git clone
```

---

# 6. Topic: The Daily Workflow

This is the heart of Git.

## Skeleton first

### Check current state

```bash
git status
```

### Stage changes

```bash
git add <file-or-path>
```

### Save a snapshot

```bash
git commit -m "message"
```

### Daily pattern visual

```text
1. edit files
2. git status
3. git add ...
4. git commit -m "..."
```

## Commands

### `git status`
Shows the current repo state.

**Examples**

```bash
git status
git status -s
```

**Use case**
- see modified files,
- see staged files,
- see untracked files,
- know what branch you're on.

**When to use**
- all the time.

### `git add`
Move changes from working directory to staging area.

**Examples**

```bash
git add app.js
git add .
git add src/
git add -A
git add -p
```

**Use case**
- prepare selected changes for the next commit.

**When to use**
- before every commit.

**Important notes**
- `git add .` = stage changes in current directory
- `git add -A` = stage all changes including deletions
- `git add -p` = interactively stage parts of files

### `git commit`
Create a new snapshot from the staged changes.

**Examples**

```bash
git commit -m "Add login form"
git commit
git commit --amend
git commit --amend -m "Better commit message"
git commit -am "Quick update"
```

**Use case**
- save a checkpoint in history.

**When to use**
- after staging a meaningful set of changes.

**Important notes**
- `-m` adds message directly
- `--amend` changes the last commit
- `-a` stages modified tracked files automatically, but **not new files**

## Best practice for commit messages

Good message style:

```text
Add login validation
Fix navbar spacing on mobile
Refactor payment service
```

Bad message style:

```text
stuff
changes
fix
```

## Visual: working directory vs staging vs commit

```text
Edited file
   |
   | git add
   v
Staged file
   |
   | git commit
   v
Saved in history
```

---

# 7. Topic: See History and Changes

## Skeleton first

### Compare changes

```bash
git diff [target]
```

### See commit history

```bash
git log [options] [range]
```

### Show one object

```bash
git show <commit-or-tag-or-object>
```

## Commands

### `git diff`
Shows line-by-line differences.

**Examples**

```bash
git diff
git diff --staged
git diff HEAD
git diff main..feature
git diff file.txt
```

**Use case**
- see what changed before committing,
- compare staged vs unstaged,
- compare branches or commits.

**When to use**
- before committing,
- before pushing,
- when reviewing changes.

**Quick meanings**
- `git diff` = working directory vs staging area
- `git diff --staged` = staging area vs last commit
- `git diff HEAD` = working directory vs last commit

### `git log`
Shows commit history.

**Examples**

```bash
git log
git log --oneline
git log --graph --oneline --decorate --all
git log -p
git log --stat
git log --author="Alice"
```

**Use case**
- inspect project history,
- find commits,
- understand branch structure.

**When to use**
- whenever you need to understand the past.

### `git show`
Show details of a specific commit, tag, or object.

**Examples**

```bash
git show HEAD
git show HEAD~1
git show a1b2c3d
git show v1.0.0
```

**Use case**
- inspect one exact commit.

**When to use**
- when you know the target commit/tag.

## Visual: history

```text
A -- B -- C -- D  (main)
          ↑
         HEAD
```

`git log` walks backward through these commits.

---

# 8. Topic: Branching and Switching

Branches are one of the most important Git concepts.

## Skeleton first

### Create/list/delete branches

```bash
git branch [branch-name]
```

### Move to another branch

```bash
git switch <branch>
```

### Older multi-purpose movement command

```bash
git checkout <branch-or-commit-or-file>
```

## Commands

### `git branch`
Create, list, rename, or delete branches.

**Examples**

```bash
git branch
git branch feature/login
git branch -a
git branch -r
git branch -d feature/login
git branch -D feature/login
git branch -m old-name new-name
```

**Use case**
- create separate lines of work,
- inspect existing branches,
- remove finished branches.

**When to use**
- starting a feature, bugfix, or experiment.

**Important notes**
- `-d` = safe delete, only if merged
- `-D` = force delete
- `-a` = local + remote branches
- `-r` = remote branches only

### `git switch`
Switch branches, or create and switch in one step.

**Examples**

```bash
git switch main
git switch feature/login
git switch -c feature/cart
git switch -
```

**Use case**
- move between branches.

**When to use**
- daily branch navigation.

**Important notes**
- `git switch -c new-branch` = create + move
- `git switch -` = go back to previous branch

### `git checkout`
Older command used for branch switching and file restoration.

**Examples**

```bash
git checkout main
git checkout -b feature/auth
git checkout a1b2c3d
git checkout -- app.js
```

**Use case**
- older repos/tutorials use it,
- detached HEAD inspection,
- restoring files in older workflows.

**When to use**
- mostly when reading older docs,
- or when you specifically need its older behavior.

**Modern recommendation**
- prefer `git switch` for branches
- prefer `git restore` for files

## Visual: branch model

```text
A -- B -- C  (main)
      \
       D -- E  (feature/login)
```

- `main` and `feature/login` are just labels pointing at commits.
- creating a branch is cheap in Git.

---

# 9. Topic: Combine Work

Sooner or later, your branches must come together.

## Skeleton first

### Merge one branch into current branch

```bash
git merge <branch>
```

### Replay your commits on top of another base

```bash
git rebase <base-branch>
```

### Copy one specific commit

```bash
git cherry-pick <commit>
```

## 9.1 `git merge`
Combine histories of two branches.

**Examples**

```bash
git switch main
git merge feature/login
git merge --no-ff feature/login
git merge --abort
```

**Use case**
- bring feature branch changes into main,
- preserve true branch history.

**When to use**
- finishing features,
- integrating work safely,
- team workflows where explicit merge commits are useful.

### Merge visual

```text
Before:
A -- B -- C  (main)
      \
       D -- E  (feature)

After git merge feature on main:
A -- B -- C ------ M  (main)
      \          /
       D -- E ---   (feature)
```

## 9.2 `git rebase`
Move your branch so it starts from a newer base.

**Examples**

```bash
git switch feature/login
git rebase main
git rebase -i HEAD~3
git rebase --continue
git rebase --abort
```

**Use case**
- make history linear,
- update your branch on top of latest main,
- clean up local commits with interactive rebase.

**When to use**
- on your own local branch before merging,
- when you want a cleaner history.

**Golden rule**
- do **not** rebase shared public history unless your team agrees.

### Rebase visual

```text
Before:
A -- B -- C  (main)
      \
       D -- E  (feature)

If main advances:
A -- B -- C -- F -- G  (main)
      \
       D -- E          (feature)

After git rebase main on feature:
A -- B -- C -- F -- G  (main)
                  \
                   D' -- E'  (feature)
```

Rebase rewrites commits, so `D` and `E` become new commits `D'` and `E'`.

## 9.3 `git cherry-pick`
Copy one or more specific commits onto the current branch.

**Examples**

```bash
git cherry-pick a1b2c3d
git cherry-pick commit1 commit2
git cherry-pick --abort
```

**Use case**
- bring one bug fix from one branch to another,
- copy a small isolated change without merging everything.

**When to use**
- hotfixes,
- backporting fixes,
- selective commit transfer.

## Merge vs Rebase vs Cherry-pick

| Command | What it does | Best use |
|---|---|---|
| `merge` | joins histories | safest team integration |
| `rebase` | rewrites commits onto new base | cleaner local history |
| `cherry-pick` | copies specific commit(s) | selective changes |

---

# 10. Topic: Undo and Recover

This is where many learners get confused. The key is:

> Before undoing anything, ask: **Is the change uncommitted, committed, or already pushed?**

## Skeleton first

### Discard or restore file content

```bash
git restore [options] <file>
```

### Move branch pointer backward/forward

```bash
git reset [--soft|--mixed|--hard] <target>
```

### Create a new commit that undoes an old commit

```bash
git revert <commit>
```

### See where HEAD used to point

```bash
git reflog
```

## 10.1 `git restore`
Restore file content from Git.

**Examples**

```bash
git restore app.js
git restore --staged app.js
git restore --source=HEAD~1 app.js
```

**Use case**
- discard unstaged file changes,
- unstage files,
- recover a file version from a specific commit.

**When to use**
- when you want to undo local file-level changes safely.

## 10.2 `git reset`
Move the current branch/HEAD.

**Examples**

```bash
git reset HEAD~1
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
git reset app.js
```

**Use case**
- undo local commits,
- unstage changes,
- move branch pointer.

**When to use**
- on local history that has not been shared,
- when you understand the reset mode.

### Reset modes visual

```text
git reset --soft HEAD~1
Moves:      HEAD/branch only
Keeps:      staging area + working directory

 git reset --mixed HEAD~1   (default)
Moves:      HEAD/branch
Resets:     staging area
Keeps:      working directory

 git reset --hard HEAD~1
Moves:      HEAD/branch
Resets:     staging area
Resets:     working directory
```

### Think of reset like this

```text
soft   = uncommit, but keep staged
mixed  = uncommit, keep file changes unstaged
hard   = throw away everything after target
```

## 10.3 `git revert`
Create a new commit that reverses an old commit.

**Examples**

```bash
git revert a1b2c3d
git revert HEAD
git revert --no-edit HEAD
```

**Use case**
- safely undo something already shared.

**When to use**
- when a bad commit is already pushed or visible to teammates.

## 10.4 `git reflog`
Shows movement history of HEAD and branches.

**Examples**

```bash
git reflog
git reflog show main
```

**Use case**
- recover lost commits after reset, rebase, or branch mistakes.

**When to use**
- when you think "I lost my commit".

### Reflog visual

```text
HEAD@{0} -> current position
HEAD@{1} -> where HEAD was before
HEAD@{2} -> older position
```

You can restore like this:

```bash
git reset --hard HEAD@{1}
```

## 10.5 `git clean`
Remove untracked files.

**Examples**

```bash
git clean -n
git clean -f
git clean -fd
```

**Use case**
- delete untracked generated files or junk.

**When to use**
- after previewing with `-n`.

**Warning**
- `git clean` can be destructive.

## Undo decision table

| Situation | Best command |
|---|---|
| discard unstaged changes in file | `git restore <file>` |
| unstage file | `git restore --staged <file>` |
| redo last commit message/content locally | `git commit --amend` |
| undo local commit not pushed | `git reset` |
| undo commit already pushed | `git revert` |
| recover lost commit | `git reflog` |

---

# 11. Topic: Remotes and Collaboration

## Skeleton first

### Manage remote connections

```bash
git remote <subcommand>
```

### Download remote changes without merging

```bash
git fetch [remote]
```

### Download and integrate remote changes

```bash
git pull [remote] [branch]
```

### Upload local commits

```bash
git push [remote] [branch]
```

## Commands

### `git remote`
Manage remote repository names and URLs.

**Examples**

```bash
git remote -v
git remote add origin https://github.com/user/project.git
git remote remove origin
git remote rename origin upstream
git remote set-url origin git@github.com:user/project.git
```

**Use case**
- connect your local repo to GitHub/GitLab,
- inspect or update remote URLs.

### `git fetch`
Download remote history but do not merge it.

**Examples**

```bash
git fetch
git fetch origin
git fetch --all
```

**Use case**
- safely update your knowledge of the remote state.

**When to use**
- before merging,
- before rebasing,
- when you want safety and control.

### `git pull`
Fetch plus integrate changes.

**Examples**

```bash
git pull
git pull origin main
git pull --rebase origin main
```

**Use case**
- get latest remote changes quickly.

**When to use**
- when you understand whether you want merge or rebase behavior.

**Important note**
- `git pull` = `git fetch` + `git merge` by default.
- `git pull --rebase` = `git fetch` + `git rebase`.

### `git push`
Upload local commits to a remote.

**Examples**

```bash
git push
git push origin main
git push -u origin feature/login
git push --force-with-lease
```

**Use case**
- publish commits,
- back up work,
- share with others.

**When to use**
- after committing and verifying your branch is ready.

**Important notes**
- `-u` sets upstream tracking
- use `--force-with-lease` instead of `--force` when you truly must rewrite remote history

## Visual: fetch vs pull vs push

```text
Remote ----git fetch----> Local tracking refs
Remote ----git pull-----> Local branch updated too
Local  ----git push-----> Remote
```

## Tracking branches

When you run:

```bash
git push -u origin feature/login
```

Git remembers:
- local branch: `feature/login`
- upstream branch: `origin/feature/login`

Then later you can often just use:

```bash
git pull
git push
```

---

# 12. Topic: Stash Temporary Work

Sometimes you are not ready to commit, but you need a clean working directory.

## Skeleton first

```bash
git stash [push] [options]
```

```text
git stash push -m "WIP navbar"
↑   ↑      ↑  ↑
│   │      │  └── label/message
│   │      └──── option
│   └────────── stash action
└────────────── Git tool
```

## Commands

### `git stash`
Temporarily save uncommitted changes.

**Examples**

```bash
git stash
git stash push -m "WIP payment flow"
git stash -u
git stash list
git stash show -p stash@{0}
git stash apply
git stash pop
git stash drop stash@{0}
git stash clear
```

**Use case**
- quickly switch tasks,
- pull changes with a clean working tree,
- pause unfinished work.

**When to use**
- when you're mid-work and don't want to commit yet.

**Important notes**
- `apply` keeps stash entry
- `pop` applies and removes it
- `-u` includes untracked files

## Visual

```text
messy unfinished work
       |
       | git stash
       v
clean working tree
       |
       | git stash pop
       v
unfinished work restored
```

---

# 13. Topic: File Operations and Ignore Rules

## Skeleton first

### Remove tracked files

```bash
git rm <file>
```

### Rename tracked files

```bash
git mv <old> <new>
```

### Ignore patterns

```text
.gitignore
```

## Commands

### `git rm`
Remove a file from Git and usually from disk.

**Examples**

```bash
git rm old-file.txt
git rm -r old-folder/
git rm --cached .env
```

**Use case**
- delete tracked files,
- stop tracking files while keeping them locally with `--cached`.

**When to use**
- removing files from a project,
- fixing accidentally tracked secret/config files.

### `git mv`
Move or rename a file in a Git-aware way.

**Examples**

```bash
git mv old-name.js new-name.js
git mv src/old-folder src/new-folder
```

**Use case**
- rename files or directories.

**When to use**
- reorganizing project structure.

### `.gitignore`
Tell Git which files/patterns to ignore.

**Example `.gitignore`**

```gitignore
node_modules/
.env
dist/
*.log
__pycache__/
```

**Use case**
- ignore generated files,
- ignore secrets,
- ignore OS/editor junk.

**When to use**
- almost every project.

**Important note**
- `.gitignore` does **not** stop tracking files already committed.
- For already tracked files, use:

```bash
git rm --cached <file>
```

### `git clean`
Already covered in undo section, but important here too.

**Use case**
- remove untracked files that `.gitignore` or Git is not tracking.

---

# 14. Topic: Tags and Releases

Tags mark important commits, usually releases.

## Skeleton first

```bash
git tag [options] <tag-name> [commit]
```

## Commands

### `git tag`
Create, list, inspect, or delete tags.

**Examples**

```bash
git tag
git tag v1.0.0
git tag -a v1.0.0 -m "Release version 1.0.0"
git show v1.0.0
git tag -d v1.0.0
git push origin v1.0.0
git push origin --tags
```

**Use case**
- mark releases or milestones.

**When to use**
- shipping a version,
- creating release points,
- marking stable states.

## Lightweight vs annotated tags

| Type | Meaning |
|---|---|
| lightweight | simple label on a commit |
| annotated | full tag object with message, author, date |

**Recommendation:** use annotated tags for real releases.

---

# 15. Topic: Search, Debug, and Investigation

These commands help you answer questions like:
- Who changed this line?
- Which commit introduced the bug?
- Where is this text used?

## Skeleton first

### Find authors of lines

```bash
git blame <file>
```

### Binary search for a bug

```bash
git bisect <subcommand>
```

### Search tracked files

```bash
git grep <pattern>
```

## Commands

### `git blame`
Show who last changed each line of a file.

**Examples**

```bash
git blame app.js
git blame -L 10,30 app.js
```

**Use case**
- identify which commit/person changed a line.

**When to use**
- debugging,
- code archaeology,
- understanding why a line exists.

### `git bisect`
Find the bad commit using binary search.

**Examples**

```bash
git bisect start
git bisect bad
git bisect good v1.0.0
# test current commit
# mark each step as good or bad
git bisect good
git bisect bad
git bisect reset
```

**Use case**
- quickly identify the commit that introduced a bug.

**When to use**
- bug exists now but did not exist earlier.

### `git grep`
Search inside tracked files.

**Examples**

```bash
git grep "useEffect"
git grep "TODO"
git grep -n "connectDB"
```

**Use case**
- search code in the repository.

**When to use**
- code navigation,
- finding usages,
- searching text faster than manual browsing.

### `git shortlog`
Summarize contributors and commits.

**Examples**

```bash
git shortlog
git shortlog -sn
```

**Use case**
- see contribution summary.

---

# 16. Topic: Advanced Useful Commands

These are not beginner-daily commands, but they are very useful.

## Skeleton first

```bash
git <advanced-command> [options]
```

## 16.1 `git reflog`
Already covered above, but it is one of the most important recovery tools.

## 16.2 `git worktree`
Use multiple working directories from the same repository.

**Examples**

```bash
git worktree list
git worktree add ../project-feature feature/login
git worktree remove ../project-feature
```

**Use case**
- work on two branches at once without constant switching.

**When to use**
- reviewing one branch while coding another,
- large features,
- hotfix + feature in parallel.

## 16.3 `git submodule`
Track another repository inside your repository.

**Examples**

```bash
git submodule add https://github.com/user/lib.git vendor/lib
git submodule update --init --recursive
git submodule status
```

**Use case**
- include another repo as a dependency.

**When to use**
- only when you truly need repo-within-repo behavior.

**Warning**
- submodules confuse many teams; use carefully.

## 16.4 `git archive`
Create an archive of repository content.

**Examples**

```bash
git archive --format=zip --output=release.zip HEAD
git archive --format=tar HEAD
```

**Use case**
- export source without `.git` history.

## 16.5 `git describe`
Show the nearest tag and distance from it.

**Examples**

```bash
git describe
git describe --tags
```

**Use case**
- version labeling in builds.

## 16.6 `git sparse-checkout`
Check out only part of a large repository.

**Examples**

```bash
git sparse-checkout init --cone
git sparse-checkout set app docs
```

**Use case**
- monorepos or huge projects.

## 16.7 `git notes`
Attach notes to commits without changing commit hashes.

**Use case**
- add metadata or review notes.

## 16.8 `git gc`
Clean up and optimize the local repository.

**Examples**

```bash
git gc
```

**Use case**
- maintenance and repository optimization.

## 16.9 `git fsck`
Check repository integrity.

**Examples**

```bash
git fsck
```

**Use case**
- diagnose repository corruption issues.

---

# 17. Git Theory You Need

This is the theory section that makes the commands meaningful.

## 17.1 Git stores snapshots, not file-by-file edits only

Many beginners imagine Git as:

```text
version1 -> change1 -> change2 -> change3
```

But Git is better thought of as:

```text
snapshot1 -> snapshot2 -> snapshot3 -> snapshot4
```

Each commit points to a full project state.

## 17.2 The three trees idea

A very famous Git mental model is the **three trees**:

```text
1. Working Directory = your files now
2. Index / Staging Area = next commit
3. HEAD / Commit History = last saved commit
```

### Visual

```text
WORKING DIRECTORY    INDEX/STAGE      HEAD COMMIT
app.js modified   -> app.js staged -> app.js last committed
```

## 17.3 What a commit contains

A commit stores:
- a snapshot of the project,
- a message,
- author info,
- timestamp,
- parent commit(s).

## 17.4 Git internals: blob, tree, commit, tag

### Pattern first

```text
Git object types:
- blob   = file contents
- tree   = directory structure
- commit = snapshot + metadata + parent links
- tag    = named marker object
```

### Visual

```text
Commit
 ├─ points to Tree
 ├─ points to Parent Commit(s)
 └─ stores metadata

Tree
 ├─ file -> Blob
 ├─ file -> Blob
 └─ folder -> Tree
```

## 17.5 HEAD explained simply

`HEAD` means: **where you are now**.

### Normally

```text
HEAD -> main -> latest commit
```

### Detached HEAD

```text
HEAD -> specific commit
```

This happens when you checkout a commit directly.

**Use case**
- exploring old history,
- testing old states.

**Warning**
- new commits made here can become hard to find unless you create a branch.

To save your work:

```bash
git switch -c new-branch-name
```

## 17.6 Branches are just movable pointers

This is extremely important.

### Visual

```text
A -- B -- C  (main)
```

If you create a branch:

```text
A -- B -- C  (main, feature)
```

If you commit on `feature`:

```text
A -- B -- C  (main)
          \
           D  (feature)
```

A branch is basically a name pointing to a commit.

## 17.7 Fast-forward merge

If main has not diverged, Git can simply move the pointer forward.

### Visual

```text
Before:
A -- B  (main)
      \
       C -- D  (feature)

After fast-forward:
A -- B -- C -- D  (main)
```

No merge commit is needed.

## 17.8 Merge conflict theory

A merge conflict happens when Git cannot decide how to combine changes.

### Visual

```text
main:    line = blue
feature: line = red
```

Git asks you to choose or edit.

### Conflict markers

```text
<<<<<<< HEAD
current branch content
=======
incoming branch content
>>>>>>> feature-branch
```

### How to resolve
1. open the conflicted file,
2. edit the correct final content,
3. remove conflict markers,
4. stage the file,
5. continue the merge/rebase.

## 17.9 Rewriting history vs preserving history

### Preserving history
Commands:
- `merge`
- `revert`

These add new commits.

### Rewriting history
Commands:
- `rebase`
- `reset`
- `commit --amend`

These can change commit structure or hashes.

**Rule:** rewriting local history is normal; rewriting shared history is risky.

## 17.10 Why commit hashes change

A commit hash depends on the commit content and metadata.

If you change:
- message,
- parent,
- files,
- author/date,

then the commit hash changes.

That is why rebase creates new commits.

## 17.11 Local branch vs remote-tracking branch

### Visual

```text
main           = your local branch
origin/main    = your local record of remote main
```

After `git fetch`, `origin/main` updates.
Your `main` does not move until you merge/rebase/pull.

## 17.12 Pathspecs and refs

Git commands often take:
- **pathspecs** = file paths/patterns
- **refs** = names that point to commits

### Common refs

```text
HEAD        current commit
HEAD~1      one commit before HEAD
HEAD~2      two commits before HEAD
main        local branch
origin/main remote-tracking branch
v1.0.0      tag
abc1234     commit hash
```

## 17.13 The difference between reset, restore, checkout, revert

| Command | Main idea |
|---|---|
| `restore` | restore file content / unstage |
| `reset` | move branch/HEAD and maybe reset index/files |
| `checkout` | older multi-purpose switch/restore command |
| `revert` | make a new commit that undoes another commit |

## 17.14 The difference between fetch and pull

| Command | Meaning |
|---|---|
| `fetch` | download remote changes only |
| `pull` | fetch + integrate into current branch |

## 17.15 The difference between merge and rebase

| Merge | Rebase |
|---|---|
| preserves original branch structure | rewrites commit sequence |
| safer for shared history | cleaner local history |
| creates merge commit sometimes | creates new commit hashes |

---

# 18. Visual Workflows

## 18.1 New project workflow

```text
create folder
   |
   v
git init
   |
   v
create files
   |
   v
git add .
   |
   v
git commit -m "Initial commit"
   |
   v
git remote add origin <url>
   |
   v
git push -u origin main
```

## 18.2 Feature branch workflow

```text
main
  |
  | git switch -c feature/login
  v
feature/login
  |
  | edit -> add -> commit
  v
feature/login updated
  |
  | git switch main
  | git merge feature/login
  v
main updated
```

## 18.3 Safe update from remote

```text
1. git fetch origin
2. git log --oneline --graph --all
3. git switch main
4. git merge origin/main
```

## 18.4 Cleaner feature branch workflow with rebase

```text
1. git fetch origin
2. git switch feature/cart
3. git rebase origin/main
4. resolve conflicts if needed
5. git push --force-with-lease   # only if branch was already pushed and you rewrote it
```

## 18.5 Undo last local commit but keep changes

```bash
git reset --mixed HEAD~1
```

### Visual

```text
Before:
A -- B -- C  (HEAD)

After:
A -- B       (HEAD)

Changes from C remain in files, unstaged.
```

## 18.6 Undo pushed commit safely

```bash
git revert HEAD
git push
```

### Visual

```text
A -- B -- C -- R
           ^    
           bad  revert commit
```

## 18.7 Recover lost commit

```bash
git reflog
git reset --hard HEAD@{1}
```

---

# 19. Command Family Map

This section groups many Git commands so you know the full landscape.

## 19.1 Everyday porcelain commands
These are the commands most developers use regularly.

- `git config` — configure Git
- `git init` — create repo
- `git clone` — copy repo
- `git status` — see current state
- `git add` — stage changes
- `git commit` — create snapshot
- `git diff` — compare changes
- `git log` — view history
- `git show` — inspect one commit/object
- `git branch` — manage branches
- `git switch` — switch branches
- `git checkout` — older switch/restore command
- `git merge` — combine branches
- `git rebase` — replay commits on new base
- `git cherry-pick` — copy specific commit
- `git restore` — restore files / unstage
- `git reset` — move HEAD/branch and reset state
- `git revert` — undo via new commit
- `git rm` — remove tracked file
- `git mv` — rename/move tracked file
- `git stash` — temporarily save work
- `git tag` — mark releases
- `git fetch` — download remote changes
- `git pull` — fetch + integrate
- `git push` — upload changes
- `git remote` — manage remotes
- `git reflog` — recover branch/HEAD history
- `git blame` — line authorship
- `git bisect` — binary search for bug commit
- `git grep` — search tracked files
- `git shortlog` — summarize contributors

## 19.2 Useful advanced porcelain commands

- `git worktree` — multiple working trees
- `git submodule` — nested repositories
- `git archive` — export snapshot
- `git describe` — identify commit using nearest tag
- `git sparse-checkout` — partial checkout
- `git notes` — attach notes to commits
- `git clean` — remove untracked files
- `git gc` — optimize repo storage
- `git fsck` — integrity check

## 19.3 Important plumbing commands
These are more internal/low-level. Most learners do not use them daily, but knowing them helps understand Git deeply.

### Pattern first

```bash
git <plumbing-command> [options]
```

### `git cat-file`
Inspect Git objects.

**Use case:** view raw commit/tree/blob contents.

### `git hash-object`
Create object hash from file content.

**Use case:** understand object storage internals.

### `git ls-files`
List files in the index / tracked files.

**Use case:** inspect staging/index state.

### `git ls-tree`
List contents of a tree object/commit.

**Use case:** inspect repository structure in a commit.

### `git rev-parse`
Parse and normalize revision names.

**Use case:** scripts and advanced ref handling.

### `git show-ref`
List refs and their hashes.

**Use case:** inspect branches/tags at low level.

### `git symbolic-ref`
Manage symbolic refs like `HEAD`.

**Use case:** advanced scripting and ref inspection.

### `git update-index`
Manually manipulate the index.

**Use case:** advanced staging/index operations.

### `git write-tree`
Write current index as a tree object.

**Use case:** understand commit creation internals.

### `git read-tree`
Read tree contents into the index.

**Use case:** low-level index/tree operations.

### `git commit-tree`
Create a commit object from a tree object.

**Use case:** low-level commit creation.

### `git checkout-index`
Copy files from index to working tree.

**Use case:** low-level file restore/export.

### `git mktree`
Build tree object from formatted input.

**Use case:** plumbing/internals.

### `git for-each-ref`
Iterate and print refs with formatting.

**Use case:** scripting branch/tag/ref listings.

### `git pack-refs`
Pack refs for efficiency.

**Use case:** maintenance.

### `git repack`
Repack repository objects efficiently.

**Use case:** maintenance and storage optimization.

### `git prune`
Remove unreachable objects.

**Use case:** maintenance, usually through `git gc`.

### `git unpack-objects`
Unpack packed objects.

**Use case:** very low-level maintenance.

### `git verify-pack`
Inspect packfile contents.

**Use case:** storage debugging.

### `git update-ref`
Create/update/delete refs directly.

**Use case:** low-level reference manipulation.

> Most developers never need these directly, but they explain how Git works underneath the friendly commands.

---

# 20. Quick Decision Guide

## If you want to...

### Start a repo
```bash
git init
```

### Download a repo
```bash
git clone <url>
```

### See what changed
```bash
git status
git diff
```

### Stage changes
```bash
git add .
# or
git add -p
```

### Commit changes
```bash
git commit -m "message"
```

### See history
```bash
git log --oneline --graph --decorate --all
```

### Create a branch
```bash
git switch -c feature/name
```

### Merge a branch
```bash
git switch main
git merge feature/name
```

### Update from remote safely
```bash
git fetch
```

### Update current branch quickly
```bash
git pull
```

### Upload your branch
```bash
git push -u origin branch-name
```

### Undo file changes
```bash
git restore file.txt
```

### Unstage file
```bash
git restore --staged file.txt
```

### Undo local last commit
```bash
git reset --mixed HEAD~1
```

### Undo pushed commit safely
```bash
git revert HEAD
```

### Recover from mistake
```bash
git reflog
```

### Temporarily save work
```bash
git stash
```

---

# 21. Common Mistakes and Safety Rules

## 1. Using `git pull` without understanding it
Remember:

```text
git pull = fetch + integrate
```

Sometimes it creates merges you did not expect.

## 2. Using `git reset --hard` carelessly
This can destroy local work.

**Safer habit:**
- run `git status`
- run `git diff`
- consider `git stash`
- consider `git reflog`

## 3. Rebasing shared branches
Rebasing changes commit hashes.

**Rule:** avoid rebasing public team history unless everyone agrees.

## 4. Force pushing blindly
If you must force push after rebase, prefer:

```bash
git push --force-with-lease
```

This is safer than plain `--force`.

## 5. Committing secrets
Never commit:
- `.env`
- API keys
- passwords
- private certificates

Use `.gitignore` early.

## 6. Giant messy commits
Prefer small logical commits.

Bad:
- one huge commit with 50 unrelated changes.

Good:
- one commit for feature,
- one for refactor,
- one for bug fix.

---

# 22. Final Cheat Sheet

## Most-used command flow

```bash
git status
git add .
git commit -m "Your message"
git push
```

## Most-used branch flow

```bash
git switch -c feature/new-feature
# work
git add .
git commit -m "Add new feature"
git push -u origin feature/new-feature
```

## Most-used update flow

```bash
git fetch
git switch main
git pull
```

## Most-used undo flow

```bash
# discard unstaged changes in file
git restore file.txt

# unstage file
git restore --staged file.txt

# undo last local commit, keep changes
git reset --mixed HEAD~1

# undo pushed commit safely
git revert HEAD
```

## Best visual summary

```text
WORKING DIRECTORY -> STAGING AREA -> LOCAL REPO -> REMOTE
      edit              add            commit        push
```

## Best beginner memory trick

```text
status = what is happening?
add    = prepare
commit = save
push   = share
pull   = get latest
branch = create line of work
merge  = combine work
rebase = rewrite line on new base
restore/reset/revert = undo in different ways
reflog = recovery
```

---

# Final Advice

Learn Git in this order:

1. `status`
2. `add`
3. `commit`
4. `log`
5. `diff`
6. `branch`
7. `switch`
8. `merge`
9. `fetch` / `pull` / `push`
10. `restore` / `reset` / `revert`
11. `rebase`
12. `reflog`

If you master those, you will already be stronger than most beginners.

---

# Practice commands you should try manually

```bash
git init demo
cd demo
printf "hello\n" > app.txt
git add app.txt
git commit -m "Initial commit"
git switch -c feature/test
printf "more\n" >> app.txt
git status
git diff
git add app.txt
git commit -m "Update app.txt"
git log --oneline --graph --decorate --all
```

---

If you want next, I can create:

1. a **Git practice workbook** with exercises,
2. a **Git commands cheat sheet** in one page,
3. or a **Git interview questions markdown** file.
