# Gradebook monitoring

Use this runbook to check the local monitoring stack, interpret its panels,
and investigate an alert. First complete the
[README quick start](README.md#quick-start-with-docker-compose), including the
Grafana password in `.env`. Keep that checkout and its existing settings.
Run the commands below from its repository root.

This monitoring stack observes the local Compose application. It does not
scrape the public Render service or the kind cluster. Prometheus collects
`web:8000/metrics` every five seconds. Grafana queries Prometheus at
`http://prometheus:9090` through the Compose network. Dashboard, data-source,
and alert provisioning files live under `monitoring/`.

## Check the running stack

```powershell
docker compose ps
```

The output should list web, db, prometheus, and grafana as running, with web
and db healthy. If monitoring was stopped or its containers were removed, run:

```powershell
docker compose up -d --wait prometheus grafana
```

This starts the monitoring services and their dependencies using the existing
settings and volumes. For initial setup or an application rebuild, use the README.

1. Open [Prometheus targets](http://127.0.0.1:9090/targets). The `gradebook`
   target should be UP, meaning its latest metrics scrape succeeded.
2. Open [Grafana](http://127.0.0.1:3000) and sign in as `admin` with
   `GRADEBOOK_GRAFANA_PASSWORD` from your original `.env` setup.
3. Open Dashboards → Gradebook → Gradebook Overview and select Last 15 minutes.
4. Generate traffic using the command under [metrics and panels](#metrics-and-panels).
   Allow about a minute for the rate window to populate, then check for a
   visible request-rate increase, latency data, and 0% server errors.

If a page does not load, check `docker compose logs --tail 100 prometheus grafana`.
If the target is DOWN, follow [respond to an alert](#respond-to-an-alert).

The named volumes preserve Prometheus history and Grafana configuration.
Grafana's admin password setting initializes the account on first startup.
Changing it later in `.env` does not reset the existing account's password.
Update dashboard JSON in Git, then restart Grafana or wait for provisioning
to reload it.

## Metrics and panels

`flask_http_request_total` counts responses, with method, route template,
and status labels. Its rate includes operational probe traffic, while
requests for `/metrics` are excluded. The duration histogram measures the
app's request processing time. It excludes network time to the browser.
`gradebook_build_info` exposes the configured application version.

The versioned [dashboard JSON](monitoring/grafana/dashboards/gradebook-overview.json)
contains these exact PromQL expressions:

| Panel | PromQL |
|---|---|
| Target UP | `up{job="gradebook"}` |
| App version | `gradebook_build_info{job="gradebook"}` |
| Request rate | `sum(rate(flask_http_request_total{job="gradebook"}[1m]))` |
| 5xx ratio | `(sum(rate(flask_http_request_total{job="gradebook",status=~"5.."}[1m])) or vector(0)) / clamp_min(sum(rate(flask_http_request_total{job="gradebook"}[1m])), 1e-9)` |
| Overall p95 | `histogram_quantile(0.95, sum by (le) (rate(flask_http_request_duration_seconds_bucket{job="gradebook"}[1m])))` |
| Login page p95 | `histogram_quantile(0.95, sum by (le) (rate(flask_http_request_duration_seconds_bucket{job="gradebook",path="/auth/login",method="GET"}[1m])))` |

UP answers whether scraping works. Request rate shows traffic volume.
The 5xx ratio shows server failures as a fraction of responses. Overall p95
estimates the time within which 95% of measured requests completed. The
route-specific p95 isolates the login form, and the version identifies the
running build. A histogram estimates percentiles from buckets.

The server-error panel shows zero when there are requests but no 5xx series.
Missing latency data can mean that the selected route has no recent requests.
Generate login-page traffic to populate the route-specific panel:

```powershell
1..120 | ForEach-Object {
    Invoke-WebRequest http://127.0.0.1:8000/auth/login -UseBasicParsing | Out-Null
    Start-Sleep -Milliseconds 250
}
```

## First observed load check

The owner's [dashboard screenshot](docs/evidence/grafana-load.png) from
28 November 2026 shows target UP at 1, version `0.0.0-local`, a request-rate
peak around 2 requests per second, and a zero server-error ratio.
The one-minute rate window smooths the short traffic burst. Both latency
panels show histogram estimates around 5 milliseconds. Those estimates
reflect the histogram's first bucket, rather than precise stopwatch readings.

The screenshot captured Grafana's automatic error-ratio axis scaling to
10,000% despite the series remaining zero. The dashboard now fixes that axis
to the valid 0–100% ratio range and uses short series labels.
The following sections document alert thresholds, proposed service objectives,
and the image vulnerability policy already enforced in CI.

## Alert rules

Prometheus evaluates the versioned rules every five seconds.

| Alert | Condition | Sustained duration | Reason |
|---|---|---|---|
| GradebookDown | Scrape UP is zero | 1 minute | A short restart can recover before escalation. Investigate sustained loss of visibility and verify user access. |
| GradebookHighErrorRate | Five-minute 5xx ratio above 5% | 5 minutes | Persistent server failures affect users; ordinary 4xx requests are excluded. |
| GradebookHighLatency | Five-minute overall p95 above 1 second | 5 minutes | A sustained delay of this size warrants investigation for this small app. |
| GradebookSlowLoginPage | Five-minute login-page p95 above 250 ms | 2 minutes | The simple entry form should load quickly; this route-specific threshold detects degradation hidden by fast health checks. |

The first three follow the course reference rules. The login-page rule is
an additional project-specific symptom alert. Its threshold is an initial
demo setting with headroom above the observed roughly 5 ms histogram estimate.
It should be reassessed with representative traffic.

To check the syntax of the rules mounted in a running Prometheus container:

```powershell
docker compose exec prometheus promtool check rules /etc/prometheus/alert.rules.yml
```

After editing the rule file, validate it and run
`docker compose restart prometheus` to load the change. Open
[Prometheus alerts](http://127.0.0.1:9090/alerts) and check the rule states.

For an optional local outage exercise, stop the web service with
`docker compose stop web`. GradebookDown should
become Pending after a failed scrape and Firing after one sustained minute.
Capture a screenshot, then recover with `docker compose start web`. Check
that the target is UP and the alert returns to Inactive.

The owner validated all four rules with promtool and supplied a
[GradebookDown Firing screenshot](docs/evidence/alert-firing.png).
The owner confirmed readiness, an UP target, and an Inactive alert after
restarting the web service.

## Dashboard thresholds

These initial thresholds describe the local demo. The observed request rate
peaked around 2 requests per second during a short sequential load test.
That test establishes a baseline, rather than a measured capacity limit.

| Panel | Observed baseline | Intervention threshold and reason |
|---|---|---|
| Target UP | 1 | Investigate 0 sustained for one minute because scraping has failed. |
| App version | `0.0.0-local` | Investigate any mismatch with the intended deployed version. |
| Request rate | Low probe traffic at idle; about 2 requests/s at the load peak | Investigate unexpected loss of traffic during a known active test. Capacity thresholds need representative load measurements. |
| Server error ratio | 0% | Investigate more than 5% sustained for five minutes because users are encountering repeated failures. |
| Overall p95 | About 5 ms, estimated from histogram buckets | Investigate more than 1 second sustained for five minutes because the application is taking too long to serve requests. |
| Login page p95 | About 5 ms during the test | Investigate more than 250 ms sustained for two minutes because the simple entry form is slower than expected. |

## Initial service objectives

The objectives below are proposed targets for a rolling 30-day window.
The local demonstration has not run for that duration.

- Successful responses should be at least 99% of observed HTTP responses.
  The SLI is one minus the 5xx response count divided by the total response
  count, using `flask_http_request_total`. This permits a 1% server-error
  budget. For 10,000 responses, the budget is `10,000 × 0.01 = 100` server
  errors. A 99% target gives a small teaching app room for failures while
  requiring investigation of recurring errors.
- At least 95% of measured requests should complete within 250 ms.
  The SLI is the increase in the duration histogram's `le="0.25"` bucket
  divided by the increase in its `_count`, using
  `flask_http_request_duration_seconds_bucket` and
  `flask_http_request_duration_seconds_count`. The slow-request budget is
  5%, or `10,000 × 0.05 = 500` requests out of 10,000. This threshold
  provides headroom above the observed local latency while keeping the app
  responsive.

Both SLIs include health/readiness traffic and exclude metrics scrapes,
matching the current instrumentation. No responses means no request-based
SLI result. Requests that fail before reaching Flask are absent from the
counters, so scrape availability must also be inspected. The duration SLI
measures server processing time. The one-minute graphs and five-minute
alerts provide short-term diagnostics alongside these longer-window targets.

## Respond to an alert

1. Check the alert's route, duration, and affected instance in Prometheus.
2. Check `docker compose ps` and request `/health` and `/ready` from the host.
3. Inspect `docker compose logs --tail 100 web db` for the first relevant error.
   For a slow login-page alert, compare its p95 with overall p95 and traffic rate.
4. Restore a stopped service or correct the failing dependency. If a recent
   release caused the issue, restore the known good version.
5. Verify healthy endpoints, a successful scrape, and the alert's recovery.
   Record the cause and action in a GitHub issue.

## Image vulnerability policy

The required Container build job scans the built `gradebook:ci` image using
Trivy 0.76.2. It first saves a complete JSON report as the
`trivy-image-report` Actions artifact. A second scan fails the job on any
HIGH or CRITICAL vulnerability for which a fixed version is available.
This follows the course's fixable HIGH/CRITICAL example.

Unfixed findings remain visible in the full report for review. A successful
gate means this policy passed at scan time. Findings depend on the image
contents and the vulnerability database used for that scan. The downstream
Render workflow runs only after the complete CI workflow succeeds.

To inspect a current CI scan, open GitHub Actions → CI → Container build.
Read the vulnerability gate's log and download the `trivy-image-report`
artifact for the full report. Unfixed findings can remain even when the gate passes.

The archived local evidence was produced by exporting the image to an ignored
scratch directory and mounting the archive read-only into Trivy. Its reports
are saved under `docs/evidence`; the scanner database used a Docker volume.
Review the report before updating dependencies or accepting findings.
Record the three most severe actual findings with package, installed version,
fixed version if available, and exploitability in this application's context.

### First scan and remediation

The owner's [initial JSON report](docs/evidence/trivy-before.json) contains
54 HIGH, 89 MEDIUM, 83 LOW, and 15 UNKNOWN package findings. These are
package findings, so the same CVE can occur against several packages.
The fixable HIGH/CRITICAL gate selected one finding:

| Package | Finding | Installed | Fixed version |
|---|---|---|---|
| `libzstd1` | HIGH `CVE-2026-124851` | `1.5.7+dfsg-1` | `1.5.7+dfsg-1+deb13u1` |

The issue can disclose uninitialized memory while decompressing specially
crafted Zstandard data. Gradebook's current routes accept small JSON/form
inputs. No application route explicitly processes Zstandard input, which
reduces the apparent exposure in the current design. The available fix
still warrants updating the inherited library.
[Debian advisory](https://security-tracker.debian.org/tracker/CVE-2026-124851)

The Dockerfile now refreshes the Debian package index and upgrades
`libzstd1` from the distribution's configured repositories, then removes the
package lists. CI also pulls the current Python base image during build.
The owner's [post-fix JSON report](docs/evidence/trivy-after.json) contains
53 HIGH, 89 MEDIUM, 83 LOW, and 15 UNKNOWN package findings. The libzstd1
finding is absent, and no fixable HIGH/CRITICAL findings remain in the report.

The owner's [filesystem report](docs/evidence/trivy-filesystem.json) scanned
`requirements.txt` and reported zero vulnerabilities for the dependencies
detected in that file. This result complements the scan of packages actually
installed in the built image.

### Review of three HIGH findings

These findings have equal scanner severity. The first was selected for its
available fix, and the next two illustrate the remaining operating-system
findings. The applicability assessments below are inferences from the
advisories and Gradebook's current behavior.

| CVE and package | Installed version | Fixed version in Debian 13 at scan time | Assessment and action |
|---|---|---|---|
| CVE-2026-124851, libzstd1 | `1.5.7+dfsg-1` before remediation | `1.5.7+dfsg-1+deb13u1` | Malformed Zstandard decompression can disclose memory. Gradebook has no explicit Zstandard input route. Update the available library regardless; the finding disappeared after rebuilding. |
| CVE-2026-76642, util-linux family | `2.41.5-0+deb13u1` | None reported | Privileged mount hooks can run after a helper fails. Gradebook runs as a non-root user and does not invoke mount helpers. Monitor Debian updates and retain the finding for review. |
| CVE-2026-78408, util-linux family | `2.41.5-0+deb13u1` | None reported | A privileged `nsenter --join-cgroup` operation can leak cgroup authority. Gradebook does not perform privileged namespace entry. Monitor Debian updates; this scenario is outside the app's normal request flow. |

The util-linux family findings occur against several binary packages,
including bsdutils and util-linux, because Trivy associates them with their
source package. Presence of a package alone does not prove that a vulnerable
execution path is reachable through this app. Review these decisions when
features, privileges, or available fixes change, and before final submission.

Sources for the two remaining scenarios:
[Debian CVE-2026-76642](https://security-tracker.debian.org/tracker/CVE-2026-76642)
and [Debian CVE-2026-78408](https://security-tracker.debian.org/tracker/CVE-2026-78408).
