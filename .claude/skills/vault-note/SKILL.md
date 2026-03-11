---
name: vault-note
description: Tạo note mới trong PNX-Vault theo đúng conventions
---

# Tạo Obsidian Note

1. Xác định loại note cần tạo từ $ARGUMENTS (project, meeting, tech-spec, knowledge, daily, weekly)
2. Đọc quy tắc từ `../AI-CONTEXT.md` và `../_System/CONVENTIONS.md`
3. Tạo note với:
   - Frontmatter đúng schema (type, tags, các field bắt buộc)
   - Tên file đúng naming convention
   - Đặt trong đúng folder
4. Nếu thay đổi structure vault → cập nhật 3 file:
   - `../AI-CONTEXT.md`
   - `../_System/VAULT-INDEX.md`
   - `../_System/CHANGELOG.md`
5. Thông báo user kết quả
