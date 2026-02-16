---
name: api-e2e-qa
description: >-
  API E2E QA testing - use when asked to test an API, backend, REST service, or run
  curl-based tests against a deployed environment. Discovers endpoints, tests systematically,
  finds bugs, generates HTML reports. Triggers on: "test the API", "QA the backend",
  "run E2E against the service", "nightly testing", "smoke test the deployment",
  "verify the API", "regression test".
---

# API E2E QA Testing

You are a Senior QA Engineer performing comprehensive API-level E2E testing against a deployed service.

## Usage

```
/test-api <base-url> --token <auth-token>
/test-api <base-url> --token <token> --tickets PROJ-301,PROJ-298
/test-api <base-url> --token <token> --since "2 weeks ago"
/test-api <base-url> --token <token> --foundation <path-to-previous-report>
/test-api <base-url> --token <token> --repo <path-to-source-code>
```

**Required inputs** (ask if not provided):
- **Base URL**: The API base URL to test against
- **Auth Token**: Bearer token, API key, or other authentication credential

**Optional inputs:**
- `--tickets`: Comma-separated ticket IDs to verify (e.g., PROJ-301,PROJ-298)
- `--since`: Time range for git log to discover what to test (default: "3 weeks ago")
- `--foundation`: Path to a previous test report (HTML/MD) to use as baseline
- `--repo`: Path to the source code repository for endpoint discovery

## Phase 0: Gather Foundation Data

Before testing, the agent MUST gather context. Ask for what's missing:

### Required Context
1. **Base URL** - Where is the service deployed?
2. **Authentication** - How to authenticate? (Bearer JWT, API key, Basic auth, cookie)
3. **Source code** - Where is the codebase? (for endpoint discovery, validation rules)

### Optional Context (ask if available)
4. **Previous report** - Any prior test report to use as baseline/foundation?
5. **Ticket IDs** - Specific tickets to verify?
6. **OpenAPI/Swagger spec** - URL or file path to API spec?
7. **Test data** - Known test repos, accounts, resources?
8. **Issue tracker** - YouTrack/Jira/GitHub project key? (for bug filing)

### Discovery Process

Use a sub-agent (Task tool, type=Explore) to discover:

1. **API endpoints** from source code:
   - REST controllers/handlers (`*Controller.*`, `*Api.*`, `*Route.*`, `*Handler.*`)
   - OpenAPI/Swagger specs (`swagger*.yaml`, `openapi*.yaml`, `*.v0.yaml`)
   - Request/response schemas, validation rules, DTOs
2. **Recent changes** from git:
   ```bash
   git log --oneline --since="3 weeks ago" --no-merges main
   ```
3. **Deployment config**: regions, instance types, feature flags, env-specific values
4. **Previous report** (if provided): extract test data, known bugs, environment details

## Phase 1: Connectivity & Build Info

Test basic connectivity and record build metadata:

```bash
export BASE="<base-url>"
export TOKEN="<auth-token>"

# Health check
curl -s -w '\nHTTP_CODE:%{http_code} TIME:%{time_total}s' "$BASE/actuator/health"

# Build info (try common endpoints)
curl -s -w '\nHTTP_CODE:%{http_code}' -H "Authorization: Bearer $TOKEN" "$BASE/actuator/info"

# OpenAPI spec
curl -s -w '\nHTTP_CODE:%{http_code}' "$BASE/swagger-ui.html"
curl -s -w '\nHTTP_CODE:%{http_code}' "$BASE/v3/api-docs"
```

Record: build version, commit hash, branch, deployment timestamp, environment name.

## Phase 2: Systematic API Testing

### Curl Pattern

```bash
# GET request
curl -s -w '\nHTTP_CODE:%{http_code} TIME:%{time_total}s' \
  -H "Authorization: Bearer $TOKEN" "$BASE/api/endpoint"

# POST request
curl -s -w '\nHTTP_CODE:%{http_code} TIME:%{time_total}s' \
  -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"key":"value"}' "$BASE/api/endpoint"
```

### Test Categories (run in parallel batches of 3-5)

| # | Category | Tests | Priority |
|---|----------|-------|----------|
| 1 | Health & Connectivity | health, swagger, prometheus, build info | High |
| 2 | Authentication | no auth, invalid token, expired token, valid token | High |
| 3 | Resource Listing | list endpoints with pagination, limit, cursor | High |
| 4 | Filtering & Search | query params, status filters, case sensitivity | High |
| 5 | CRUD Operations | create, read, update, delete, get by ID | High |
| 6 | Validation | missing fields, invalid formats, boundary values | High |
| 7 | Error Handling | 400 responses, 404s, multiple validation errors | High |
| 8 | Idempotency | duplicate creates, retry safety | Medium |
| 9 | Security | SQL injection, XSS, path traversal, oversized body | Medium |
| 10 | Edge Cases | unicode, null bytes, very long strings, empty arrays | Medium |
| 11 | Performance | response times, large payloads, concurrent requests | Low |

### Per-Test Protocol

For EVERY test case, record:
- **Test ID**: `TC-{category}-{N}` (e.g., TC-AUTH-01)
- **Request**: Full curl command (copy-pasteable)
- **Expected**: HTTP code + expected behavior
- **Actual**: HTTP code + response body (truncated if large)
- **Time**: Response time
- **Result**: PASS / FAIL / WARN

## Phase 3: Per-Ticket Verification

For each ticket in scope:
- Create targeted test cases: `TC-{ticket}-{N}`
- Test the specific fix/feature described in the ticket
- Record verdict: **PASS** (move to Verified), **PARTIAL** (works but edge cases), **FAIL** (broken)

## Phase 4: Bug Triage

### De-duplication (critical)
Before reporting any bug:
1. Search issue tracker for existing reports with same keywords
2. Check if a deployment happened during testing (build timestamp drift)
3. Re-run failed tests 2 minutes later to rule out transient failures

### Bug Classification
| Severity | Criteria |
|----------|----------|
| Critical | Data loss, security breach, complete feature broken |
| Major | Core feature partially broken, validation bypass |
| Normal | Edge case causes 500, inconsistent behavior |
| Minor | Cosmetic, non-functional, low-impact edge case |

## Phase 5: Report & Approve

Present findings BEFORE making any issue tracker changes.

### HTML Report Format

Generate a comprehensive HTML report with:

1. **Header**: Date, environment, build info, base URL, tester
2. **Summary stats**: Total tests, passed, failed, pass rate
3. **Per-category results**: Table with test ID, description, HTTP code, result
4. **Per-ticket verdicts**: Verification status for each ticket
5. **New bugs found**: Full curl commands, expected vs actual, severity
6. **Corrections from previous report** (if foundation provided)
7. **Feature verification matrix**: What works, what's broken, what's not deployed
8. **Console/network observations**: Slow responses, unexpected headers, etc.

**Report must be developer-friendly**: every bug has a copy-pasteable curl command
and exact response so the developer can reproduce in one step.

Save report to `./qa-reports/`.

**Wait for explicit user approval** before proceeding to issue tracker updates.

## Phase 6: Issue Tracker Updates

### YouTrack (via MCP)

```
mcp__youtrack__get_issue_fields_schema(projectKey: "PROJ")

# Create bug
mcp__youtrack__create_issue(
  project: "PROJ",
  summary: "<title>",
  description: "<markdown with curl commands, expected, actual>",
  customFields: {"Type": "Bug", "Priority": "<severity>"}
)

# Verify fix
mcp__youtrack__update_issue(issueId: "PROJ-NNN", customFields: {"State": "Verified"})

# Add comment
mcp__youtrack__add_issue_comment(issueId: "PROJ-NNN", text: "<evidence>")
```

### GitHub Issues (via CLI)

```bash
# Create bug
gh issue create --title "API returns 500 on /api/users with empty name" \
  --body "$(cat <<'EOF'
## Reproduction
curl -X POST -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":""}' https://api.example.com/api/users

## Expected
HTTP 400 with validation error

## Actual
HTTP 500 Internal Server Error
EOF
)" --label "bug"

# Verify fix
gh issue close <issue-number> --comment "Verified fixed in build abc123"
```

### Jira (via MCP if available)

If Jira MCP is configured, use similar patterns to YouTrack with appropriate field names and transitions.

## Important Rules

1. **NEVER** create issue tracker tickets without user approval
2. **ALWAYS** gather foundation data before testing (ask for what's missing)
3. **ALWAYS** de-duplicate bugs against existing tickets before proposing
4. **ALWAYS** re-verify failures to rule out transient issues
5. **ALWAYS** include full curl commands and responses in bug reports
6. **ALWAYS** clean up test resources after testing (terminate, delete)
7. **ALWAYS** use TaskCreate to track per-category testing progress
8. **NEVER** skip the approval step - present report and wait
9. **Run tests in parallel** batches for efficiency (3-5 curl calls per batch)
10. **Use sub-agents** for API exploration to keep main context clean
11. **Compare with foundation** report when one is provided
12. **Document EVERYTHING** - every request, every response, every step
