# GitLabCoverageExtension

**English** | [简体中文](README.zh-CN.md)

GitLabCoverageExtension is a Manifest V3 Chrome extension for GitLab Merge Request Coverage in CodeCoverageHub. It displays server-verified Line-level Code Coverage for iOS (LLVM) and Android (JaCoCo) in supported MR diffs.

It presents Diff Coverage from runtime testing, including real-device and manual QA sessions. SDKs collect execution evidence and CodeCoverageServer performs analysis; the extension validates page and line identity before rendering the results.

**A Chrome extension displaying CodeCoverageHub line coverage in GitLab MRs.**

This project is a presentation component of [CodeCoverageHub](https://github.com/cx-z/CodeCoverageHub/blob/main/README.md). It reads iOS and Android coverage from [CodeCoverageServer](https://github.com/cx-z/CodeCoverageServer/blob/main/README.md) and annotates changed lines on supported GitLab Merge Request diff pages. It uses Manifest V3 with no framework, bundler, remote executable code, or third-party runtime dependency.

## Relationship to Hub and the server

| Project | Responsibility |
| --- | --- |
| [CodeCoverageHub](https://github.com/cx-z/CodeCoverageHub/blob/main/README.md) | Platform introduction, architecture, and integration navigation |
| [CodeCoverageServer](https://github.com/cx-z/CodeCoverageServer/blob/main/README.md) | Project registration, Build / Run receipt, analysis, MR identity validation, and coverage source of truth |
| GitLabCoverageExtension (this repository) | Validate applicability to the current page, read and display server results |
| [LLVMCoverageKit](https://github.com/cx-z/LLVMCoverageKit/blob/main/README.md) / [JaCoCoCoverageKit](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/README.md) | Collect coverage in test packages and upload it to the server |

```mermaid
flowchart LR
    SDK["LLVM / JaCoCo SDK"] -->|"Upload Run"| Server["CodeCoverageServer"]
    Build["Build tools"] -->|"Register Build"| Server
    Server -->|"Read-only coverage reports"| Extension["GitLabCoverageExtension"]
    GitLab["GitLab MR diff"] -->|"Page version and row identity"| Extension
    Extension --> View["Line annotations and summary"]
```

The extension does not collect, calculate, or guess coverage, create Cycles, upload Builds / Runs, trigger analysis, or write to GitLab. The server is the sole source of coverage truth. Both mobile platforms use one extension, service address, and `/cycles/` report site.

## Requirements

- Google Chrome 102+, Manifest V3.
- GitLab served from an HTTPS origin on the default port 443; custom HTTPS ports are unsupported.
- A compatible CodeCoverageServer deployment supporting API v1 and MR resolver schema 2, with anonymous read-only report access enabled for extension endpoints.
- An application project registered in that service, matching Cycle / Build / Run inputs, and an applicable report.

Users need no GitLab or Coverage Token. The extension derives the GitLab origin from the current page; the only setting is the Coverage server URL. Installing the extension, passing a health check, or restarting the service does not register projects or generate reports. Resolve `project_not_registered` on the server.

## Installation

1. Obtain the extension from [Releases](https://github.com/cx-z/GitLabCoverageExtension/releases), a source archive, or Git clone.
2. Open `chrome://extensions` in Chrome and enable **Developer mode**.
3. Select **Load unpacked** and choose the repository or extracted directory containing `manifest.json`.
4. Open settings, enter the service address, and grant access to the service and GitLab origin when prompted.
5. Reload open MR pages. After updating source, click **Reload** on the extension card.

Source installation needs no additional build or package dependencies.

### Internal pre-authorized build

An internal build can include the deployment's GitLab and service origins:

```bash
IOSCOVERAGE_GITLAB_ORIGIN=https://git.example.com \
IOSCOVERAGE_SERVER_ORIGIN=http://coverage.intra.example.com:8765 \
./scripts/make-company-build.sh
```

Load the generated `dist/company` as an unpacked extension. It uses the supplied service origin for both its default URL and permissions. If a URL is already saved, use **Restore default** and save to switch. Do not commit generated internal configuration or build output to the public repository.

## Configuration and usage

Open settings through the toolbar icon or extension details and enter **Coverage server URL**. The default `http://127.0.0.1:8765` is for a service on the same computer; use a reachable intranet address for another machine.

With a GitLab MR tab open, **Save and authorize** and **Test connection** request access to that GitLab origin and the Coverage service together. Once authorized, the content script is enabled automatically. Test connection checks only the public health endpoint, not report readiness. Internal pre-authorized builds can preset required origins.

Open the latest MR diff. The following routes and inline / side-by-side layouts are supported:

```text
/group/project/merge_requests/42/diffs
/group/project/-/merge_requests/42/diffs
```

MR overview, commits, repository pages, historical diffs, extra suffixes, and look-alike routes are not annotated. Closed or merged MRs can still show existing applicable coverage on their latest diff; Cycle creation and background branch synchronization continue to require an opened MR.

## Coverage states

| State | Marker | Meaning |
| --- | --- | --- |
| `covered` | Green `✓` | The line is measurable and has applicable coverage evidence |
| `uncovered` | Red `×` | No complete applicable hit exists, including definite new or modified code |
| `not_measurable` | Gray `·` | The line has no measurable coverage region |
| `unknown` | Orange `?` | The server cannot determine the state reliably |

Markers include accessible labels and evidence sources: `current_build`, `historical_inheritance`, `mixed`, or `none`. Not measurable and unknown are not counted as uncovered. Schema 2 `partially_covered: true` stays red and in the uncovered filter, with a partially covered label.

Summaries and uncovered filters use complete server counts; viewport loading does not change coverage totals. The unannotated-files count describes report files whose line annotations have not been successfully applied. When a valid percentage is supplied, the extension checks `covered / (covered + uncovered)`; zero denominators produce no percentage. The current companion server returns category-only counts and a null percentage for non-strict mapped extension responses, while Cycle Web separately shows the current MR ratio.

## Page identity and historical coverage

Schema 2 binds the active latest-version link's `diff_id` to the registered MR version and its base / start / head refs. Each actual row's structured `data-position` must match those refs, its exact new path, and line number. Missing, stale, or mismatched identity prevents annotation. The coordinate key is:

```text
(repo_relative_path, new_line_number)
```

The server maps valid Build evidence onto the current MR: it retains proven unchanged-line hits, follows line movement, marks definite new or modified code uncovered, and keeps unverifiable source or coordinates unknown. Copying identical text alone cannot borrow historical coverage. The extension displays these decisions without recalculating inheritance.

Formal Build reports and MR projections are presented separately. Valid independent Build evidence can update applicable MR lines while a formal current-Build report is unavailable. Caches and tab authorization bind Cycle, generation, presentation, file, and page identity. Rejected or stale responses clear relevant markers; late responses cannot overwrite newer authorization. Metadata refreshes continue while the page is visible, even after a successful report.

New content scripts request schema 2 and refuse annotations from incompatible servers. They never reinterpret an old schema 1 report as mapped current MR evidence.

## Server interfaces and compatibility

Follow the [CodeCoverageServer guide](https://github.com/cx-z/CodeCoverageServer/blob/main/README.md) for deployment. The extension requires `"anonymous_read": true` in `config/server.json` and calls only these fixed read-only endpoints; the resolver uses POST without changing state:

```text
GET  /health
POST /api/v1/integrations/gitlab/merge-request-coverage/resolve
GET  /api/v1/cycles/<cycle_id>/report
GET  /api/v1/cycles/<cycle_id>/report/files/<file_id>
```

Summary requests contain `schema_version`, current `mr_url`, and page-selected `page_version`. File requests add issued `presentation_id` and `file_id`. The server uses its own GitLab credential to validate the registered host, project path, MR IID, version, and refs, returning `can_annotate`, `should_poll`, complete counts, and file identities. Chrome must be able to reach the service. Plain HTTP is only for loopback or trusted intranets.

Optional Android `X-Coverage-Engine` / `X-Coverage-Variant` response headers label the engine and variant without changing resolver identity structure or row validation. MR resolver / presentation schema 2 and formal report schema 1 are different protocol layers.

GitLab compatibility depends on DOM structure, not a claimed release range. If the UI cannot be recognized uniquely, the extension shows unsupported status and adds no markers. Firefox, Safari, and other Chromium browsers are not currently tested or supported.

## Privacy and permissions

| Permission | Purpose |
| --- | --- |
| `storage` | Store the service address and authorized GitLab origins |
| `scripting` | Register content scripts for authorized origins |
| `tabs` | Read tab URLs to identify MR pages during authorization |
| Optional HTTPS host access | Connect to an authorized GitLab origin |
| Optional HTTP / HTTPS host access | Connect to the exact service origin entered by the user |

Internal builds additionally declare static `host_permissions` for preset origins. The extension has no Cookie, `webRequest`, browsing-history, or GitLab write permission, and stores or sends no operator Token. Content scripts cannot request arbitrary URLs; the Service Worker accesses only fixed report endpoints.

There is no analytics, telemetry, advertising, or third-party data service. The extension reads only required MR routes, repository-relative paths, and new-side line numbers. It does not collect or transmit GitLab source text. See [PRIVACY.md](PRIVACY.md) for the full statement.

## Development and troubleshooting

Run Node.js built-in tests from this repository root:

```bash
node --test tests/*.test.js
```

Tests use fictional GitLab fixtures without network access and cover routing, protocols, four states, exact row identity, lazy loading, generation changes, authorization, and asynchronous cancellation. Rendering is viewport-driven with at most four file requests in flight. Collapsed files are not expanded automatically, and unchanged markers and summaries are skipped.

Main modules: `src/background/` owns requests and tab authorization; `gitlab-url.js` and `gitlab-dom-adapter.js` identify pages; `coverage-renderer.js` and `file-annotations.js` own presentation and bounded scheduling; `src/shared/contracts.js` validates responses; `src/options/` handles settings and permissions. See [docs/dom-validation.md](docs/dom-validation.md) for DOM maintenance details.

Check the server first when no report exists or the project is unregistered. Report authorization, DOM, or marker issues in [this repository's Issues](https://github.com/cx-z/GitLabCoverageExtension/issues). Do not submit private page HTML, screenshots, application source, credentials, or runtime data. See the [Hub integration guide](https://github.com/cx-z/CodeCoverageHub/blob/main/docs/getting-started.en.md) for the platform workflow.

## License

[Apache License 2.0](LICENSE).
