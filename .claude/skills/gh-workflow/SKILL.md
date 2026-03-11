---
name: gh-workflow
description: GitHub workflow — branch, commit, PR
---

# GitHub Workflow

Thực hiện GitHub workflow theo $ARGUMENTS:

## Tạo branch mới
1. `git checkout -b <branch-name>` (format: feat/, fix/, docs/, chore/)
2. Làm việc trên branch

## Commit
1. `git add` các file thay đổi
2. `git commit` với conventional commit format
3. Message tiếng Anh, ngắn gọn

## Pull Request
1. `git push -u origin <branch>`
2. `gh pr create` với:
   - Title ngắn (< 70 ký tự)
   - Body có ## Summary và ## Test plan
3. Trả về PR URL cho user

## Review PR
1. `gh pr view <number>`
2. `gh pr diff <number>`
3. Tóm tắt thay đổi bằng tiếng Việt
