# ATX Arxion flow templates: AI DevSecOps workflows for CVE remediation, code review and dependency upgrades

Ready-made workflows for **[ATX Arxion](https://atxinstitute.com/products/atx-arxion)**, the self-hosted AI coding agent workbench for automated CVE remediation, security fixes and dependency upgrades. Each template is one `.atxflow` file: the flow (blocks, settings, connections) and the prompts its agents use, with a checksum.

Every run of these flows happens on infrastructure you run – your Azure, AWS or Google Cloud tenant, your data centre or a desktop. Agents work in isolated Git worktrees and must pass guardians and gates: a fix is kept only when the scanner re-run and the tests prove it, and a fix that adds `// nosemgrep` or deletes a test is rolled back.

- Product: https://atxinstitute.com/products/atx-arxion
- Templates page: https://atxinstitute.com/products/atx-arxion/templates
- Download ATX Arxion: https://atxinstitute.com/products/atx-arxion/download
- Handbook: https://atxinstitute.com/products/atx-arxion/handbook

## Use a template

1. [Download ATX Arxion](https://atxinstitute.com/products/atx-arxion/download) (Windows; Linux, macOS and the server image are available on request).
2. Clone this repository or download one `.atxflow` file:

   ```bash
   git clone https://github.com/ATXInstitute/atx-arxion-flow-templates.git
   ```

3. In ATX Arxion open **Flows > Import flow > From a file**, review the blocks, prompts and what the flow refers to by name (AI providers, MCP servers, buckets), and import it as a draft. Schedules stay off until someone switches them on.

The same templates are also offered inside the app under **Import flow > Template library**.

## Templates

Most of these files need ATX Arxion **1.3.0** or later. The three templates under *Database access* need **1.4.0**: their blocks are new in that version. An older app names the version a template needs and does not import it.

### Security: CVE remediation, SAST, secrets and DAST

| Template | What it does |
|---|---|
| [Application pentest and fix](templates/app-pentest.atxflow) | Starts the application with its services from compose.yaml on this computer (a throw-away copy, never a shared or production site), smoke-tests it, attacks it with an OWASP ZAP active scan and scans the code, secrets and dependencies. A read-only analyst links what the attack found to the code. Then the findings are fixed one by one, worst first: after each fix the app is rebuilt and attacked again, and the fix is kept only when the finding is gone, the tests pass and nothing new appears. At the |
| [Scan and alert](templates/scan-and-alert.atxflow) | Every night: the built-in secret scan; if anything is found, tell the team in Teams, otherwise write an all-clear report. Add Static analysis (Semgrep) or Dependency audit next to it. No AI needed. |
| [Security hardening loop](templates/security-loop.atxflow) | Nightly scans, then fixes the findings one by one, worst first: each fix is proven by a re-scan and the tests, committed on its own, or rolled back and retried. What cannot be fixed gets a ticket (one per finding, never twice). |
| [Security triage](templates/security-triage.atxflow) | Weekly: scans, marks exploited CVEs, and a read-only agent judges each finding from the code. Confident false positives (never critical, never exploited) become proposed suppressions in .atxicode/security.json, with a reason and an expiry - in effect only once a person approves and merges. |
| [Semgrep: fix findings automatically](templates/semgrep-autofix.atxflow) | Nightly Semgrep scan, then the findings are fixed one by one, worst first: rules that bring their own fix are applied without an agent, the rest goes to an agent. Each fix is proven by the tests and a Semgrep re-scan of what changed, committed on its own, or rolled back and retried. Your approval of the diff, then a pull request; a ticket for what stays open. |
| [Web security check](templates/web-scan.atxflow) | Every night: passive security checks of a running site (headers, cookies, CORS, TLS, exposed files); alert the team on high findings, otherwise an all-clear report. Sites other than localhost must be verified in Settings > Scan targets. |

### Database access: PostgreSQL row level security

| Template | What it does |
|---|---|
| [Access hardening loop](templates/access-hardening-loop.atxflow) | Every weekday night: builds a throw-away PostgreSQL database from the migrations and tries, as test users of two customers, to reach each other’s rows. Every high or critical way through is fixed on its own with a new migration; the same test decides whether the fix is kept. A person approves the migrations, then a pull request opens, and what could not be fixed becomes a ticket. Needs .atxicode/access.json and Docker or Podman. |
| [Access check on pull requests](templates/access-check-pr.atxflow) | For every pull request that changes SQL files: builds a throw-away PostgreSQL database with the proposed migrations and tries, as test users of two customers, to reach each other’s rows. When one gets through, the run fails and a comment on the pull request says where. No AI needed. Needs .atxicode/access.json and Docker or Podman. |
| [Access rules watch](templates/access-rules-watch.atxflow) | Every night: compares the access rules of a running PostgreSQL database (row level security, policies, rights, roles, functions that skip the policies) with the approved copy in the repository. When something changed, the team gets a message, and after a person approves the change a pull request updates the approved copy. The first run proposes the first copy. Reads no table data. No AI needed. Set the database connection. |

Set them up with the [handbook chapter on database access checks](https://atxinstitute.com/products/atx-arxion/handbook/database-access-checks). The first two need Docker or Podman on the server.

### Code review

| Template | What it does |
|---|---|
| [Address review comments](templates/address-review.atxflow) | Someone with write access comments "/atxicode fix" on a pull request: an agent works through the open review threads, the tests run, the change is pushed to the pull request and the threads it touched get an answer. Resolving stays with the reviewers. |
| [Code review](templates/code-review.atxflow) | On every pull request: a read-only reviewer comments with findings. |

### Delivery: issues, CI and pull requests

| Template | What it does |
|---|---|
| [Feature from issue](templates/feature-from-issue.atxflow) | Plan, human approval of the plan, implement with guardians, test, review, human approval of the diff, PR. |
| [Fix the failing CI](templates/fix-ci.atxflow) | When GitHub Actions or Azure Pipelines fails on a pull request: read the failing job’s log, reproduce it, fix the code until the tests pass, and push the fix to the pull request (a patch comment for forks). At most 3 ATX Arxion pushes per pull request. |
| [Local check, then CI](templates/local-then-ci.atxflow) | Before asking for a review: build and test on this computer, and only when that is green start the team’s CI pipeline (GitHub Actions workflow_dispatch or Azure Pipelines) on the branch and wait for its result. Set the pipeline and the branch. |
| [Nightly scan to issues](templates/scan-to-issues.atxflow) | Every working night: static analysis, secret scan and dependency audit; each new high or critical finding becomes an issue (once - an issue still open is not opened again). If a scan itself breaks, one issue says so. |
| [Ticket to merge](templates/ticket-to-merge.atxflow) | The whole cycle for one issue: plan, approve the plan, implement with guardians, test, review, approve the diff, open the pull request and move the issue to review, wait for a person to merge, then close the issue. When something fails, the issue gets a comment and the team a notification. |
| [Update pull request branch](templates/update-pull-request.atxflow) | Someone comments "/atxicode update" on a pull request: the newest target branch is merged in (no force push), an agent resolves any conflicts, the tests run, and the merge is pushed to the pull request. |

### Tests and code quality

| Template | What it does |
|---|---|
| [Close test gaps](templates/close-test-gaps.atxflow) | Someone comments "/atxicode tests" on a pull request: the tests run with coverage, an agent writes tests for the changed lines no test runs (test files only), the tests run again, and when enough of the change is covered the new tests are pushed to the pull request. |
| [Flaky test hunter](templates/flaky-test-hunter.atxflow) | Every night: the test suite runs five times on the default branch; tests that sometimes pass and sometimes fail are reported to the team (a report when there are none). No AI needed. |
| [Format and lint fix](templates/format-pull-request.atxflow) | Someone comments "/atxicode format" on a pull request: the formatters and linters the repository already uses run in fix mode and the result is pushed to the pull request. No AI needed. |

### Documentation and AGENTS.md

| Template | What it does |
|---|---|
| [Context keeper](templates/context-keeper.atxflow) | Every weekday morning: read what changed, update AGENTS.md / agent.md and docs, check that the documented commands still work and that only the managed sections changed, then open a draft PR. |
| [Documentation with screenshots](templates/documentation.atxflow) | On every release tag: fresh screenshots of the running app, an agent updates the AsciiDoc pages for what changed, the docs are checked and fixed until clean, then rendered to HTML, PDF and Markdown and proposed in a pull request. |

### Dependency upgrades and migrations

| Template | What it does |
|---|---|
| [Dependency upgrade](templates/dependency-upgrade.atxflow) | Every Monday: dependencies are raised to their newest minor and patch versions with the project’s own package manager, the tests run, and an agent fixes what the upgrade broke (up to 3 rounds) before a draft pull request with the new SBOM is opened. |
| [Migrate every module](templates/migrate-modules.atxflow) | Runs the "Migrate one module" flow (id migrate-module; create it first) for each module of the repository, two at a time: each module gets its own run, tests and pull request. The summary lists what succeeded, what failed and the pull requests. |
| [Migrate one module](templates/migrate-module.atxflow) | Started by "Migrate every module" with one module folder: an agent applies the migration described in docs/migration.md to that module only, the tests run, and a draft pull request is opened for the module. |

### Releases and supply chain

| Template | What it does |
|---|---|
| [Container check](templates/container-check.atxflow) | Before shipping an image: the configuration scan (Dockerfile, Kubernetes, Terraform, workflows) and the licence report, the tests, then the image is built on this computer with Docker or Podman. |
| [Release](templates/release.atxflow) | Release the default branch: tests must be green, the next version and release notes come from the commits since the last tag, the SBOM and the licence report are made, a release manager approves, and the release is tagged (a GitHub release or an Azure Repos tag). An evidence pack keeps everything for audits. |
| [Release with changelog](templates/release-with-changelog.atxflow) | The version and the changelog go into the repository first: the next version is written to the version files and CHANGELOG.md, a pull request carries it, and once a person merges it the merge commit is tagged and the image built with that version. Evidence pack at the end. |

### Deployments

| Template | What it does |
|---|---|
| [Deploy to dev and check](templates/deploy-dev.atxflow) | Tests green, the image built with the commit as tag, deployed to the dev cluster with Helm, and checked: when the health endpoint does not answer, Helm rolls back to the previous revision. Set the chart, context, namespace and URL. |
| [Production deploy with change](templates/deploy-production.atxflow) | Production under change control: no deploy during a freeze, an evidence pack of the release, a ServiceNow change request with it attached and approved by change management, a release manager’s go, the Helm deploy, the health check (rolled back when unhealthy), and the change closed as successful - or unsuccessful, with the reason, when anything fails. |
| [Test in a fresh environment](templates/test-environment.atxflow) | Starts the application with its database and services from compose.yaml on this computer, runs the Playwright tests and a passive web security scan against it, and removes it again when the run ends - also when something failed. |

### Operate: risk, performance, incidents

| Template | What it does |
|---|---|
| [Incident to fix](templates/incident-to-fix.atxflow) | Every 15 minutes in working hours: takes the most urgent open incident of your group in ServiceNow that nobody has taken, gives the agent the incident and the error lines from the logs, lets it find the cause and fix it with a test, and after a person approves the diff opens a pull request and notes it on the incident. When it cannot, the incident is handed back with the reason. No incident: the run ends quietly. |
| [Performance check](templates/performance-check.atxflow) | Starts the application with its services (compose.yaml) on this computer, puts load on it, and fails when the 95th percentile, the errors, or the slowdown against the saved baseline (.atxicode/perf/home.json) are too high. The environment is removed afterwards. |
| [Risk-aware review](templates/risk-review.atxflow) | For every pull request: the change impact (owners from CODEOWNERS, modules, risk score and its reasons) goes to the reviewer with the diff. High-risk changes wait for a tech lead before the review is posted, so a person sees them first. |
| [Watch a release](templates/release-watch.atxflow) | After a deployment: waits a few minutes, then checks the error rate in Prometheus and the error lines in Loki. When the error rate is above 1%, the team is told and an issue with the evidence is opened. Start it from a deploy flow with Call flow, or by hand. |

### Java projects

| Template | What it does |
|---|---|
| [Java in containers: build, test, end-to-end](templates/java-container.atxflow) | The Maven build and unit tests run in a throw-away Maven container (Docker or Podman): no JDK on the machine, nothing but the worktree and the package cache mounted. Playwright then tests the built jar. Needs a container engine. |
| [Java: build and end-to-end test](templates/java-e2e.atxflow) | Maven build and unit tests, then Playwright against the running app (started on a free port and stopped afterwards). Tells the team when anything fails. No AI needed; needs a JDK. |
| [Java: fix until green, then pull request](templates/java-fix-to-pr.atxflow) | Build, unit and end-to-end tests; while anything fails an agent fixes the application (not the tests) and everything runs again. When green: quality gate, your approval of the diff, then a pull request. |

### Starting points

| Template | What it does |
|---|---|
| [Blank flow](templates/blank.atxflow) | A manual trigger to start from. |
| [Build and test](templates/build-and-test.atxflow) | Run build or lint, then the tests, in an isolated worktree; quality gate and a report. Runs today, no AI needed. |
## Good to know

- Templates carry no credentials. Model providers, Git hosts, vaults and MCP servers are set up on your side.
- Flows that use Semgrep, osv-scanner, gitleaks, Trivy, OWASP ZAP or Playwright need those tools (or Docker/Podman for the container sandbox) where the run executes.
- Every feature is free for 183 days; after that some templates need a paid edition. See [pricing and editions](https://atxinstitute.com/products/atx-arxion/pricing).
- Editing the flow or its prompts by hand makes the import warn that the checksum no longer matches. Change the flow in ATX Arxion and export it again (Flows > Export).
- `templates/index.json` is a template library index (`atxicode.template-library/v1`). Host this folder on your intranet and point `ATXICODE_TEMPLATE_LIBRARY_URL` at its `index.json` to offer your own approved library.

## Related guides

- [Test PostgreSQL row level security with two customers](https://atxinstitute.com/products/atx-arxion/postgresql-row-level-security-testing)
- [Stop AI agents from disabling row level security](https://atxinstitute.com/products/atx-arxion/stop-ai-agents-disabling-row-level-security)
- [Stop AI coding agents from adding nosemgrep or deleting tests](https://atxinstitute.com/products/atx-arxion/stop-ai-coding-agents-cheating)
- [Nightly CVE scan and fix](https://atxinstitute.com/products/atx-arxion/use-cases/nightly-cve-scan-and-fix)
- [Automated dependency upgrades and code migrations](https://atxinstitute.com/products/atx-arxion/automated-dependency-upgrades-and-migrations)
- [ATX Arxion vs Claude Code](https://atxinstitute.com/products/atx-arxion/vs-claude-code) · [vs OpenAI Codex](https://atxinstitute.com/products/atx-arxion/vs-openai-codex) · [vs GitHub Copilot](https://atxinstitute.com/products/atx-arxion/vs-github-copilot) · [vs Cursor](https://atxinstitute.com/products/atx-arxion/vs-cursor)

## Licence

The template files in this repository are released under the MIT licence (see [LICENSE](LICENSE)). ATX Arxion itself is licensed separately: see https://atxinstitute.com/products/atx-arxion/pricing.

ATX Arxion is built by [ATX Institute](https://atxinstitute.com), an EU-based software company.
