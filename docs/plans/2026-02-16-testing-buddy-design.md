# Testing Buddy — Plugin Design

**Date**: 2026-02-16
**Author**: Andrii Shchupliak

## Overview

Claude Code plugin providing AI-powered E2E testing for any web application and API. Ships two skills (auto-triggered) and two commands (user-invoked).

## Scope

| Included | Excluded |
|----------|----------|
| web-e2e-qa skill (browser testing via Playwright MCP) | Performance/load testing |
| api-e2e-qa skill (API testing via curl) | Orca-specific test runner |
| /test-web command | Kind/Docker local testing |
| /test-api command | HTTP file testing |

## Plugin Structure

```
testing-buddy/
├── .claude-plugin/
│   └── plugin.json
├── README.md
├── LICENSE
├── skills/
│   ├── web-e2e-qa/
│   │   └── SKILL.md
│   └── api-e2e-qa/
│       └── SKILL.md
└── commands/
    ├── test-web.md
    └── test-api.md
```

## Generalization Changes

### Command Names
- `/air-cloud-e2e-qa` → `/test-web`
- `/nightly-e2e-qa` → `/test-api`

### Issue Tracker (Phase 6)
- Remove YouTrack-only hardcoding
- Provide examples for YouTrack, Jira (via MCP), and GitHub Issues (via `gh`)
- Keep "ask before filing" rule

### Report Output
- Default to `./qa-reports/` in project root
- Screenshots to `./qa-reports/screenshots/`

### Authentication
- Remove JBA SSO specifics
- Keep generic SSO/OAuth/token/API key patterns

### Source Discovery
- Remove Orca-specific file paths
- Keep generic route/controller/handler discovery patterns

## Distribution

- GitHub public repo
- Install via: `claude plugin add --from github.com/<org>/testing-buddy`
- Version: 1.0.0, MIT license
