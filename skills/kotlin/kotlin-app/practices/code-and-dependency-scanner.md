# Code and dependency scanner

Guidance for scanning dependencies for known vulnerabilities and publishing the findings to the code host's security dashboard. The rules apply whatever tool is used. Tools are listed as options at the end. To add an alternative tool, add another subsection under Options.

## Rules

Triage flow:

```mermaid
flowchart TD
    A[Scan finds a vulnerability] --> B{Fix available?}
    B -->|yes| C[Upgrade the dependency]
    B -->|no| D{Reachable in our code?}
    D -->|yes| E[Mitigate or replace the dependency]
    D -->|no / false positive| F[Suppress with reason, ticket and review date]
    C --> G[Re-scan]
    E --> G
    F --> G
```

- MUST fail the build on High or Critical findings (CVSS 7.0 or higher) in shipped dependencies. Test and build-tool dependencies are out of scope for the gate.
- MUST run in CI on a schedule and on dependency changes. Do not wire it into the local default build.
- MUST keep the vulnerability database API key in the CI secret store. Never commit it.
- MUST cache or mirror the vulnerability database.
- MUST keep suppressions in one committed file with reason, ticket and expiry or review date, and fail on unused suppressions.
- MUST publish the report as a CI artifact.
- MUST also publish findings in a machine-readable format to the code host's security dashboard, so alerts are tracked, deduplicated and visible on change reviews. The artifact alone is not enough.
- MUST NOT suppress a finding only because it is inconvenient.

Preferable (no config kept): scheduled weekly run, lenient threshold lowered over time, read the HTML report by hand, dependency-update bot.

## Options

### OWASP Dependency-Check

Versions were the latest release when written (2026-12). Re-check before use. `TODO` marks anything not verified against official docs. Prefer a version catalog; snippets inline versions for readability.

Docs: [Gradle plugin](https://dependency-check.github.io/DependencyCheck/dependency-check-gradle/index.html), [configuration](https://dependency-check.github.io/DependencyCheck/dependency-check-gradle/configuration.html).

The first run downloads the NVD and can take 5 to 20 minutes. After that, running at least once every seven days keeps updates to seconds. The project recommends mirroring the NVD for any operational use.

#### Choosing a setup

| Option | What | Where |
|--------|------|-------|
| Preferable | Run `./gradlew dependencyCheckAnalyze` on a schedule and read the HTML report. Plugin defaults (never fails the build). | No configuration kept here. |
| Best practice | Gate the build at High severity, use an API key from secrets, keep suppressions in a reviewed file. | Config below. |

#### Best practice configuration

Apply the plugin in the root project. For a multi-module build, use `dependencyCheckAggregate`.

```kotlin
plugins {
    id("org.owasp.dependencycheck") version "13.1.0"
}

dependencyCheck {
    failBuildOnCVSS = 7.0f                        // High and Critical fail the build
    failOnError = true                            // default; do not turn a broken scan into a pass
    formats = listOf("HTML", "SARIF")             // human and machine readable
    suppressionFile = "$rootDir/config/dependency-check/suppressions.xml"
    failBuildOnUnusedSuppressionRule = true       // keep the suppression file clean
    nvd {
        apiKey = providers.environmentVariable("NVD_API_KEY").orNull
    }
}
```

`config/dependency-check/suppressions.xml` entry format, one `<suppress>` per finding, each with a `<notes>` block holding the reason, ticket and review date:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<suppressions xmlns="https://jeremylong.github.io/DependencyCheck/dependency-suppression.1.3.xsd">
  <suppress until="2027-06-30Z">
    <notes>Reason. Ticket: PROJ-123. Review by 2027-06-30.</notes>
    <cve>CVE-0000-00000</cve>
  </suppress>
</suppressions>
```

| Practice rule | How |
|---------------|-----|
| Scan only shipped dependencies | `skipTestGroups` is `true` by default. Also limit `scanConfigurations` to the runtime configurations (for example the release runtime classpath on Android; TODO verify configuration names). |
| CI scan | `./gradlew dependencyCheckAnalyze` (or `dependencyCheckAggregate`) as its own CI job, scheduled and on dependency changes. Do not wire it into `check`. |
| API key | Set `NVD_API_KEY` as a CI secret. Request a key at the NVD site. |
| Cache or mirror the database | Cache the plugin data directory between CI runs. For many pipelines, mirror the NVD and set `nvd.datafeedUrl`. |
| Report artifact | Upload `build/reports` from the CI job. |

Use `suppressionFile` with `until` dates so a suppression expires and forces a re-review.

#### Publish SARIF to GitHub code scanning

Docs: [uploading a SARIF file](https://docs.github.com/en/code-security/code-scanning/integrating-with-code-scanning/uploading-a-sarif-file-to-github), [upload-sarif action](https://github.com/github/codeql-action/tree/main/upload-sarif).

The best practice configuration above already writes SARIF. The plugin writes it next to the HTML report (expected `build/reports/dependency-check-report.sarif`; TODO verify). Upload it from GitHub Actions:

```yaml
name: dependency-check
on:
  schedule:
    - cron: '0 3 * * 1'
  pull_request:
    paths: ['**/*.gradle.kts', 'gradle/libs.versions.toml']

permissions:
  contents: read

jobs:
  scan:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write   # required to upload SARIF
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: '21'
      - uses: gradle/actions/setup-gradle@v6
      - run: ./gradlew dependencyCheckAnalyze
        env:
          NVD_API_KEY: ${{ secrets.NVD_API_KEY }}
      - uses: github/codeql-action/upload-sarif@v4
        if: always()           # upload even when the CVSS gate fails the build
        with:
          sarif_file: build/reports/dependency-check-report.sarif
          category: dependency-check
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: dependency-check-report
          path: build/reports
```

- `if: always()` is needed because the CVSS gate fails the Analyze step, and the upload would be skipped otherwise.
- Keep `category` fixed and unique per scan, so results from different scans are not mixed or overwritten.
- Private repositories need GitHub Advanced Security (code scanning) enabled. Public repositories do not.
- Pull requests from forks get a read-only token, so the upload fails there. Skip the upload step for forks (for example `if: always() && github.event.pull_request.head.repo.fork != true`) and keep the artifact.
- Pin action versions (the majors above were the latest when written, 2026-12; TODO verify the inputs against the action docs before relying on them). For stricter supply-chain control, pin to a commit SHA.
- For a multi-module build using `dependencyCheckAggregate`, upload the single aggregate SARIF file.
