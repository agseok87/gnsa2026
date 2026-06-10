# AGENTS.md

## Project overview

Single-file static HTML guide: `채용승인가이드 (1).html` — a Korean-language interactive walkthrough for the 2026 청년창업사관학교 16기 recruitment approval process. No build step, package manager, or backend.

## Cursor Cloud specific instructions

### Dependencies

None. The repository has no `package.json`, `requirements.txt`, Docker, or Makefile.

### Running the guide locally

Serve the repo root with any static HTTP server, then open the HTML file in a browser:

```bash
cd /workspace
python3 -m http.server 8765
```

Open in a browser (URL-encode the filename if needed):

`http://127.0.0.1:8765/%EC%B1%84%EC%9A%A9%EC%8A%B9%EC%9D%B8%EA%B0%80%EC%9D%B4%EB%93%9C%20%281%29.html`

You can also open `채용승인가이드 (1).html` directly via `file://`, but an HTTP server is preferred for consistent browser behavior.

### Verifying the app works

Core behavior is client-side step navigation via `goTo(n)` in the HTML file. Smoke test:

1. Page loads with title containing `과제참여인력 채용승인 가이드`
2. Sidebar items switch between 7 panels (steps 1–6 plus 유의사항)
3. Bottom `다음` / `이전` buttons navigate between steps

### Lint / test / build

Not applicable — there is no linter, test runner, or build pipeline in this repo.

### Optional external dependency

Google Fonts (Noto Sans KR) loads from `fonts.googleapis.com`. The page works offline with system font fallbacks.
