# Testing Buddy

AI-powered E2E testing plugin for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). Gives your team an AI QA engineer that can test any web application (browser-based) and any REST API (curl-based), generate HTML reports, and file bugs.

## Install

```bash
claude plugin add --from github.com/AShchupliakWorworker/testing-buddy
```

## Skills (auto-triggered)

These skills activate automatically when you mention testing in conversation:

| Skill | Triggers on | What it does |
|-------|------------|--------------|
| **web-e2e-qa** | "test the UI", "QA the frontend", "browser testing", "check the staging site" | Navigates pages via Playwright MCP, tests 12 categories (navigation, auth, forms, data display, etc.), takes screenshots, generates HTML report |
| **api-e2e-qa** | "test the API", "QA the backend", "smoke test", "regression test" | Discovers endpoints, runs curl-based tests across 11 categories (health, auth, CRUD, validation, security, etc.), generates HTML report |

## Commands (explicit invocation)

```bash
# Browser-based E2E testing
/test-web https://staging.example.com
/test-web https://staging.example.com --tickets PROJ-123,PROJ-52
/test-web https://staging.example.com --repo ./my-app --suite smoke

# API-level E2E testing
/test-api https://api.example.com --token $TOKEN
/test-api https://api.example.com --token $TOKEN --tickets PROJ-301
/test-api https://api.example.com --token $TOKEN --repo ./backend
```

## What You Get

- **Structured test execution** across all major test categories
- **HTML reports** with pass/fail stats, screenshots, and reproduction steps
- **Bug triage** with de-duplication and severity classification
- **Issue tracker integration** — YouTrack, GitHub Issues, or Jira
- **Three-tier browser testing** — Playwright CLI, Playwright MCP, or Agent-Browser
- **Foundation mode** — compare against previous reports to track regressions

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- For browser testing: [Playwright MCP server](https://github.com/anthropics/claude-code/tree/main/packages/playwright-mcp) configured
- For API testing: `curl` (built-in on macOS/Linux)

## Reports

Reports are saved to `./qa-reports/` in your project directory:

```
./qa-reports/
├── my-app-e2e-report.html
└── screenshots/
    └── my-app-2026-02-16/
        ├── TC-NAV-01_home_initial-load.png
        └── ...
```

## License

MIT
