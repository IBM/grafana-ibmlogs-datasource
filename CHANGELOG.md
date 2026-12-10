# Changelog

## 2.5.1

### Changes

- Fix dependency security advisories:
  - `websocket-driver` 0.8.3: CVE-2026-140000 through CVE-2026-140005,
    CVE-2026-144302, CVE-2026-144303
  - `ws` 8.23.1: CVE-2026-140009
  - `cross-spawn` 7.1.2: CVE-2026-137197, CVE-2026-137198, CVE-2026-137199
  - `dompurify` 3.5.1: CVE-2026-140391, CVE-2026-144292
  - `minimatch` 11.0.12: CVE-2026-118764, CVE-2026-140006,
    CVE-2026-140007, CVE-2026-140008
  - `react-router` 7.18.5: CVE-2026-139994, CVE-2026-139995,
    CVE-2026-139996
  - `terser` 5.51.4: CVE-2026-140012
  - `glob` 14.0.9: CVE-2026-137196, CVE-2026-144291 (the `glob@7` copy
    used by jest and eslint has no fix yet; dev tooling only)
  - `i18next` 26.4.2: CVE-2026-63402
- Update dependencies: `glob` 14, `joi` 18.3.2, `follow-redirects` 1.16.2
- Move the build toolchain to Node 24, and make failed release runs
  retryable

## 2.5.0

### Changes

- Make the query syntax configurable per query via a new dropdown in the
  query editor, so DataPrime queries can be used in addition to Lucene.
  Existing saved queries are unaffected and continue to default to
  `lucene` (#26)
- Show query failures (e.g. a syntax error) as an error on the panel,
  including the API's error message, instead of silently returning no data
- Run the query when the query text or limit field loses focus or Enter is
  pressed, instead of on every keystroke
- Add query editor tests

## 2.4.1

### Changes

- Remove the vulnerable `sprintf-js` (CVE-2026-97058) from the dev
  dependency tree by moving jest's coverage config loader onto
  `js-yaml` 4
- Update dependencies: `brace-expansion`, `dompurify` 3.4.16,
  `fast-uri` 3.1.8, `moment` 2.31.0, `serialize-javascript` 7.1.2,
  `source-map-js` 1.2.2
- Add an explicit permissions block to the compatibility check workflow

## 2.4.0

### Changes

- Make the log search tier (priority insights vs. archive) configurable
  per query via a new dropdown in the query editor, instead of always
  searching the `frequent_search` tier. Existing saved queries are
  unaffected and continue to default to `frequent_search`
- Fix a bug where concurrent queries with multiple targets in the same
  panel could have their `limit` values cross-contaminated

## 2.3.0

### Changes

- Fix "Save & test" failing with a fetch error: GET requests to the
  IBM Logs health check were incorrectly sent with a request body,
  which browsers reject for GET/HEAD methods
- Fix authentication failures (401/403) reporting a generic connection
  error instead of the intended "Authentication failed" message
- Add unit test coverage for the datasource connection test path
- Migrate to Grafana 13.2.1 and React 19 to resolve all `npm audit`
  vulnerabilities (previously 16, including 7 high severity); minimum
  supported Grafana version is now 11.0.0
- Replace the unmaintained Cypress end-to-end setup with Playwright

## 2.2.0

### Changes

- Add comprehensive error handling to datasource
- Automate release tagging from package.json version bump
- Update dependencies and bump node version
- Update GitHub Actions to current versions

## 2.1.0

### Changes

- Fix timestamp parsing
- Make level parsing functional

## 2.0.2

### Changes

- Automate release to include release notes

## 2.0.1

### Changes

- Automate the release process

## 2.0.0

### Changes

- Convert to IBM Logs API: this plugin now targets the IBM Logs
  service in IBM Cloud. With the deprecation and sunset of Mezmo in
  IBM Cloud the prior plugin was no longer needed for our use

## 1.0.3

### Changes

- Fixed to have working build instructions and `build.sh` to make the
  plugin load correctly in grafana environments.

- Final release of Mezmo based plugin

## 1.0.0

Initial release.
