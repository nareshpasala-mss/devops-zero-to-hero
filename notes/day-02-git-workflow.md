# Day 2 — Git Daily Workflow

## What I learned

Git helps me track changes on my computer.

GitHub stores and shares my Git repository online.

## Daily workflow

1. Start from the latest `main` branch.
2. Create a branch for one task.
3. Make a focused change.
4. Check the changes.
5. Stage the intended files.
6. Commit with a clear message.
7. Push the branch to GitHub.
8. Create a Pull Request for review.

## Commands I practiced

```bash
git switch main
git pull origin main
git switch -c feature/git-practice
mkdir -p notes
code notes/day-02-git-workflow.md
git add notes/day-02-git-workflow.md
git status
git commit -m "Add Day 2 Git workflow notes"
git push -u origin feature/git-practice
git log --oneline -3
