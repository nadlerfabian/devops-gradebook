# Gradebook architecture

## C4 context

Gradebook lets lecturers manage courses and grades, and lets enrolled students
read their own results. Both use pre-created synthetic accounts. The browser
provides login and logout forms. Domain operations use the JSON API.

```mermaid
flowchart LR
    lecturer["Lecturer<br/>Person"]
    student["Student<br/>Person"]
    app["Gradebook<br/>Software system"]
    monitoring["Prometheus and Grafana<br/>Monitoring system"]
    lecturer -->|"Manages owned courses, enrollment, assessments and grades"| app
    student -->|"Reads enrolled courses and own results"| app
    monitoring -->|"Collects metrics and displays app health"| app
```

## C4 containers

This view describes the local Compose environment. A C4 container is a
separately runnable application or data store.

```mermaid
flowchart TD
    user["Lecturer or student<br/>Browser / HTTP client"]
    operator["Project owner<br/>Browser"]
    subgraph local["Local Docker Compose environment"]
        web["Gradebook web application<br/>Python 3.12, Flask, Gunicorn<br/>Port 8000"]
        db[("Gradebook database<br/>PostgreSQL 16")]
        prom["Metrics collector and alert evaluator<br/>Prometheus<br/>Port 9090"]
        graf["Dashboard<br/>Grafana<br/>Port 3000"]
    end
    user -->|"HTTP forms and JSON API"| web
    web -->|"SQL through Psycopg"| db
    prom -->|"GET /metrics every 5 seconds"| web
    graf -->|"PromQL queries"| prom
    operator -->|"Views charts"| graf
    operator -->|"Inspects targets and alerts"| prom
```

PostgreSQL, Prometheus, and Grafana have separate named volumes. The database
port is internal to Compose. Host access to app and monitoring ports is bound
to localhost. App credentials come from the ignored local `.env`; the image
contains code and dependencies.

## Request flow and storage

Successful login verifies a password hash and places the account ID in a
signed session cookie. Later requests resolve the stored user and obtain
their role. A CSRF token protects state-changing requests. Repository
operations receive the trusted account ID and enforce ownership, enrollment,
and result visibility.

The factory selects PostgreSQL when `DATABASE_URL` is set. Otherwise each
app process owns an in-memory repository. Both repositories return the same
immutable domain records and apply the same grading rules. Grades and weights
use Decimal values. The final average is available only when all grades exist
and weights total exactly 100%.

| Environment | Application runtime | Storage | Verification purpose |
|---|---|---|---|
| Local Python | Flask development server | Memory or configured PostgreSQL | Development and automated tests |
| Docker Compose | Gunicorn, one worker | PostgreSQL 16 with a named volume | Persistent Gradebook and monitoring demo |
| Terraform | Separate local Docker container | Memory | Infrastructure creation, idempotence, and removal |
| kind | Three app replicas across two workers | Separate memory per Pod | Probes, scheduling, scaling, rollout, and rollback |
| Render Free | Docker/Gunicorn, one worker | Memory | Public CI-gated deployment demo |

Shared Gradebook records and login across Kubernetes replicas would require
shared PostgreSQL storage and a shared session signing key. The current kind
setup verifies deployment mechanics through public operational endpoints.
The Render demo resets records when it restarts. SQL schema creation is
idempotent at startup; versioned database migrations are future work.

## Delivery flow

Pull requests and pushes trigger documentation, lint, tests with coverage,
and an image build. Tests include a PostgreSQL 16 service. The container job
scans its image with Trivy and fails on fixable HIGH/CRITICAL findings.
It also verifies non-root execution and liveness.

After a successful push workflow on `main`, the deployment workflow requests
that commit through the Render deploy hook. Render builds from the Dockerfile.
The smoke check waits for the public health response to report the tested SHA,
then checks readiness. Render builds its own image from the tested source;
the workflow does not promote the CI image by digest.

## Decisions and source material

- [ADR 0001](adr/0001-decimal-grade-calculation.md) records the Decimal decision.
- [ADR 0002](adr/0002-in-memory-repository.md) records repository boundaries
  and the incremental storage approach.
- [Deployment runbook](../DEPLOYMENT.md) describes the Render workflow.
- [Monitoring runbook](../MONITORING.md) describes metrics, objectives, and scans.

The course examples guided Docker, CI/CD, Terraform, Kubernetes, and monitoring.
Gradebook adapts those examples to its own routes, records, and permission rules.
See the [source inventory](requirements/SOURCE_REVIEW.md) for the reviewed lessons.
