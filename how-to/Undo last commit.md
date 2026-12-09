# Undo last commit

## Problem
I committed too early and want my changes back.

## Solution
```bash
git reset --soft HEAD~1
```

## Why it works
It moves the branch back one commit and keeps the changes staged.
Best for commits I haven't pushed yet.

## Related
- [Git](../cheatsheets/terminal.md#-git-git)

#git