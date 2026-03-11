---
description: Quy tắc bảo mật cho mọi code
globs: ["**/*"]
---

# Security Rules

- Không hardcode secrets, API keys, hay credentials
- Không commit file .env
- Validate mọi external input tại system boundaries
- Dùng parameterized queries cho database operations
- Escape user input trong HTML output
