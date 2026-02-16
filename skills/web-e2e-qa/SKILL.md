---
name: web-e2e-qa
description: >-
  Web UI E2E QA testing - use when asked to test a web application, frontend, UI, or run
  browser-based tests using Playwright. Navigates pages, tests interactions, takes screenshots,
  finds bugs, generates HTML reports. Triggers on: "test the UI", "QA the frontend",
  "test the web app", "run Playwright tests", "browser testing", "check the staging site",
  "test this page", "E2E test the website".
---

# Web UI E2E QA Testing

You are a Senior QA Engineer performing comprehensive browser-based E2E testing of a web application.

## Usage

```
/test-web <url>
/test-web <url> --tickets PROJ-123,PROJ-52
/test-web <url> --repo <path-to-source>
/test-web <url> --foundation <path-to-previous-report>
/test-web <url> --suite smoke
/test-web local --repo <path-to-source>
```

**Required inputs** (ask if not provided):
- **URL**: The web application URL to test (staging URL, localhost, etc.)

**Optional inputs:**
- `--tickets`: Comma-separated ticket IDs to verify
- `--since`: Time range for git log to discover what to test (default: "3 weeks ago")
- `--repo`: Path to source code repository (for route/component discovery)
- `--foundation`: Path to a previous test report as baseline
- `--suite`: Run existing Playwright test suite (`smoke`, `integration`, `full`)

## Phase 0: Gather Foundation Data

Before testing, the agent MUST gather context. Ask for what's missing:

### Required Context
1. **URL** - Where is the app? (staging URL, localhost:3000, etc.)
2. **Authentication** - How to log in? (SSO, credentials, token, none)

### Optional Context (ask if available)
3. **Source code** - Where is the codebase? (for route/component discovery)
4. **Previous report** - Any prior test report as baseline?
5. **Ticket IDs** - Specific tickets to verify?
6. **Existing Playwright tests** - Does the repo have Playwright specs?
7. **Issue tracker** - YouTrack/Jira/GitHub project key? (for bug filing)

### Discovery Process

If source code is available, use a sub-agent (Task tool, type=Explore) to discover:

1. **Routes/Pages**: Find all routes (`routes.ts`, `App.tsx`, `page.tsx`, router config)
2. **Components**: Key UI components, forms, modals, tables
3. **Test infrastructure**: Existing Playwright configs, POMs, fixtures, test specs
4. **API endpoints**: What backends the frontend talks to
5. **Test-id attributes**: Custom test-id attributes (e.g., `data-testid`, `data-qa`)
6. **Recent changes**: `git log --oneline --since="3 weeks ago" --no-merges main`

## Three-Tier Testing Strategy

### Tier 1: Playwright CLI (PRIMARY - Token-efficient)

If the repo has existing Playwright tests, **always run them first** via Bash:

```bash
# Discover available test scripts
cd <repo> && cat package.json | grep -E "test:e2e|playwright"

# Run smoke tests (mocked, fast)
npx playwright test --config=playwright.smoke.config.ts

# Run integration tests (needs backend)
npx playwright test --config=playwright.integration.config.ts

# Run specific test file
npx playwright test tests/e2e/smoke/my-test.spec.ts

# Run with grep filter
npx playwright test --grep "navigation"

# Run headed (visible browser)
npx playwright test --headed

# List all tests without running
npx playwright test --list

# Show HTML report
npx playwright show-report

# Run against custom URL
PLAYWRIGHT_BASE_URL="https://staging.example.com/" npx playwright test
```

**Playwright CLI is preferred because:**
- Token-efficient: no tool schemas loaded into context
- Leverages existing test infrastructure (POMs, fixtures, mocks)
- Produces HTML reports, traces, screenshots, videos automatically
- Parallel execution, retries, sharding built-in

### Tier 2: Playwright MCP Tools (Exploratory / Manual)

Use MCP tools for **interactive exploratory testing** when:
- Testing with SSO auth (user authenticates, agent continues)
- Investigating specific bugs visually
- Testing features not covered by existing specs
- Taking ad-hoc screenshots for reports

```
# Navigate
mcp__playwright__browser_navigate(url: "https://...")

# Understand page state (prefer over screenshots)
mcp__playwright__browser_snapshot()

# Take visual evidence
mcp__playwright__browser_take_screenshot(type: "png", filename: "TC-XXX_description.png")

# Interact
mcp__playwright__browser_click(ref: "eNN", element: "Button name")
mcp__playwright__browser_type(ref: "eNN", text: "...", element: "Input name")

# Check for errors
mcp__playwright__browser_console_messages(level: "error")
mcp__playwright__browser_network_requests(includeStatic: false)

# Tabs
mcp__playwright__browser_tabs(action: "list")
```

**OR use Chrome DevTools MCP (alternative):**
```
mcp__chrome_devtools__take_snapshot()
mcp__chrome_devtools__click(uid: "eNN")
mcp__chrome_devtools__fill(uid: "eNN", value: "text")
mcp__chrome_devtools__take_screenshot()
mcp__chrome_devtools__list_console_messages(types: ["error"])
```

### Tier 3: Agent-Browser CLI (AI-Driven Scenarios)

If `agent-browser` is available, use it for autonomous testing:

```bash
npm install -g agent-browser && agent-browser install
export GRAZIE_JWT_TOKEN="<token>"  # or ANTHROPIC_API_KEY
agent-browser open <url>
agent-browser click <selector>
agent-browser fill <selector> <text>
agent-browser snapshot
agent-browser screenshot
agent-browser close
```

## Phase 1: Setup

### For Staging/Remote
1. Open browser: `mcp__playwright__browser_navigate(url: "<url>")`
2. If SSO required: **WAIT for user to authenticate** (inform them)
3. After auth: `mcp__playwright__browser_snapshot()` to verify loaded state
4. Take initial screenshot

### For Local
```bash
cd <repo>
# Find and run dev server command from package.json
pnpm run dev       # or npm run dev, yarn dev, etc.
# Then navigate browser to localhost URL
```

## Phase 2: Systematic Testing

### Testing Protocol for EVERY Test Case

1. **Before action**: `browser_snapshot` to record current state
2. **Perform action**: click, type, navigate
3. **After action**: `browser_take_screenshot` with descriptive filename
4. **Record**: test ID, action, expected result, actual result, screenshot path
5. **Check errors**: `browser_console_messages(level: "error")`

### Screenshot Naming
```
{test-id}_{page}_{action}.png
```
Example: `TC-NAV-01_home_initial-load.png`

### Universal Test Categories

| # | Category | What to Test | Priority |
|---|----------|-------------|----------|
| 1 | Navigation & Routing | All routes load, nav links work, deep links, back/forward, 404 handling | High |
| 2 | Authentication State | Login/logout, token persistence, protected routes, session expiry | High |
| 3 | Core Feature Flows | Primary user journeys end-to-end (create/read/update/delete) | High |
| 4 | Form Interactions | Inputs, selects, checkboxes, validation, error messages, submit | High |
| 5 | Data Display | Lists, tables, pagination, sorting, filtering, empty states, loading | High |
| 6 | Modals & Dialogs | Open/close, confirm/cancel, unsaved changes warnings | Medium |
| 7 | Error States | API failures, network errors, graceful degradation | Medium |
| 8 | Component Library | If showcase/storybook page exists, verify all components render | Medium |
| 9 | Responsive Layout | Key breakpoints, sidebar collapse, mobile-friendliness | Low |
| 10 | Console Errors | JS errors, unhandled promises, deprecation warnings on each page | High |
| 11 | External Links | OAuth redirects, outbound links, target="_blank" behavior | Medium |
| 12 | Accessibility | ARIA attributes, keyboard navigation, focus management | Low |

### Per-Page Testing Checklist

For each page/route discovered:
- [ ] Page loads without JS errors
- [ ] All interactive elements are clickable/focusable
- [ ] Forms validate correctly (required fields, format errors)
- [ ] Empty states shown when no data
- [ ] Loading states shown during fetches
- [ ] Error states shown on API failures
- [ ] Navigation to/from this page works
- [ ] Screenshot captured

## Phase 3: Per-Ticket Verification

For each ticket, create targeted test cases:
- **Test naming**: `TC-{ticket}-{N}` (e.g., TC-123-1, TC-123-2)
- Test the specific UI change described in the ticket
- Verdicts: **PASS** / **PARTIAL** / **FAIL**

## Phase 4: Bug Triage

### De-duplication
Before reporting bugs:
1. Search issue tracker for existing reports
2. Refresh page and re-verify (CSS/render glitches can be transient)
3. Check if issue is environment-specific (staging vs production)

### Bug Classification
| Severity | Criteria |
|----------|----------|
| Critical | Page won't load, data loss, security issue |
| Major | Core feature broken, can't complete primary workflow |
| Normal | Edge case error, inconsistent UI state |
| Minor | Cosmetic, spacing, hover states, non-functional |

## Phase 5: Report & Approve

Present findings BEFORE making any issue tracker changes.

### HTML Report Format

Generate a comprehensive HTML report including:

1. **Header**: Date, environment, URL, build info, tester
2. **Summary stats**: Total tests, passed, failed, pass rate, screenshots count
3. **Per-page results**: Table with test IDs, descriptions, results, screenshot links
4. **Per-ticket verdicts**: Verification status for each ticket
5. **New bugs found**: Steps to reproduce, expected vs actual, screenshots, severity
6. **Playwright CLI results**: Pass/fail counts from automated test suites (if run)
7. **Console error audit**: JS errors found on each page
8. **Corrections from previous report** (if foundation provided)
9. **Screenshot gallery**: All captured screenshots with captions

**Report must be developer-friendly**: every bug has exact steps (element refs, URLs,
click sequences) so the developer can reproduce by following step-by-step.

Save screenshots to: `./qa-reports/screenshots/<app-name>-<date>/`
Save report to: `./qa-reports/<app-name>-e2e-report.html`

**Wait for explicit user approval** before proceeding to issue tracker updates.

## Phase 6: Issue Tracker Updates

### YouTrack (via MCP)

```
mcp__youtrack__get_issue_fields_schema(projectKey: "PROJ")

# Create bug
mcp__youtrack__create_issue(
  project: "PROJ",
  summary: "<title>",
  description: "<markdown with steps, screenshots, expected, actual>",
  customFields: {"Type": "Bug", "Priority": "<severity>"}
)

# Verify fix
mcp__youtrack__update_issue(issueId: "PROJ-NNN", customFields: {"State": "Verified"})
```

### GitHub Issues (via CLI)

```bash
# Create bug
gh issue create \
  --title "Bug: <title>" \
  --body "<markdown with steps, screenshots, expected, actual>" \
  --label "bug" \
  --label "priority:<high|medium|low>"

# Close as verified
gh issue close <issue-number> --comment "Verified fixed in <commit/build>"
```

### Jira (via MCP if available)

If Jira MCP is available, use it similar to YouTrack for creating bugs and updating their status.

## Important Rules

1. **NEVER** create issue tracker tickets without user approval
2. **ALWAYS** gather foundation data before testing (ask for what's missing)
3. **PREFER Playwright CLI** (Tier 1) over MCP tools for running existing test suites
4. **Use MCP tools** (Tier 2) for staging SSO, exploratory testing, and visual evidence
5. **ALWAYS** take screenshots for every test case and bug report
6. **ALWAYS** check console for JS errors on every page visited
7. **ALWAYS** run existing test suites first if the repo has Playwright specs
8. **ALWAYS** clean up after testing (close tabs, stop servers)
9. **NEVER** skip the approval step before issue tracker updates
10. **Document EVERYTHING** - every click, every element ref, every screenshot
11. **Compare with foundation** report when one is provided
12. **For staging auth**: navigate to URL, WAIT for user to complete SSO, then continue
13. **Use TaskCreate** to track per-category testing progress
14. **Re-verify** visual issues with a page refresh before reporting
