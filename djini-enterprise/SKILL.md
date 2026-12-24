---
name: djini-enterprise
description: >
  Full mobile security scanning with Djini.ai, including AI SAST white-box
  source-code scanning of an Android or iOS git repository or source zip (no
  APK/IPA or device needed) across the 8 OWASP MASVS categories, returning JSON
  or SARIF with file:line and MASVS/MASWE mapping, plus a dependency SBOM
  (CycloneDX, OSV.dev CVE lookup) and a proposed fix per finding — opened as
  GitHub issues + fix PRs via the djini GitHub App. Adds deep scan (0-day),
  native analysis, infrastructure scanning and project sharing. Use when asked
  to scan source code, run SAST or static analysis, scan a repo before a PR,
  generate an SBOM or check dependencies for CVEs, open fix pull requests, set
  up djini in CI / GitHub Actions, run a deep or 0-day scan, or produce SARIF
  for GitHub code scanning.
  Enterprise plan, unlimited console. A2A streaming or direct REST. Bearer token auth.
---

# Djini Enterprise Skill

Djini.AI is a mobile security platform. This skill covers the **Enterprise plan** capabilities.

**Included:** Everything in Researcher, plus deep scan (0-day research), infrastructure scanning (DAST), project sharing, unlimited console budget.
**Not included:** Research labs (requires Admin/MHL role).

## Authentication

```bash
# Required environment variables:
# DJINI_CONSOLE_URL  - https://test.djini.ai (or your instance)
# DJINI_API_KEY      - User API key (sk-...)

curl -s -H "Authorization: Bearer $DJINI_API_KEY" "$DJINI_CONSOLE_URL/api/..."
```

OpenAPI spec: `$DJINI_CONSOLE_URL/openapi/openapi.json`

---

## A2A (Agent-to-Agent) — Primary Interface

SSE streaming endpoints. The Djini agent orchestrates tools internally — you send a message, it streams back results.

### Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/a2a/ask` | General — scans, general queries (no project needed) |
| `POST` | `/api/a2a/<project>/ask` | Project — sandbox SSH + file access |
| `GET` | `/api/a2a/<project>/status` | Check sandbox readiness |

### Quick Start

```bash
# Upload, scan with all features
RESULT=$(curl -s -X POST "$DJINI_CONSOLE_URL/api/dashboard/upload" \
  -H "Authorization: Bearer $DJINI_API_KEY" \
  -F "file=@./app.apk")
PROJECT_NAME=$(echo "$RESULT" | jq -r .projectName)

# Full scan: deep + native + infra
curl -N "$DJINI_CONSOLE_URL/api/a2a/ask" \
  -H "Authorization: Bearer $DJINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"message\": \"Start a full scan on $PROJECT_NAME with deep scan and native scan enabled, whitelist api.example.com for infra scanning, use corellium\"}"

# Check progress
curl -N "$DJINI_CONSOLE_URL/api/a2a/ask" \
  -H "Authorization: Bearer $DJINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"message\": \"Check scan status for $PROJECT_NAME, include all component statuses\"}"

# Get all findings (appsec + native + infra)
curl -N "$DJINI_CONSOLE_URL/api/a2a/ask" \
  -H "Authorization: Bearer $DJINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"message\": \"Get all findings for $PROJECT_NAME, group by severity\"}"

# Deep analysis in sandbox
curl -N "$DJINI_CONSOLE_URL/api/a2a/$PROJECT_NAME/ask" \
  -H "Authorization: Bearer $DJINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"message": "Develop a PoC for the most critical vulnerability found", "mode": "task"}'
```

### Request Body

| Field | Type | Default | Description |
|---|---|---|---|
| `message` | string | *(required)* | Your message or task |
| `mode` | string | `"query"` | `"query"` (agent) or `"task"` (Cline proxy) — project endpoint only |
| `session_id` | string | auto | For multi-turn conversations |

### SSE Response Events

| Event | Data | Description |
|---|---|---|
| `token` | `{"token": "..."}` | Incremental text |
| `tool_end` | `{"tool": "...", "output": "..."}` | Tool result |
| `answer` | `{"text": "full answer"}` | Complete answer |
| `error` | `{"error": "..."}` | Error |
| `end` | `{}` | Stream finished |

### Agent Tools

**General endpoint** (`/api/a2a/ask`):

| Tool | Description |
|---|---|
| `list_scans` | List scan projects with status, platform, severity counts |
| `upload_app` | Upload APK/IPA from server-side path |
| `start_scan` | Start scan with `deep_scan`, `native_scan`, `whitelisted_domains` |
| `scan_status` | Check scan progress and component statuses |
| `get_findings` | Get consolidated security findings |
| `tavily_search` | Web search (if configured) |

> `start_scan` supports all options: `deep_scan=true`, `native_scan=true`, `preferred_device_provider`, `whitelisted_domains` (for infra/DAST scanning).

**Project endpoint** (`/api/a2a/<project>/ask`) adds:

| Tool | Description |
|---|---|
| `sandbox_ssh` | Execute commands on sandbox container |
| `read_project_file` | Read files or list directories from the project |

---

## AI SAST — Source-Only Scan (fast, no binary)

A fast, **white-box AI SAST** that scans source code directly — **no APK/IPA, no
decompile, no device, no dynamic phase**. It covers all **8 OWASP MASVS categories**
(STORAGE, CRYPTO, AUTH, NETWORK, PLATFORM, CODE, RESILIENCE, PRIVACY) plus a
cross-cutting attack-chain pass, mapping every finding to a MASVS category and MASWE id
with severity, `file:line` locations, evidence, and remediation. Typically finishes within
5 minutes.

**Availability:** every plan, **including Free** (first 10 scans free).

**Provide the source two ways** — a git URL *or* a source zip — then trigger the scan and
poll. No device or Corellium/device-lab is needed. Every scan also includes a
**dependency scan (SBOM)** and a **proposed code fix per finding**; with the
[djini GitHub App](https://github.com/apps/djini-ai-scanner) installed on a github.com
repo, djini opens one issue + one fix pull request per finding.

> **Required first — bring your own model (BYOK).** The AI source scan is BYOK-only: it
> runs on **your** OpenAI-compatible model, never a djini-hosted one. Configure it once
> (step 0); if it's missing, the trigger in step 2 returns `400 {"code": "byok_required"}`.

### 0. Configure your OpenAI-compatible model (once)

```bash
curl -s -X PUT "$DJINI_CONSOLE_URL/api/user-settings/byok" \
  -H "Authorization: Bearer $DJINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"providers":[{"provider":"openai_compatible",
        "baseUrl":"https://openrouter.ai/api/v1",
        "key":"sk-or-...",
        "model":"qwen/qwen3.8-flash"}]}'
```

- `provider` must be `openai_compatible`; `baseUrl`, `key` and `model` are all required
  (for a keyless local/self-hosted endpoint send `"key":"not-needed"`).
- Stored per user — do it once. Verify with `GET /api/user-settings` and look for the
  `openai_compatible` entry under `byokProviders`. The user can also set this in the UI
  under **Settings → BYOK**, or inline in the **Scan Source Code** dialog.

### 1a. From a git repository

```bash
RESULT=$(curl -s -X POST "$DJINI_CONSOLE_URL/api/dashboard/scans/clone-source" \
  -H "Authorization: Bearer $DJINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"gitRepositoryUrl": "https://github.com/bitwarden/android.git", "gitRef": "main"}')
PROJECT_NAME=$(echo "$RESULT" | jq -r .projectName)
```

- `gitRepositoryUrl` (**required**) — an HTTPS git URL. Public repos clone anonymously.
  **Private github.com repos** work when the
  [djini GitHub App](https://github.com/apps/djini-ai-scanner) is installed on them — djini
  clones as the app, no personal token needed. Without the app a private repo returns
  `400` with an install hint. Blobs > 10 MB are skipped on clone.
- `gitRef` (optional) — branch, tag or commit SHA to scan (CI passes the commit being
  built, e.g. `$GITHUB_SHA`). Defaults to the repo's default branch.
- Scanning by URL is what enables **fix pull requests and issues** (step 6); a zip
  upload (1b) still gets proposed fixes, as a downloadable patch.

### 1b. From a source zip

```bash
RESULT=$(curl -s -X POST "$DJINI_CONSOLE_URL/api/dashboard/scans/upload-source" \
  -H "Authorization: Bearer $DJINI_API_KEY" \
  -F "file=@./my-app-source.zip")
PROJECT_NAME=$(echo "$RESULT" | jq -r .projectName)
```

- `file` (**required**) — a `.zip` of the source tree. Files > 10 MB inside the zip are
  skipped. Much faster than `/upload` (no decompile that can time out the gateway).

Both return the same body — platform (Android/iOS) and package are auto-detected from the
source:

```json
{ "success": true, "projectName": "...", "platform": "Android",
  "packageName": "com.example.app", "appName": "...", "appVersion": "..." }
```

### 2. Trigger the scan

```bash
curl -s -X POST "$DJINI_CONSOLE_URL/api/dashboard/scans/$PROJECT_NAME/source-scan" \
  -H "Authorization: Bearer $DJINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"pullRequests": true, "issues": true}'
# -> {"success": true, "message": "AI source scan started."}
# 409 if a scan is already in progress for this project.
```

- Body (optional, both default `true`) — controls what djini opens on GitHub when the
  app is installed. Set `"pullRequests": false` when scanning a feature branch / PR so
  djini reports (and opens issues) without opening fix PRs against the default branch;
  set `"issues": false` to skip issues. Ignored for zip uploads or repos without the app.

### 3. Poll status

```bash
curl -s "$DJINI_CONSOLE_URL/api/dashboard/scans/$PROJECT_NAME/status" \
  -H "Authorization: Bearer $DJINI_API_KEY" | jq '{status, componentStatuses}'
```

Watch `componentStatuses["AI Source Scan"]`:
`In Progress` -> `Scanning <done>/<total> (<n> files)` -> `Completed` (or `Error`).
Top-level `status` moves `PENDING -> IN_PROGRESS -> COMPLETED`.

### 4. Get findings

```bash
# JSON (severity counts, MASVS/MASWE mapping, locations, remediation)
curl -s "$DJINI_CONSOLE_URL/api/dashboard/scans/$PROJECT_NAME/findings" \
  -H "Authorization: Bearer $DJINI_API_KEY"

# SARIF 2.1.0 — GitHub Code Scanning compatible (upload-sarif)
curl -s "$DJINI_CONSOLE_URL/api/dashboard/scans/$PROJECT_NAME/sarif" \
  -H "Authorization: Bearer $DJINI_API_KEY"
```

Stop a running scan with `POST /api/dashboard/scans/$PROJECT_NAME/stop`.

### 5. Dependency scan (SBOM)

Every source scan also builds an SBOM from the dependency manifests it finds
(`build.gradle(.kts)`, `libs.versions.toml`, `gradle.lockfile`, `Podfile.lock`,
`Package.resolved`, `pubspec.lock`, `package-lock.json`), looks each pinned component
up on **OSV.dev**, and maps vulnerable components to the files that import them.
Each vulnerable component becomes a regular finding (MASWE-0044, *Dependencies with
Known Vulnerabilities*, `rule_id` `SBOM:<purl>:<vuln id>`), so it shows up in
`/findings`, SARIF and the CI gate like any other finding.

```bash
# Summary: totals, by_severity, ecosystems, components (+ vulns with CVSS,
# fixed_versions, and `usage` = the files that import each vulnerable component)
curl -s "$DJINI_CONSOLE_URL/api/dashboard/scans/$PROJECT_NAME/source-scan/sbom" \
  -H "Authorization: Bearer $DJINI_API_KEY" | jq '{available, total, vulnerable, by_severity}'

# CycloneDX 1.5 SBOM file (components + vulnerabilities)
curl -s -o sbom.cdx.json \
  "$DJINI_CONSOLE_URL/api/dashboard/scans/$PROJECT_NAME/source-scan/sbom?download=true" \
  -H "Authorization: Bearer $DJINI_API_KEY"
```

- `"available": false` means no supported manifest was found (`404` on `?download=true`).
- `unchecked_ecosystems` lists ecosystems that were inventoried but not looked up on
  OSV (e.g. CocoaPods) — those components are in the SBOM without vulnerability data.

### 6. Proposed fixes, issues and pull requests

Every finding comes with a proposed search/replace fix, anchored onto the scanned source.

```bash
# State + proposals: state (none|running|completed|error), edits (per-edit unified diff +
# the finding ids it fixes), by_finding, skipped (findings without a safe fix),
# pr (pull-request outcome) and capability (are PRs possible for this project?)
curl -s "$DJINI_CONSOLE_URL/api/dashboard/scans/$PROJECT_NAME/source-scan/fixes" \
  -H "Authorization: Bearer $DJINI_API_KEY"

# Download fixes as a unified diff (all, or ?edits=1,2,3) — works without GitHub
curl -s -o fix.patch \
  "$DJINI_CONSOLE_URL/api/dashboard/scans/$PROJECT_NAME/source-scan/fixes/patch" \
  -H "Authorization: Bearer $DJINI_API_KEY"

# Manually open one pull request with selected edits (omit editIds for all);
# runs in the background (202) — poll /fixes and read `pr`
curl -s -X POST "$DJINI_CONSOLE_URL/api/dashboard/scans/$PROJECT_NAME/source-scan/fixes/pr" \
  -H "Authorization: Bearer $DJINI_API_KEY" -H "Content-Type: application/json" \
  -d '{"editIds": [1, 2]}'
```

**Automatic issues + PRs** happen when the project was cloned by URL from github.com
**and** the [djini GitHub App](https://github.com/apps/djini-ai-scanner) is installed on
that repo: djini opens one issue per finding (or small group of related findings) and
one PR per finding/group on a `djini/…` branch whose description says `Fixes #<issue>`.
The app never pushes to the default branch or merges anything. If `pr.state` is
`not_installed` (or `capability.available` is false), give the user the install link (`pr.install_url`
or `capability.installUrl`); until then the patch download still works.

### Run it in CI (GitHub Actions)

The app does **not** start scans by itself — a scan is started from djini or from CI.
A ready-made pipeline lives at
[mobilehackinglab/djini-pipeline-example](https://github.com/mobilehackinglab/djini-pipeline-example):
copy `.github/scripts/djini-scan.sh` plus `.github/workflows/djini-android.yml` or
`djini-ios.yml` into the repo. It clones the repo at the commit (`gitRef=$GITHUB_SHA`),
runs the source scan, gates the build on `--fail-on <severity>`, uploads SARIF to Code
Scanning, saves the PDF report, findings JSON and CycloneDX SBOM as a build artifact,
and opens fix PRs on push runs (`pullRequests:false` on `pull_request` runs).
Configure in the repo (**Settings → Secrets and variables → Actions**):

| Name | Kind | Notes |
|------|------|-------|
| `DJINI_API_KEY` | Secret | djini API key |
| `DJINI_BASE_URL` | Variable | e.g. `https://app.djini.ai` |
| `DJINI_SOURCE_LLM_BASE_URL` | Variable | optional — registers the BYOK model before each scan |
| `DJINI_SOURCE_LLM_KEY` | Secret | **required** if the other two are set (`not-needed` for keyless endpoints) — a blank key would overwrite a working BYOK key |
| `DJINI_SOURCE_LLM_MODEL` | Variable | e.g. `qwen/qwen3.8-flash` |

Skip the three `SOURCE_LLM` settings if BYOK is already configured in djini. Keep the
workflow's job-level `if:` guard that skips `djini/…` branches and `[bot]` PRs:
the app's fix PRs do trigger `pull_request` events and would otherwise start a new scan
for every fix PR.

**Errors:** `400 {"code":"byok_required"}` means no OpenAI-compatible model is configured — do step 0 first. `409` means a scan is already running for that project.

---

## Direct REST API Reference

### Upload & Scan

```bash
# Upload APK/IPA
curl -s -X POST "$DJINI_CONSOLE_URL/api/dashboard/upload" \
  -H "Authorization: Bearer $DJINI_API_KEY" \
  -F "file=@/path/to/app.apk"

# Start full scan
curl -s -X POST "$DJINI_CONSOLE_URL/api/dashboard/scans/$PROJECT_NAME/process" \
  -H "Authorization: Bearer $DJINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"appContext": "Banking app", "deepScan": true, "nativeScan": true, "whitelistedDomains": ["api.example.com"], "preferredDeviceProvider": "corellium"}'

# Trigger deep scan on already-completed scan
curl -s -X POST "$DJINI_CONSOLE_URL/api/dashboard/scans/$PROJECT_NAME/deep-scan" \
  -H "Authorization: Bearer $DJINI_API_KEY"

# Poll status / get findings / list / stop
curl -s "$DJINI_CONSOLE_URL/api/dashboard/scans/$PROJECT_NAME/status" -H "Authorization: Bearer $DJINI_API_KEY"
curl -s "$DJINI_CONSOLE_URL/api/dashboard/scans/$PROJECT_NAME/findings" -H "Authorization: Bearer $DJINI_API_KEY"
curl -s "$DJINI_CONSOLE_URL/api/dashboard/scans?page=1&per_page=20" -H "Authorization: Bearer $DJINI_API_KEY"
curl -s -X POST "$DJINI_CONSOLE_URL/api/dashboard/scans/$PROJECT_NAME/stop" -H "Authorization: Bearer $DJINI_API_KEY"
```

**Scan parameters:** `appContext` (string, 280 chars), `deepScan` (bool — costs 1 extra credit), `nativeScan` (bool), `testCredentials` (array of `{username, password}`), `whitelistedDomains` (array — enables infra/DAST scanning), `preferredDeviceProvider` (`"corellium"` | `"device_lab"`), `llmModel` (string, `provider:model`).

**Status progression:** `VERIFYING -> PENDING -> QUEUED -> IN_PROGRESS -> COMPLETED`

### Decrypted App Store IPA (no device needed)

Downloads an iOS app from the App Store and returns the decrypted IPA. Nothing
is installed and no project or device is required. Works for free apps and for
paid apps the lab's Apple account already owns; a `403` with code
`FEATURE_DISABLED` means the plan has no App Store access.

```bash
API="$DJINI_CONSOLE_URL/api/dashboard/appstore"
AUTH="Authorization: Bearer $DJINI_API_KEY"

# 1. Find the app: note trackId, bundleId and appName of the exact match
curl -s -H "$AUTH" "$API/search?q=Signal" \
  | jq '.results[] | {trackId, bundleId, appName, version, price}'

# 2. Start the download (add "versionId": "<digits>" for an older build)
ID=$(jq -n --argjson t "$TRACK_ID" --arg b "$BUNDLE_ID" --arg n "$APP_NAME" \
       '{trackId: $t, bundleId: $b, appName: $n}' \
  | curl -s -X POST -H "$AUTH" -H "Content-Type: application/json" -d @- "$API/downloads" \
  | jq -r .id)

# 3. Poll until stage is "completed" (or "failed": report .error as it is)
curl -s -H "$AUTH" "$API/downloads/$ID" | jq '{stage, progress, error}'

# 4. Fetch the IPA. This works once: the server copy is deleted afterwards
curl -sf -H "$AUTH" -o app.ipa "$API/downloads/$ID/ipa" && unzip -tq app.ipa
```

**Stages:** `queued -> checking_source -> downloading -> preparing -> decrypting -> completed`. Most apps take under two minutes; poll every 5 seconds.

**Errors:** `409` on the IPA call means not finished yet. `404` means the id is not yours, was already fetched, or expired (24 hours) — start a new download.

### Findings

```bash
# AppSec findings
curl -s "$DJINI_CONSOLE_URL/api/workspace/$PROJECT_NAME/appsec/ai-powered-findings?page=1&per_page=50" \
  -H "Authorization: Bearer $DJINI_API_KEY"
curl -s "$DJINI_CONSOLE_URL/api/workspace/$PROJECT_NAME/appsec/static-tool-findings?page=1&per_page=50" \
  -H "Authorization: Bearer $DJINI_API_KEY"

# Native code findings
curl -s "$DJINI_CONSOLE_URL/api/workspace/$PROJECT_NAME/native/ai-powered-findings?page=1&per_page=50" \
  -H "Authorization: Bearer $DJINI_API_KEY"

# Infrastructure / DAST findings (Enterprise+)
curl -s "$DJINI_CONSOLE_URL/api/workspace/$PROJECT_NAME/infra/findings?page=1&per_page=50" \
  -H "Authorization: Bearer $DJINI_API_KEY"

# Triage / notes
curl -s -X POST "$DJINI_CONSOLE_URL/api/workspace/$PROJECT_NAME/appsec/ai-powered-findings/status" \
  -H "Authorization: Bearer $DJINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"findingId": "<id>", "status": "true"}'
curl -s -X POST "$DJINI_CONSOLE_URL/api/workspace/$PROJECT_NAME/findings/<finding_type>/<finding_id>/notes" \
  -H "Authorization: Bearer $DJINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"content": "Confirmed exploitable"}'
```

**Finding types:** `appsec`, `native`, `infra`. **Query params:** `triage=true|false|not_set|all`, `name_query=...`, `description_query=...`

### Native Code Analysis

```bash
curl -s "$DJINI_CONSOLE_URL/api/workspace/$PROJECT_NAME/native/libraries-and-functions" \
  -H "Authorization: Bearer $DJINI_API_KEY"
curl -s -X POST "$DJINI_CONSOLE_URL/api/workspace/$PROJECT_NAME/native/llm-analysis" \
  -H "Authorization: Bearer $DJINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"libraryName": "libnative.so", "functionName": "Java_com_app_decrypt"}'
curl -s -X POST "$DJINI_CONSOLE_URL/api/workspace/$PROJECT_NAME/native/reverse-engineer" \
  -H "Authorization: Bearer $DJINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"libraryName": "libnative.so", "functionName": "Java_com_app_decrypt"}'
```

### Chat

```bash
curl -s -X POST "$DJINI_CONSOLE_URL/api/dashboard/chat/$PROJECT_NAME" \
  -H "Authorization: Bearer $DJINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"message": "Compare the infra findings with the appsec findings for this app"}'
curl -s -X POST "$DJINI_CONSOLE_URL/api/workspace/$PROJECT_NAME/chat/finding" \
  -H "Authorization: Bearer $DJINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"findingId": "<id>", "message": "Show the vulnerable code path"}'
```

### Cline Sandbox

```bash
curl -s -X POST "$DJINI_CONSOLE_URL/api/cline/$PROJECT_NAME/start" \
  -H "Authorization: Bearer $DJINI_API_KEY" -H "Content-Type: application/json" -d '{}'
curl -s "$DJINI_CONSOLE_URL/api/cline/$PROJECT_NAME/status" -H "Authorization: Bearer $DJINI_API_KEY"
curl -s -X POST "$DJINI_CONSOLE_URL/api/cline/$PROJECT_NAME/stop" -H "Authorization: Bearer $DJINI_API_KEY"

# File operations
curl -s "$DJINI_CONSOLE_URL/api/cline/$PROJECT_NAME/files/list?path=/data/project/results" -H "Authorization: Bearer $DJINI_API_KEY"
curl -s "$DJINI_CONSOLE_URL/api/cline/$PROJECT_NAME/files/content?path=/data/project/results/findings.sarif" -H "Authorization: Bearer $DJINI_API_KEY"
curl -s -X PUT "$DJINI_CONSOLE_URL/api/cline/$PROJECT_NAME/files/content" \
  -H "Authorization: Bearer $DJINI_API_KEY" -H "Content-Type: application/json" \
  -d '{"path": "/data/project/poc/exploit.py", "content": "#!/usr/bin/env python3\n..."}'
curl -s "$DJINI_CONSOLE_URL/api/cline/$PROJECT_NAME/files/search?q=password&path=/data/project" -H "Authorization: Bearer $DJINI_API_KEY"
```

### Device Management

```bash
DEVICE_TYPE="corellium"  # or "device_lab" or "byod"

curl -s -X POST "$DJINI_CONSOLE_URL/api/device/$PROJECT_NAME/$DEVICE_TYPE/start" -H "Authorization: Bearer $DJINI_API_KEY"
curl -s "$DJINI_CONSOLE_URL/api/device/$PROJECT_NAME/$DEVICE_TYPE/status" -H "Authorization: Bearer $DJINI_API_KEY"
curl -s -X POST "$DJINI_CONSOLE_URL/api/device/$PROJECT_NAME/$DEVICE_TYPE/install-app" -H "Authorization: Bearer $DJINI_API_KEY"

# Dynamic testing
curl -s -X POST "$DJINI_CONSOLE_URL/api/device/$PROJECT_NAME/$DEVICE_TYPE/instrumentation/start" -H "Authorization: Bearer $DJINI_API_KEY"
curl -s -X POST "$DJINI_CONSOLE_URL/api/device/$PROJECT_NAME/$DEVICE_TYPE/fuzzing/start" \
  -H "Authorization: Bearer $DJINI_API_KEY" -H "Content-Type: application/json" \
  -d '{"libraryName": "libnative.so", "functionName": "Java_com_app_decrypt"}'
curl -s -X POST "$DJINI_CONSOLE_URL/api/device/$PROJECT_NAME/$DEVICE_TYPE/poc/start" \
  -H "Authorization: Bearer $DJINI_API_KEY" -H "Content-Type: application/json" \
  -d '{"findingId": 123}'
curl -s -X POST "$DJINI_CONSOLE_URL/api/device/$PROJECT_NAME/$DEVICE_TYPE/stop" -H "Authorization: Bearer $DJINI_API_KEY"
```

### Project Management

```bash
curl -s "$DJINI_CONSOLE_URL/api/dashboard/scans?page=1&per_page=20" -H "Authorization: Bearer $DJINI_API_KEY"
curl -s -X DELETE "$DJINI_CONSOLE_URL/api/dashboard/scans/$PROJECT_NAME" -H "Authorization: Bearer $DJINI_API_KEY"
curl -s -X POST "$DJINI_CONSOLE_URL/api/projects/clone" \
  -H "Authorization: Bearer $DJINI_API_KEY" -H "Content-Type: application/json" \
  -d '{"projectName": "existing-project"}'
curl -s "$DJINI_CONSOLE_URL/api/dashboard/$PROJECT_NAME/configuration" -H "Authorization: Bearer $DJINI_API_KEY"
```

### User Settings & BYOK

```bash
curl -s "$DJINI_CONSOLE_URL/api/user-settings" -H "Authorization: Bearer $DJINI_API_KEY"
curl -s -X POST "$DJINI_CONSOLE_URL/api/user-settings/user-api-key" -H "Authorization: Bearer $DJINI_API_KEY"
curl -s -X PUT "$DJINI_CONSOLE_URL/api/user-settings/byok" \
  -H "Authorization: Bearer $DJINI_API_KEY" -H "Content-Type: application/json" \
  -d '{"providers": [{"provider": "anthropic", "key": "sk-ant-...", "model": "claude-sonnet-4-6"}]}'
```

**LLM providers:** `anthropic`, `openai`, `google`, `dashscope`, `moonshot`, `openrouter`, `openai_compatible`.

---

## Environment Variables

| Variable | Description |
|---|---|
| `DJINI_CONSOLE_URL` | Base URL (e.g. `https://test.djini.ai`) |
| `DJINI_API_KEY` | Bearer token (`sk-...`) |

## Error Reference

| Status | Meaning |
|---|---|
| `401` | Missing or invalid token |
| `403` | Insufficient role or feature not in plan |
| `404` | Resource not found |
| `409` | Conflict (container running, scan terminal) |
| `422` | Validation error |
| `500` | Internal error |
