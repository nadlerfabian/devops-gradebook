# Gradebook

[![CI status on main](https://github.com/nadlerfabian/devops-gradebook/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/nadlerfabian/devops-gradebook/actions/workflows/ci.yml)

Gradebook lets lecturers manage course assessments and grades, and lets students
view their own results. It uses Swiss grades from 1 to 6 and weighted assessments.
The project demonstrates the FHGR CDS212 DevOps workflow from Git and automated
tests through containers, deployment, infrastructure, and monitoring.

The public demo is at [Render login](https://devops-gradebook.onrender.com/auth/login).
Its [health endpoint](https://devops-gradebook.onrender.com/health) reports the
deployed commit. Render uses memory, so records reset on restart. Use synthetic data.

## How to use the documentation

| Goal | Start here |
|---|---|
| Start Gradebook on your computer | [Local quick start](#quick-start-with-docker-compose) below |
| Publish it on Render or roll back a release | [Deployment runbook](DEPLOYMENT.md) |
| Inspect traffic, errors, latency, or alerts | [Monitoring runbook](MONITORING.md) |
| Understand the components and storage choices | [Architecture](docs/architektur.md) |

The commands in these documents use PowerShell. Run local commands from the
repository root unless a step says otherwise. Each runbook states its starting
conditions; you do not need to clone the project again when switching documents.

## Current capabilities

- Pre-created lecturer and student accounts with password hashes and signed sessions.
- Lecturers create courses and assessments, enroll students, and enter or correct
  grades in their own courses.
- Students read enrolled courses, assessment weights, and their own results.
- Grades accept up to two decimal places. Complete averages round to two decimals
  using ROUND_HALF_UP. Missing grades or weights not totaling 100% give an incomplete result.
- PostgreSQL is selected by `DATABASE_URL`; otherwise storage is in memory.

Login/logout have browser forms. Other domain operations use the JSON API.
See [project scope](docs/PROJECT_SCOPE.md) for the agreed rules.

## Quick start with Docker Compose

Prerequisites are Git, Docker Desktop running Linux containers, Python 3.12
for generating random settings, and PowerShell. Ports 8000, 9090, and 3000
must be available. Compose runs Gradebook, PostgreSQL 16, Prometheus, and Grafana.

```powershell
git clone https://github.com/nadlerfabian/devops-gradebook.git
cd devops-gradebook
Copy-Item .env.example .env
notepad .env
```

Replace all credential placeholders. Choose a random hexadecimal database password
and a separate random signing key. Generate each with this command:

```powershell
python -c "import secrets; print(secrets.token_hex(32))"
```

| Variable in .env | Value to choose |
|---|---|
| `GRADEBOOK_DB_PASSWORD` | Random hexadecimal database password, suitable for the URL |
| `GRADEBOOK_SECRET_KEY` | Separate random signing key |
| `GRADEBOOK_LECTURER_PASSWORD` | Synthetic lecturer password |
| `GRADEBOOK_STUDENT_PASSWORD` | Synthetic student password |
| `GRADEBOOK_GRAFANA_PASSWORD` | Grafana admin password |
| `APP_VERSION` | Keep `0.0.0-local` or choose a local version label |

Save the file, then run:

```powershell
docker compose config --quiet
docker compose up --build --wait
docker compose ps
Invoke-RestMethod http://127.0.0.1:8000/health
Invoke-RestMethod http://127.0.0.1:8000/ready
```

Expect web and db to be healthy, health status `ok`, and readiness `ready`.
Open `http://127.0.0.1:8000/auth/login` and use username `lecturer` or
`student` with the corresponding password from .env. Successful login
shows identity JSON at `/auth/me`. Revisit the login page to sign out.

The app is now running with persistent PostgreSQL storage. The root URL `/`
has no page; use `/auth/login` to sign in. Course and grade operations use the
JSON API listed below.

Compose also starts Prometheus and Grafana. Continue with the
[monitoring checks](MONITORING.md#check-the-running-stack) to inspect the dashboard.
Publishing on Render is a separate step described in [DEPLOYMENT.md](DEPLOYMENT.md).

`docker compose down` preserves named volumes. The owner verified a grade
of 5.25 before and after recreating the containers. Existing database and demo
passwords remain unchanged when reusing that database. Editing .env does not
rotate existing accounts. Git and Docker exclude the real .env.

### Where the database runs and stores data

Compose starts PostgreSQL 16 in the `db` service alongside the
Gradebook `web` service. A locally installed PostgreSQL server or pgAdmin is optional.
This container database is separate from any PostgreSQL installation on your PC.

On its first start with an empty volume, PostgreSQL creates the `gradebook`
database and database user using `GRADEBOOK_DB_PASSWORD`. Compose supplies
`DATABASE_URL` to the web container, which connects to `db:5432` over Docker's
internal network. The database port is not published on Windows.

At application startup, Gradebook creates any missing tables from
`app/schema.sql` in the database's default `public` schema: `users`, `courses`,
`assessments`, `enrollments`, and `grades`. Demo accounts are created if missing.
For example, a saved grade is a row in `grades`; it is not stored in the image.
To list the tables without changing them, run:

```powershell
docker compose exec db psql -U gradebook -d gradebook -c '\dt public.*'
```

The Compose service is named `db`; Docker generates its container name from
the project and service names. Commands such as `docker compose exec db ...`
use the service name, so you do not have to look up the generated container name.

The named volume `gradebook-data` holds the database files independently of
the container. Rebuilding the web image or running `docker compose down` and
starting again retains those files. `docker compose down -v` deletes the
project's named volumes, including saved grades and monitoring data.

The public Render demo and the kind demonstration use in-memory storage;
they do not connect to this Compose database.

### Testing a second clone on the same computer

Compose groups containers and volumes by project name, which defaults to the
directory's last component. Two checkouts both named `devops-gradebook` can
therefore address the same stack. Use a distinct project name for a clean test.
Stop the existing stack first to free ports 8000, 9090, and 3000:

```powershell
docker compose -p devops-gradebook stop
docker compose -p gradebook-acceptance up --build --wait
docker compose -p gradebook-acceptance ps
```

Run these commands from the test clone after configuring its .env. The test
project gets its own database and monitoring volumes. Existing project volumes
are preserved. If web is unhealthy, inspect
`docker compose -p gradebook-acceptance logs --tail 80 web`.
A password authentication error often means a reused database still has its
original password.

## Endpoint reference

API writes require a signed session and a CSRF token in the `X-CSRF-Token`
header. Login/logout forms carry it automatically. Decimal weights and grades
are JSON strings, for example `"40.5"` and `"5.25"`.

| Method | Path | Purpose and access |
|---|---|---|
| GET | `/health` | Public liveness, independent of the database |
| GET | `/ready` | Public storage availability, 503 on failure |
| GET | `/metrics` | Public Prometheus exposition |
| GET, POST | `/auth/login` | Login form and verification |
| GET | `/auth/me` | Signed-in identity |
| POST | `/auth/logout` | Sign out |
| GET | `/api/courses` | Own courses for lecturers, enrolled courses for students |
| POST | `/api/courses` | Lecturer creates an owned course |
| PUT | `/api/courses/<course_id>/enrollments/<student_id>` | Owner enrolls a student |
| GET | `/api/courses/<course_id>/assessments` | Owner or enrolled student reads weights |
| POST | `/api/courses/<course_id>/assessments` | Owner adds an assessment |
| PUT | `/api/assessments/<assessment_id>/grades/<student_id>` | Owner records or corrects a grade |
| GET | `/api/courses/<course_id>/results/<student_id>` | Owner or that student reads results |

## Python development and tests

In the existing checkout with Python 3.12:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
python -m flask --app wsgi run --port 8000
```

Create the environment once, activate it in new terminals, and stop Flask
with Ctrl+C. Direct Python startup reads process environment variables.
Compose reads .env for container settings. See [login setup](docs/AUTHENTICATION.md).

```powershell
python -m ruff check .
python -m ruff format --check .
python -m pytest --cov=app --cov-report=term-missing
```

Set `TEST_DATABASE_URL` to a dedicated test database whose user can create
schemas to run PostgreSQL tests. Leave `DATABASE_URL` unset in the test terminal.
Tests create temporary schemas and drop them after each case. Without
`TEST_DATABASE_URL`, PostgreSQL cases are skipped and uncovered database code
can fail the 80% coverage gate. CI supplies PostgreSQL 16.

## Delivery and operations

GitHub Flow requires PRs with written self-review. CI checks Markdown, Ruff,
pytest with at least 80% coverage, image build, non-root execution, liveness,
and fixable HIGH/CRITICAL vulnerabilities with Trivy. Successful push CI on
main triggers Render deployment of the tested SHA and verifies live health
and readiness.

- [C4 architecture](docs/architektur.md)
- [Deployment, configuration, and rollback](DEPLOYMENT.md)
- [Monitoring, alerts, SLOs, and vulnerability analysis](MONITORING.md)
- [Terraform](terraform/README.md) and [Kubernetes](k8s/README.md)
- [Domain records](docs/DATA_MODEL.md) and [authentication](docs/AUTHENTICATION.md)
- [ADR 0001](docs/adr/0001-decimal-grade-calculation.md) and [ADR 0002](docs/adr/0002-in-memory-repository.md)
- [Evidence index](docs/evidence/README.md)
- [Final acceptance review](docs/FINAL_ACCEPTANCE.md) and [draft self-assessment](BEWERTUNG.md)
- [Contribution workflow](CONTRIBUTING.md)
- [Course acceptance inventory](docs/requirements/ACCEPTANCE_CRITERIA.md) and [source review](docs/requirements/SOURCE_REVIEW.md)

Kubernetes demonstrates three in-memory replicas. Shared grades and login
across replicas require a shared database and signing key. Render uses one
worker and memory. Both environments use synthetic demonstration data.

## Author and AI assistance

GitHub project owner: [nadlerfabian](https://github.com/nadlerfabian).

Codex helped review course material and draft requirements, architecture,
documentation, ADRs, and the provisional self-assessment. It drafted the Flask
app, tests, PostgreSQL implementation, Docker/Compose configuration, CI/CD,
Terraform, Kubernetes, monitoring, and scan setup.

The owner defines and reviews the scope and grading rules, reviews changes,
and performs installation, Git/GitHub, testing, and operational steps. The
owner verified login, PostgreSQL persistence, CI gates, Render deployment,
Terraform lifecycle, Kubernetes replacement/scaling/rollout/rollback, dashboard
load response, alert recovery, and the vulnerability fix. Evidence and remaining
verification items are linked above. Codex explains the code and commands so
the owner can explain decisions and reproduce the work.

## License

[Apache License 2.0](LICENSE).
