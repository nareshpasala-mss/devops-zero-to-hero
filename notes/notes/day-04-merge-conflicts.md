# Day 4 — Merge Conflicts and Recovery

## Objective

Practice creating and resolving a merge conflict safely.

## Why merge conflicts happen

A merge conflict happens when two branches change the same line of a file differently, and Git cannot decide which version to keep.

## Commands practiced

```bash
git status
git branch
git log --oneline --graph -6
git diff
git merge <branch-name>
git add <file-name>
git commit -m "Resolve merge conflict"
git restore <file-name>
git merge --abort
```

## Merge conflict workflow

1. Git reports a conflict during a merge.
2. Run `git status` to find affected files.
3. Open the conflicted file.
4. Review the conflict markers:

   ```text
   <<<<<<< HEAD
   Current branch version
   =======
   Incoming branch version
   >>>>>>> other-branch
   ```

5. Decide the correct final content.
6. Remove all conflict-marker lines.
7. Save the file.
8. Stage the resolved file:

   ```bash
git add <file-name>
```

9. Complete the merge:

   ```bash
git commit -m "Resolve merge conflict"
```

## Recovery commands

### Inspect uncommitted edits

```bash
git diff
```

### Discard an uncommitted edit in one file

```bash
git restore <file-name>
```

### Cancel a merge that is currently in conflict

```bash
git merge --abort
```

## Safety rules

- Read the conflicting versions before choosing a final version.
- Never leave `<<<<<<<`, `=======`, or `>>>>>>>` markers in a file.
- Do not use `git push --force` as a normal conflict-resolution method.
- Use `git status` before and after resolving a conflict.

## Day 4 completion check

```bash
git status
git log --oneline --graph -5
```
