# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Workspace Overview

ClaudeWS là workspace làm việc với Claude Code, nằm trong PNX-Vault (Obsidian vault).
Owner: Đỗ Quốc Đạt — Leader Applications & Solutions Team, Phenikaa-X.
Chuyên môn: AMR/AGV system design, integration, deployment.

## Language

- Giao tiếp với user bằng tiếng Việt có dấu
- Chấp nhận thuật ngữ kỹ thuật tiếng Anh (giữ nguyên, không dịch)
- Code comments, commit messages, PR descriptions bằng tiếng Anh

## Obsidian Vault Context

Workspace nằm trong `PNX-Vault/ClaudeWS/`. Vault cha có cấu trúc:

- `Projects/` — Dự án (Samsung-SEVT-APM990, Samsung-SEHC-T800, Nichirin-AMR)
- `Knowledge-Base/` — Kiến thức kỹ thuật (AMR-AGV, Safety-Standards, PLC-Automation, Sensors-Navigation, Integration-Deployment)
- `Daily-Notes/` — Ghi chú hằng ngày
- `Weekly-Reviews/` — Review tuần
- `Resources/` — File đính kèm, datasheets
- `_System/` — Quản lý vault (CONVENTIONS.md, VAULT-INDEX.md, CHANGELOG.md)
- `AI-CONTEXT.md` — Bản đồ vault cho AI (root level)

Chi tiết quy tắc: xem @../AI-CONTEXT.md và @../_System/CONVENTIONS.md

## Vault Conventions (Tham khảo nhanh)

- Frontmatter bắt buộc với mọi note (trừ README, Index): `type` + `tags`
- Type values: project, meeting, tech-spec, knowledge, daily, weekly
- Đặt tên: folder tiếng Anh + `-` nối từ, note content dấu cách OK
- System files prefix `_`, templates prefix `TPL-`
- Dùng `[[wikilink]]` cho internal links, không dùng markdown links
- Khi thay đổi vault structure → cập nhật 3 file: AI-CONTEXT.md, VAULT-INDEX.md, CHANGELOG.md

## GitHub

- Account: DatZ2H
- Repos liên quan: AMR-T800 (private), guide-claude (public)
- Workflow: feature branch → PR → merge to main
- Commit format: conventional commits (feat:, fix:, docs:, chore:)

## Commands

```bash
# Git
git status
git log --oneline -10
gh pr create --title "title" --body "body"
gh pr list
gh issue list

# Thao tác vault cha (từ ClaudeWS)
cat "../AI-CONTEXT.md"
ls "../Projects/"
```
