# Self-assessment

Draft dated 28 November 2026 for review by the project owner. These are
provisional, evidence-based estimates using the course rubric. The course
instructor determines the actual score.

| Criterion | Maximum | Draft estimate | Evidence and qualification |
|---|---:|---:|---|
| Git und Arbeitsweise | 12 | 12 | [CONTRIBUTING](CONTRIBUTING.md), focused merged PRs, Conventional Commits, and [CI gate evidence](docs/evidence/README.md). Instructor invitation and current protection confirmed by the owner. |
| Containerisierung | 12 | 12 | [Dockerfile](Dockerfile), [Compose](docker-compose.yml), non-root CI check, health checks, and owner-observed volume persistence. |
| CI-Pipeline | 14 | 14 | [CI](.github/workflows/ci.yml), parallel checks, pip cache, 80% coverage gate, image build, and preserved red/green evidence. |
| CD und Deployment | 12 | 12 | [Blueprint](render.yaml), [CD workflow](.github/workflows/cd.yml), [runbook](DEPLOYMENT.md), and [rollback transcript](docs/evidence/render-rollback.txt). Rollback and recovery verified through SHA changes, login, and readiness. |
| Infrastructure as Code | 10 | 10 | [Terraform](terraform/README.md), variables, output, lock file, and [lifecycle transcript](docs/evidence/terraform-lifecycle.txt) showing idempotence and cleanup. |
| Kubernetes | 14 | 14 | [Manifests and instructions](k8s/README.md), probes and resource limits, three replicas, and [rollout evidence](docs/evidence/k8s-rollout.txt) with 120 successful HTTP checks. |
| Monitoring und Sicherheit | 14 | 14 | [Monitoring](MONITORING.md), dashboard and alert evidence, Trivy gate, before/after reports, and a [bounded credential-history review](docs/evidence/credential-review.md). Alerts, scan policy, and documented secret handling address the rubric's highest level. |
| Dokumentation | 12 | 9 | [README](README.md), [C4 architecture](docs/architektur.md), runbooks, and two ADRs. Owner verified an isolated fresh clone; unfamiliar-reader verification is pending. |
| **Total** | **100** | **97** | **Provisional and subject to owner review and final checks.** |

See [final acceptance review](docs/FINAL_ACCEPTANCE.md) for outstanding checks
and limitations. Completing documentation files alone does not establish that
the project is ready for submission.
