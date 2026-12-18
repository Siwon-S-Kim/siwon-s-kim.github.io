---
title: 'Useful git commands with colon'
date: 2026-12-18
permalink: /posts/2026/12/git-log-with-colon/
tags:
  - Git
---

# `git push`

When you have branches `feature-a` and `feature-b` locally, and `dev-a` and `dev-b` on the remote, you can run:

```sh
git push origin feature-a:dev-a
```

or

```sh
git push origin feature-a:dev-a feature-b:dev-b
```

using the syntax:

```sh
git push <remote> <src>:<dst>
```

to push a local branch to a remote branch.

`git push` supports multiple arguments after the remote name, and it even has an interesting side effect.

## Create/Delete Branch

```sh
git push origin :dev-a
```

This "assigns" an empty source (`src`) to the target branch, which results in the deletion of the branch. You can use this instead of `git push -d origin dev-a`.

Similarly, you can run:

```sh
git push origin main:feature
```

to create a new branch on the remote.

# `git diff` & `git show`

For `diff` and `show`, the colon works as a revision–path coordinate.

```sh
# View a file from another branch without checking it out
git show main:src/app.py

# Compare a file across two completely different branches
git diff main:src/app.py feature:src/app.py

# Compare two DIFFERENT files across branches (impossible with space-separated paths)
git diff main:old_name.py feature:new_name.py
```

I found `diff` with a colon most useful, since `git diff main feature -- src/app.py`
only compares the same file across different branches. Previously, I had to use a Vim extension or an external command to compare renamed files or possible duplicate files.

# `git log -L`

Another example with multiple arguments:

```sh
git log -L 10,20:src/app.py -L 50,60:src/utils.py
```

Here, the `<start>,<end>:<file>` syntax shows the log of lines between `start` and `end` of the target file. This is useful for debugging or tracking where a mistake came from.

It seems this syntax is widely used, originating from Unix line-oriented tools like `ed`, `sed`, and `vi`. Along with line ranges, it supports relative offsets like `10,+5:<file>`.

# `git rev-parse`

I was not familiar with this command; I first saw it when I had to log the current commit hash using a Python `subprocess` (I recorded the current commit and the diff to ensure I knew the repository's state when an experiment was conducted).

When I looked this up online, I learned it acts as a "translator" for Git objects,
converting human-readable references into commit (or object) hashes.

As with `git show`, `<branch-name>:<file>` works, and `HEAD`, relative references (`HEAD~~`), and branch names can all be converted.

## A Leading Colon (Empty Branch Name)

Unlike `git push`, a leading colon indicates the staging area, which is called the **index**—the normal staging area where we put items with `git add`. There are further specifications using an extra colon:

- `:0:src/app.py` is equivalent to `:src/app.py`
- `:1:app.py`, `:2:app.py`, and `:3:app.py` represent temporary index stages during a merge conflict, where:
  - `1` = common ancestor
  - `2` = your branch
  - `3` = incoming branch

This behaves differently from branch deletion in `git push` because `git push` expects a **refspec**, whereas `git show` and `git rev-parse` expect a **revision**.

## Revision and Refspec

Gemini explains:

A revision points to what already exists in your Git history (a specific commit, tree, or file snapshot), while a refspec defines how to map and transfer branch or tag pointers between two repositories (local and remote).

### Side-by-Side Comparison

| Feature | Revision (`gitrevisions`) | Refspec |
| :--- | :--- | :--- |
| **Core Purpose** | Locate/read a specific object (commit, folder, or file) | Map/sync branches or tags between local and remote |
| **Where It Is Used** | `git show`, `git diff`, `git log`, `git checkout`, `git rev-parse` | `git push`, `git fetch`, and `.git/config` |
| **What It Resolves To** | A single object hash (SHA-1/SHA-256) | A source-to-destination rule (`<src>:<dst>`) |
| **Can Point to Files?** | Yes (e.g., `HEAD:app.py` points to a file blob) | No (only branches, tags, or other refs) |
| **Supports Wildcards (`*`)?** | No | Yes (e.g., `refs/heads/*:refs/remotes/origin/*`) |

1. **Revision:** *"Which exact snapshot or file do I want to look at?"*

Think of a revision as an address inside Git's database. Whenever you run a command to inspect, compare, or restore history, Git uses its revision parser to find one specific object:
- `HEAD~2`: Two commits before the current commit.
- `v1.0`: The commit pointed to by tag `v1.0`.
- `main:README.md`: The exact version of `README.md` inside the `main` commit.
- `:0:README.md`: The version of `README.md` currently sitting in your staging area.

2. **Refspec:** *"Which branch goes where during a network transfer?"*

Think of a refspec as a routing rule between two repositories. It always has a source side and a destination side (`[+]<src>:<dst>`):
- `git push origin main:feature`: Take local branch `main` (`<src>`) and update remote branch `feature` (`<dst>`).
- `git fetch origin main:local-copy`: Take remote branch `main` (`<src>`) and save it into local branch `local-copy` (`<dst>`).
- `git push origin :feature`: Map "nothing" (`<src>`) onto remote `feature` (`<dst>`), deleting it.

However, on the source side of a refspec, you can still use a revision as long as it resolves to a commit.
