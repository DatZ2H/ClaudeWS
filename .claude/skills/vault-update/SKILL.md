---
name: vault-update
description: Cập nhật 3 file hệ thống khi thay đổi vault structure
---

# Cập nhật Vault System Files

Khi vault structure thay đổi (thêm folder, template, plugin...), cập nhật 3 file:

1. Đọc `../_System/CHANGELOG.md` hiện tại
2. Đọc `../_System/VAULT-INDEX.md` hiện tại
3. Đọc `../AI-CONTEXT.md` hiện tại
4. Dựa trên $ARGUMENTS (mô tả thay đổi), cập nhật:
   - **AI-CONTEXT.md**: Mục 2 (cấu trúc), mục 4 (schema) nếu cần
   - **VAULT-INDEX.md**: Bảng tương ứng (Projects, KB, Templates, Plugins)
   - **CHANGELOG.md**: Thêm entry mới theo format `## vX.X — YYYY-MM-DD | Tiêu đề`
5. Hiện diff cho user review trước khi lưu
