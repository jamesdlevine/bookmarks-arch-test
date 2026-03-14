# Bookmark Manager — Product Requirements Document

## Overview

A serverless bookmark management system that imports, enriches, curates, and searches a personal collection of ~9,000 web bookmarks currently stored in Google Sheets. The system adds value through automated metadata enrichment, staleness detection, tag normalization, duplicate detection, and semantic search — all with zero operational maintenance.

### Design Principles

- **Opportunistic enrichment**: Every feature degrades gracefully when enrichment data is missing. The system works with zero cached content and gets progressively better as it fills in.
- **Cache is not authoritative**: Cached page text is a best-effort enhancement, not a source of truth. Bookmarks without cached content are first-class citizens.
- **Progressive enhancement**: Enrichment layers (basic metadata → rich metadata → AI summary → cached text) are independent and optional per bookmark. Any layer can be populated at any time.
- **Zero maintenance**: All infrastructure is serverless/managed. No servers to patch, no processes to monitor.
- **PDD-optimized**: Designed as modular components with testable behavioral requirements, suitable for prompt-driven development.

---

## Data Model

### Source Data (Google Sheets)

Current schema (~8,830 rows, spanning 2015–2026):

| Column | Fill Rate | Notes |
|--------|-----------|-------|
| `on` (title) | 96.9% | Page title or `owner/repo` for GitHub links |
| `Url` | 99.8% | Primary identifier |
| `Date` | 98.7% | Two formats: M/D/YYYY and YYYY-MM-DD; a few corrupted values |
| `Tags` | 96.5% | Comma-separated; 473 unique tags; inconsistent casing and compound tags |
| `Summary` | 30.9% | Mostly populated for GitHub repos |
| `Author` | 21.7% | Mostly GitHub usernames |
| `Publication` | 5.5% | Almost all "GitHub" or "GitLab" |
| `DatePublished` | 0.2% | Essentially unused |
| `VideoTime` | 0.3% | Essentially unused |

### Known Data Quality Issues

- 374 duplicate URLs (~5% of collection), plus likely near-duplicates (http/https, www/non-www, trailing slashes)
- Tag inconsistencies: case variants ("Web Frameworks" vs "web frameworks"), compound slash-separated tags ("devops / ops / admin / Linux"), meta-tags mixed with topic tags ("cool", "from-stream")
- 16 completely empty rows, 52 URL-only rows
- Date format inconsistencies and ~5 corrupted date values

### Enriched Data Model

Each bookmark record includes the original fields plus enrichment layers:

**Layer 1 — Basic Metadata** (from HTTP response + HTML head):
- Normalized URL (canonical form, deduplicated)
- HTTP status code and redirect chain
- Page title (extracted, to fill gaps in `on` column)
- Meta description
- Favicon URL
- Last-modified / date headers

**Layer 2 — Rich Metadata** (from HTML parsing):
- OpenGraph and Twitter Card data (og:title, og:description, og:image, og:type)
- Canonical URL
- Site name
- Content type classification (article, video, tool, documentation, repository, etc.)

**Layer 3 — AI-Generated Metadata**:
- LLM-generated summary (1–3 sentences)
- AI-suggested tags (from a normalized taxonomy)
- Key topics extracted from content
- Relevance/quality score

**Layer 4 — Cached Content**:
- Extracted page text (body content, stripped of markup/navigation/ads)
- Extraction timestamp
- Content hash (for change detection on re-fetch)

**Staleness Data** (byproduct of any fetch):
- Last checked timestamp
- HTTP status (200, 301, 302, 404, 5xx, timeout, DNS failure)
- Redirect target URL (if applicable)
- Staleness classification: alive, redirected, dead, unreachable

**Enrichment Status** (per bookmark):
- Which layers have been populated
- Timestamp of last enrichment per layer
- Errors encountered during enrichment (e.g., blocked by robots.txt, paywall detected)

---

## Architecture

See [TECH-STACK.md](TECH-STACK.md) for the full technology stack, service choices, key libraries, cost profile, and manual setup steps.

### Bookmark Submission

Going forward, new bookmarks are submitted via a browser bookmarklet that POSTs the current page URL and title to an API Gateway endpoint. This replaces Google Sheets as the ingestion mechanism for new bookmarks. Google Sheets remains the source for the initial historical import.

The bookmarklet approach is zero-maintenance: no browser extension to update, no form to maintain, works in any browser. The API endpoint auto-queues enrichment for newly submitted bookmarks.

---

## Module Breakdown

The system is decomposed into the following modules, each suitable for an individual PDD prompt file.

### Module 1: Sheets Connector

**Purpose**: Import bookmarks from Google Sheets and sync changes.

**Requirements**:
- Authenticate with Google Sheets API using service account credentials
- Read all rows from a configurable sheet/tab
- Parse all column formats (handle both date formats, comma-separated tags, empty fields)
- Detect new/modified/deleted rows since last sync (using a high-water mark or row hash)
- Normalize dates to ISO 8601 (YYYY-MM-DD) on import
- Handle the known data quality issues: empty rows, corrupted dates, encoding issues
- Support incremental sync (only process changed rows) and full re-import
- Return structured bookmark records to the storage layer

### Module 2: Storage Layer

**Purpose**: Persist and retrieve bookmark records with enrichment data.

**Requirements**:
- CRUD operations for bookmark records
- Store all enrichment layers as optional nested data (missing layers = not yet enriched)
- Query by URL (exact match, normalized)
- Query by enrichment status (e.g., "all bookmarks missing Layer 3")
- Batch read/write for bulk operations (import, bulk enrichment)
- Abstract the storage backend behind an interface (initial implementation: DynamoDB)
- Support pagination for large result sets
- Track enrichment status per bookmark per layer (timestamp, success/failure)

### Module 3: URL Fetcher

**Purpose**: Retrieve web pages and extract content, respecting politeness and failure handling.

**Requirements**:
- Fetch a URL and return HTTP status, headers, redirect chain, and response body
- Follow redirects and record the full chain
- Respect robots.txt (best-effort, do not fetch disallowed URLs)
- Rate-limit requests per domain (configurable, default: 1 request/second/domain)
- Handle timeouts (configurable, default: 10 seconds)
- Detect and flag paywalls, login walls, and anti-bot measures
- Set a descriptive User-Agent header
- Support batch fetching with concurrency controls
- Return structured results including staleness classification (alive, redirected, dead, unreachable)

### Module 4: Metadata Extractor

**Purpose**: Extract Layer 1 and Layer 2 metadata from fetched HTML.

**Requirements**:
- Parse HTML to extract: title, meta description, favicon, canonical URL
- Extract OpenGraph tags (og:title, og:description, og:image, og:type, og:site_name)
- Extract Twitter Card tags
- Classify content type from metadata and URL patterns (article, video, tool, documentation, repository, API reference, etc.)
- Extract body text content (strip navigation, ads, sidebars) for caching as Layer 4
- Compute content hash for change detection
- Handle non-HTML responses gracefully (PDFs, images, JSON endpoints)
- For GitHub URLs: extract repo description, language, stars, topics via GitHub API if possible

### Module 5: AI Enrichment

**Purpose**: Generate Layer 3 metadata using LLM analysis.

**Requirements**:
- Generate a 1–3 sentence summary from available content (cached text, metadata, or just URL+title)
- Suggest tags from the normalized taxonomy (see Module 6)
- Extract key topics mentioned in the content
- Assign a content-type classification if not already determined by metadata
- Operate gracefully with varying input quality (full cached text → just metadata → just URL and title)
- Batch-friendly: process multiple bookmarks efficiently (batching API calls where possible)
- Track token usage and cost per enrichment
- Use Claude API; wrap behind an interface for potential provider swap

### Module 6: Tag Normalizer

**Purpose**: Clean up existing tags and maintain a consistent taxonomy.

**Requirements**:
- Normalize case (lowercase all tags)
- Split compound tags ("devops / ops / admin / Linux" → individual tags)
- Merge synonyms and near-duplicates into canonical forms (e.g., "Web Frameworks" and "web frameworks" → "web-frameworks")
- Maintain a configurable synonym/merge map
- Classify tags as topic tags vs. meta-tags ("cool", "from-stream" are meta-tags, preserved but distinguished)
- Suggest new tags based on AI enrichment (Module 5), but flag them as AI-suggested until confirmed
- Support manual override: user can confirm, reject, or remap AI-suggested tags
- Produce a clean, browsable taxonomy with tag counts

### Module 7: Duplicate Detector

**Purpose**: Identify and manage duplicate and near-duplicate bookmarks.

**Requirements**:
- Exact URL duplicate detection (after normalization)
- URL normalization: collapse http/https, www/non-www, trailing slashes, strip tracking parameters (utm_*, fbclid, etc.)
- Near-duplicate detection: same domain + similar path, same canonical URL
- For each duplicate group: identify the "best" record (most metadata, most recent, etc.)
- Support merge operations: combine metadata from duplicates into one record
- Flag duplicates for review rather than auto-deleting

### Module 8: Search Engine

**Purpose**: Semantic and faceted search over the bookmark collection.

**Requirements**:
- **Keyword search**: Full-text search across title, URL, summary, tags, cached content
- **Semantic search**: Natural language queries matched against bookmark embeddings (e.g., "that React testing library someone recommended")
- **Faceted filtering**: Filter by tag, content type, date range, staleness status, enrichment status, domain
- **Combined queries**: Semantic search with facet filters applied (e.g., semantic query + tag filter + date range)
- Generate embeddings from available bookmark data (title + summary + tags + cached text)
- Store embeddings in OpenSearch Serverless
- Update embeddings when enrichment data changes
- Return ranked results with relevance scores
- Support pagination

### Module 9: API Layer

**Purpose**: REST API serving both CLI and web UI clients.

**Requirements**:
- **Search endpoint**: Accept search queries (keyword, semantic, faceted) and return results
- **Bookmark CRUD**: Get, list, update, delete individual bookmarks
- **Sync endpoint**: Trigger Google Sheets import/sync
- **Enrichment endpoints**: Trigger enrichment for specific bookmarks or in bulk (by filter: unenriched, stale, specific layers)
- **Stats endpoint**: Collection statistics (total bookmarks, enrichment coverage, staleness breakdown, tag distribution)
- **Taxonomy endpoint**: List/browse the tag taxonomy
- **Duplicate review endpoint**: List duplicate groups, accept merge/dismiss actions
- Deployed as Lambda behind API Gateway
- JSON request/response format
- API key authentication (simple, single-user)
- Rate limiting for enrichment operations (to control AI API costs)
- Expose an OpenAPI (Swagger) spec at `GET /openapi.json`, auto-generated from route definitions
- The spec serves as the living API documentation — no separate API docs artifact needed

### Module 10: CLI Client

**Purpose**: Command-line interface for quick bookmark operations.

**Requirements**:
- `search <query>` — semantic search, display results with title, URL, tags, status
- `search --tag <tag> --type <type> --since <date>` — faceted search
- `sync` — trigger Google Sheets import
- `enrich [--all | --unenriched | --stale | --url <url>]` — trigger enrichment
- `status` — show collection stats (total, enriched, stale, duplicates)
- `dupes` — list duplicate groups for review
- `tags` — browse tag taxonomy
- `info <url>` — show full detail for a specific bookmark
- Output formatted for terminal (tables, colors) with `--json` option for scripting
- Calls the API layer (does not access storage directly)

### Module 11: Web UI

**Purpose**: Lightweight browser interface for browsing and curation sessions.

**Requirements**:
- Search bar with semantic + faceted search
- Browse by tag (tag cloud or list with counts)
- Bookmark detail view showing all metadata layers and staleness status
- Curation dashboard: filter by staleness, enrichment gaps, duplicates
- Duplicate review: side-by-side comparison, merge/dismiss actions
- Tag management: view taxonomy, merge tags, confirm AI suggestions
- Collection stats overview (enrichment coverage, staleness breakdown, top tags)
- Responsive, works on desktop and mobile
- Static frontend (HTML/CSS/JS) served from S3 + CloudFront, calls the API
- Single-user (no login system needed beyond API key)

### Module 12: Bookmark Submission

**Purpose**: Accept new bookmarks from a browser bookmarklet or direct API call.

**Requirements**:
- API endpoint (`POST /bookmarks`) accepts a URL and optional title
- Validate the URL is well-formed
- Normalize the URL (same rules as Module 7: collapse http/https, strip tracking params, etc.)
- Check for duplicates before inserting; if duplicate, return the existing record
- Store the new bookmark with submitted timestamp and source="bookmarklet"
- Queue the new bookmark for enrichment (all layers)
- Return a confirmation response (JSON with bookmark ID and status)
- Generate a bookmarklet JavaScript snippet that users can drag to their browser toolbar
- The bookmarklet captures `document.title` and `location.href`, POSTs to the API with the API key
- Endpoint must handle CORS for cross-origin bookmarklet requests

### Module 13: Staleness Review Workflow

**Purpose**: Present stale/dead bookmarks for individual review and action.

**Requirements**:
- List all bookmarks flagged as dead or unreachable, ordered by most recently confirmed dead
- For each stale bookmark: show title, URL, last known status, last successful check date, tags, summary
- Attempt to find an archived version (Wayback Machine URL) for dead links
- Support actions per bookmark: keep (mark as acknowledged-dead), delete, replace URL (e.g., with archive.org version), skip (review later)
- Track review decisions so already-reviewed dead links don't resurface unless re-checked
- Exposed via API for both CLI and web UI consumption

### Module 14: Re-enrichment Scheduler

**Purpose**: Periodically re-check bookmarks for staleness on a staggered schedule.

**Requirements**:
- Triggered by a scheduled Lambda (EventBridge cron)
- Each invocation processes a batch of bookmarks (configurable batch size, default: 100)
- Select bookmarks for re-check based on time since last check (oldest first)
- Target cadence: every bookmark re-checked roughly every 3 months
- Only perform Layer 1 fetch (HTTP status + basic metadata) for re-checks, not full re-enrichment
- If a previously-alive bookmark is now dead: update staleness status, flag for review
- If a previously-dead bookmark is now alive: update staleness status, clear the dead flag
- Log re-check results for observability
- Respect the same rate-limiting and politeness rules as Module 3

### Module 15: CDK Infrastructure Stack

**Purpose**: Define all AWS infrastructure as code using AWS CDK (Python).

**Requirements**:
- DynamoDB table: URL as partition key, point-in-time recovery enabled, on-demand capacity
- S3 bucket: for cached page text, with lifecycle policy (transition to Infrequent Access after 90 days)
- S3 bucket: for static web UI assets (HTML/CSS/JS)
- CloudFront distribution: serving the web UI bucket with HTTPS
- Lambda functions: one per API endpoint group (search, CRUD, sync, enrich, stats, submit, staleness review)
- Lambda layer: shared dependencies (requests, beautifulsoup4, anthropic SDK, etc.)
- API Gateway REST API: routes mapped to Lambda functions, API key authentication enabled
- OpenSearch Serverless collection: vector search configuration for bookmark embeddings
- EventBridge rule: scheduled trigger for re-enrichment Lambda (Module 14)
- IAM roles: least-privilege for each Lambda function
- Stack outputs: API Gateway URL, API key, CloudFront URL, S3 bucket names
- All resource names prefixed with a configurable project name to avoid collisions

### Module 16: Deployment Script

**Purpose**: Build, package, and deploy the full application stack.

**Requirements**:
- Install Python dependencies and create Lambda deployment packages
- Run `cdk synth` to validate the stack
- Run `cdk deploy` with confirmation bypass for CI usage
- After deploy: extract stack outputs (API URL, API key, CloudFront URL)
- Generate the bookmarklet JavaScript snippet using the deployed API URL and key
- Print a post-deploy summary with all endpoints and the bookmarklet code
- Support a `--dry-run` flag that validates without deploying
- Support a `--destroy` flag to tear down the stack

### Module 17: README

**Purpose**: Project documentation covering setup, deployment, and usage.

**Requirements**:
- Project overview: what the system does, architecture summary
- Prerequisites: AWS account, Google Cloud service account, Anthropic API key, CDK bootstrap
- Setup instructions: clone, install dependencies, configure credentials
- Deployment: how to run the deployment script, what to expect
- Usage: CLI commands with examples, bookmarklet installation, web UI URL
- Configuration: environment variables, batch sizes, rate limits, re-enrichment schedule
- Cost: expected monthly cost at rest, how to monitor enrichment spend
- Troubleshooting: common issues (Lambda timeouts, Sheets auth, enrichment failures)

---

## PDD Artifact Mapping

### PDD-Generated (prompt files → code)

Each module gets a PDD prompt file and is generated/maintained through the PDD workflow. See [TECH-STACK.md](TECH-STACK.md#directory-layout) for the full directory tree.

| Module | Prompt | Output |
|--------|--------|--------|
| 1. Sheets Connector | `prompts/core/sheets_connector_python.prompt` | `src/core/sheets_connector.py` |
| 2. Storage Layer | `prompts/core/storage_layer_python.prompt` | `src/core/storage_layer.py` |
| 3. URL Fetcher | `prompts/enrichment/url_fetcher_python.prompt` | `src/enrichment/url_fetcher.py` |
| 4. Metadata Extractor | `prompts/enrichment/metadata_extractor_python.prompt` | `src/enrichment/metadata_extractor.py` |
| 5. AI Enrichment | `prompts/enrichment/ai_enrichment_python.prompt` | `src/enrichment/ai_enrichment.py` |
| 6. Tag Normalizer | `prompts/enrichment/tag_normalizer_python.prompt` | `src/enrichment/tag_normalizer.py` |
| 7. Duplicate Detector | `prompts/enrichment/duplicate_detector_python.prompt` | `src/enrichment/duplicate_detector.py` |
| 8. Search Engine | `prompts/search/search_engine_python.prompt` | `src/search/search_engine.py` |
| 9. API Layer | `prompts/api/api_layer_python.prompt` | `src/api/api_layer.py` |
| 10. CLI Client | `prompts/cli/cli_client_python.prompt` | `src/cli/cli_client.py` |
| 11. Web UI | `prompts/web/web_ui_javascript.prompt` | `web/index.html`, `web/app.js`, `web/style.css` |
| 12. Bookmark Submission | `prompts/api/bookmark_submission_python.prompt` | `src/api/bookmark_submission.py` |
| 13. Staleness Review | `prompts/api/staleness_review_python.prompt` | `src/api/staleness_review.py` |
| 14. Re-enrichment Scheduler | `prompts/api/reenrichment_scheduler_python.prompt` | `src/api/reenrichment_scheduler.py` |
| 15. CDK Stack | `prompts/infra/cdk_stack_python.prompt` | `infra/cdk_stack.py` |
| 16. Deployment Script | `prompts/infra/deploy_script_bash.prompt` | `infra/deploy.sh` |
| 17. README | `prompts/docs/readme_markdown.prompt` | `README.md` |

### Shared Context (hand-written, included by all prompts)

| File | Purpose |
|------|---------|
| `context/context.prompt` | Project-wide coding conventions, patterns, and module dependency rules |
| `context/test.prompt` | Test framework, structure, mocking strategy, and assertion conventions |

All prompts include these via `<include>context/context.prompt</include>`. Test generation prompts additionally include `<include>context/test.prompt</include>`.

### Hand-Written (not PDD-generated)

These artifacts are configuration or one-time setup, not suitable for PDD's regeneration model:

| Artifact | Reason |
|----------|--------|
| `.pddrc` | PDD project config — written once during `pdd init` |
| `architecture.json` | Generated from PRD by `pdd`, then maintained alongside prompts |
| `.github/workflows/deploy.yml` | CI/CD YAML — static config, rarely changes, poor prompt-to-code ratio |
| `pyproject.toml` | Dependency list — updated manually as modules evolve |
| Tag synonym map (JSON/YAML) | Curated data file, maintained by user over time |

### Manual One-Time Setup

See [TECH-STACK.md](TECH-STACK.md#manual-one-time-setup-outside-the-codebase) for the full list (AWS account, Google Cloud SA, Anthropic key, CDK bootstrap, Sheets sharing).

---

## Phasing

### Phase 1: Foundation + Import + Enrich

**Modules**: 15 (CDK Stack), 16 (Deployment Script), 17 (README), 1 (Sheets Connector), 2 (Storage Layer), 3 (URL Fetcher), 4 (Metadata Extractor), 5 (AI Enrichment), 6 (Tag Normalizer), 7 (Duplicate Detector)

**Outcome**: Infrastructure deployed. All bookmarks imported into DynamoDB with normalized data. Enrichment pipeline runs progressively — fetch URLs, extract metadata, cache page text, generate AI summaries, normalize tags, flag duplicates and dead links. The collection is clean, enriched, and queryable via storage layer APIs.

**Key behaviors**:
- Enrichment is idempotent: re-running skips already-enriched bookmarks
- Enrichment is resumable: can stop and restart without data loss
- Progress is observable: can query how many bookmarks are at each enrichment stage
- Cost is controllable: can limit how many AI enrichments run per invocation

**Validation gate**: Before running full enrichment, validate on a sample of ~50 bookmarks. Review AI summaries, tag suggestions, and cost per bookmark. Adjust prompts/parameters before committing to the full ~9,000. Budget: up to $100 for the full initial enrichment pass.

### Phase 2: Search + API

**Modules**: 8 (Search Engine), 9 (API Layer), 12 (Bookmark Submission)

**Outcome**: Full semantic + faceted search over enriched bookmarks. API is live and serving search results. Embeddings generated for all bookmarks with sufficient content. New bookmarks can be submitted via API/bookmarklet.

### Phase 3: Interfaces

**Modules**: 10 (CLI Client), 11 (Web UI), 13 (Staleness Review Workflow)

**Outcome**: Both CLI and web UI are operational, calling the API. Users can search, browse, curate, review duplicates and dead links, and manage tags through either interface.

### Phase 4: Automation

**Modules**: 14 (Re-enrichment Scheduler)

**Outcome**: Bookmarks are automatically re-checked for staleness on a staggered schedule (~every 3 months per bookmark). Dead links are flagged for review. The system is fully self-maintaining.

---

## Non-Functional Requirements

- **Cost efficiency**: The system should cost <$10/month at rest (no active usage). Enrichment costs (AI API calls) are the main variable — the system must track and report these.
- **Cold start tolerance**: Lambda cold starts are acceptable. This is a personal tool, not a latency-sensitive production service.
- **Data safety**: All bookmark data must be backed up. DynamoDB point-in-time recovery enabled. Google Sheets remains a backup copy of the original data.
- **Idempotency**: All enrichment and import operations must be safely re-runnable.
- **Observability**: CloudWatch logs for all Lambda functions. Enrichment progress queryable via API.

---

## Resolved Decisions

1. **Embedding model**: Amazon Titan Embeddings. All-AWS, zero extra vendor, adequate quality for personal bookmark search. Functionally similar to alternatives for this scale/use case.
2. **Enrichment cost budget**: Up to $100 for initial full enrichment of ~9,000 bookmarks. Validate on a ~50-bookmark sample first to calibrate cost and quality.
3. **Bookmark submission going forward**: Google Sheets is read-only (historical import only). New bookmarks submitted via browser bookmarklet → API Gateway endpoint. The bookmarklet captures URL + page title with one click, zero maintenance.
4. **Stale bookmark policy**: Flag dead links for review. Phase 3 adds a staleness review workflow where the user can individually decide: keep, delete, replace with archive.org URL, or skip.
5. **Re-enrichment cadence**: Staggered re-checks via scheduled Lambda. Each bookmark re-checked roughly every 3 months. Oldest-first selection. Only HTTP status re-check, not full re-enrichment.
