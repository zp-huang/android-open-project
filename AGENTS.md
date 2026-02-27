# AGENTS.md

## Cursor Cloud specific instructions

This is a **documentation-only repository** — a curated "awesome list" of Android open-source projects. It contains only Markdown files (in Chinese, Traditional Chinese, and English) and a LICENSE file. There is no source code, build system, package manager, automated tests, or runnable application.

### Repository structure

- `README.md` — Main content (Simplified Chinese)
- `English Version/README.md` — English translation
- `繁體中文版/README.md` — Traditional Chinese translation
- `LICENSE` — Apache 2.0

### Development workflow

- **Linting:** `markdownlint README.md "English Version/README.md" "繁體中文版/README.md"` (expects many warnings due to inline HTML and long lines — normal for awesome-list repos)
- **Rendering:** Use `grip` (Python) to render GitHub-flavored markdown: `grip --export README.md output.html`
- No build, test, or run commands exist — contributions are markdown edits only.
