# Project evidence

## CI gate demonstration

This records the red-to-green demonstration in
[PR #2](https://github.com/nadlerfabian/devops-gradebook/pull/2).
The screenshots were captured and supplied by the project owner.

### Deliberate failure

[Commit dea8b2f](https://github.com/nadlerfabian/devops-gradebook/commit/dea8b2f)
added an unused `import os` to `app/routes.py` to trigger Ruff's unused-import
check. The screenshot shows failed required Lint checks, passing Test and
Documentation checks, and a disabled merge button.

![Failed required lint checks and blocked merge](ci-red.png)

### Repair

[Commit c468ff2](https://github.com/nadlerfabian/devops-gradebook/commit/c468ff2)
removed the deliberate violation. The screenshot shows all six checks passing,
each marked Required, and the merge button enabled.

![Passing required checks and enabled merge](ci-green.png)

Each job appears twice because CI runs for both push and pull-request events.
This is not six different test suites: Documentation, Lint, and Test each run
twice.

The screenshots record those demonstration commits, before the final evidence
documentation commit. CI must pass again on the final PR revision before merge;
there is no need to recapture the same demonstration for each documentation
update. These screenshots prove the demonstrated lint gate, not completion of
Docker builds, security scans, or the other final-project requirements.

## Render rollback exercise

The [Render rollback transcript](render-rollback.txt) records the SHA change
from PR #20 to PR #19. The owner verified login on the rollback and after
manual redeployment. Health then reported the original PR #20 SHA again,
and readiness passed.

## Week 7 Terraform lifecycle

The [terminal transcript](terraform-lifecycle.txt) records the owner's run
on 8 November 2026. The local checkout path was removed from the prompts.

- The apply plan showed one Gradebook container to create.
- Apply created the container and reported `http://127.0.0.1:8081`.
- The health endpoint returned status `ok` and version `terraform-local`.
- A second plan reported no changes.
- Destroy reported one resource destroyed.

The [validation transcript](terraform-validation.txt) records the owner's
28 November 2026 checks: successful initialization with locked Docker provider
4.6.0, successful configuration validation, and expected rejection of host
port 80 by the variable validation rule.

## Week 8 self-healing and scaling

The [owner's terminal output](k8s-scale.txt) records a replacement Pod after
deletion and a successful scale to three ready Pods across both workers.
This is an excerpt of the pasted output with local prompts omitted.

## Week 8 rolling update

The [rollout excerpt](k8s-rollout.txt) records successful replacement of three
replicas and a health response reporting `k8s-v2`. The owner's
[HTTP transcript](k8s-rollout-http.txt) contains 120 requests from 15:23:32
to 15:25:35 on 28 November 2026 (UTC+01:00). All returned HTTP 200 with curl
exit code 0 during the owner's rollout check.

The [rollback excerpt](k8s-rollback.txt) records restoration of `k8s-v1`,
three healthy replicas, and reapplication of the base manifests.

The [final acceptance recheck](k8s-final-check.txt) records three ready Pods
across both workers with zero restarts, a completed rollout, and successful
health and readiness responses on 28 November 2026.

## Week 9 dashboard load check

The owner's [Grafana screenshot](grafana-load.png) shows the UP target,
application version, request-rate increase and decrease, zero server errors,
and data in both latency panels. The error-ratio axis was corrected after
this screenshot, as documented in [MONITORING.md](../../MONITORING.md).

During the final acceptance recheck on 28 November 2026, the owner restarted
the Compose monitoring services and confirmed visible traffic and zero server
errors in the live dashboard. This recheck is an owner report; no new
screenshot was supplied.

## Week 9 alert validation

The owner ran `promtool check rules /etc/prometheus/alert.rules.yml`, which
reported `SUCCESS: 4 rules found`. The supplied
[alert screenshot](alert-firing.png) shows GradebookDown in Firing state
for `web:8000`, with severity critical. The other three rules are inactive.
The owner confirmed recovery after starting web again, with readiness passing,
the target UP, and GradebookDown returning to Inactive.

## Week 9 image scan and remediation

- [Full before report](trivy-before.json)
- [Initial blocking scan output](trivy-gate-before.txt)
- [Full after report](trivy-after.json)
- [Filesystem dependency report](trivy-filesystem.json)

The initial policy scan found fixable HIGH CVE-2026-124851 in libzstd1.
After updating the package and rebuilding, the owner's policy scan reported
zero findings. The full reports retain unfixed findings. Counts, policy,
and three HIGH finding assessments are documented in
[MONITORING.md](../../MONITORING.md#image-vulnerability-policy).

## Final credential review

The [history review](credential-review.md) records the search scope and zero
matches for the checked credential formats and local secret values.
