# Day 3 — Pull Requests and Merging

## Objective

Learn how to create, review, merge, and clean up a GitHub Pull Request.

## Workflow completed

```text
feature branch → push to GitHub → Pull Request → review → merge into main → delete branch
```

## Commands performed

### Check repository status

```bash
git status
git branch -vv
git log --oneline --graph -5
```

### Switch branches

```bash
git switch main
git switch feature/git-practice
```

### Push a branch

```bash
git push -u origin feature/git-practice
```

After the first push, use:

```bash
git push
```

### Update local main after Pull Request merge

```bash
git switch main
git pull origin main
```

### Check the final repository state

```bash
git status
git branch
git log --oneline -3
```

## Pull Request steps completed

1. Opened the GitHub repository.
2. Created a Pull Request from `feature/git-practice` into `main`.
3. Confirmed the branch direction:

   ```text
   base: main ← compare: feature/git-practice
   ```

4. Reviewed the changed files.
5. Merged the Pull Request into `main`.
6. Deleted the completed remote feature branch.
7. Updated the local `main` branch on the MacBook.
8. Deleted the completed local feature branch.

## Important lessons

- A Pull Request is used to review changes before merging them into `main`.
- `main` should contain completed and reviewed work.
- Feature branches are temporary workspaces for focused changes.
- After merging a Pull Request, always run:

  ```bash
  git switch main
git pull origin main
  ```

- Do not use `git push --force` unless you fully understand the impact.

## Troubleshooting learned

### Error: remote branch not found

```text
fatal: couldn't find remote ref feature/git-practice
```

This can happen after a Pull Request is merged and its remote feature branch is deleted.

Solution: switch to `main` and pull the merged changes:

```bash
git switch main
git pull origin main
```

## Day 3 completion check

```bash
git status
git branch
```

Expected result:

```text
On branch main
nothing to commit, working tree clean
```
