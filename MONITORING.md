# Gradebook monitoring

The local Compose stack runs web, PostgreSQL, Prometheus, and Grafana.
Prometheus collects `web:8000/metrics` every five seconds. Grafana queries
Prometheus at `http://prometheus:9090` through the Compose network.
Dashboard and data-source provisioning files live under `monitoring/`.

## Start and inspect

Add `GRADEBOOK_GRAFANA_PASSWORD` to your existing local `.env`, with a
password chosen for the Grafana admin account. Keep the existing database
and demo account values. Then run from the repository root:

```powershell
docker compose config --quiet
docker compose up --build --wait
docker compose ps
```

Open `http://127.0.0.1:9090/targets` and check that the `gradebook` target
is UP. Open `http://127.0.0.1:3000`, sign in as `admin` with the password
from `.env`, and open the Gradebook folder's Gradebook Overview dashboard.
Allow at least two scrapes before interpreting rate panels.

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
The following sections define initial thresholds and objectives for the demo.
Vulnerability scanning follows in a separate change.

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

To validate rules before restarting Prometheus:

```powershell
docker compose exec prometheus promtool check rules /etc/prometheus/alert.rules.yml
```

After adding the rule-file mount, first recreate the Prometheus service with
`docker compose up -d prometheus`. Open `http://127.0.0.1:9090/alerts`.
Stop the web service with `docker compose stop web`. GradebookDown should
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
