# Final acceptance review

Review date: 28 November 2026. This review distinguishes repository evidence
from owner reports and final checks that still need to be performed.
The course's [final checklist](../../cds-devops/woche-10-abschlussprojekt/docs/04-abnahme-checkliste.md)
is the submission authority. The larger
[weekly checklist](requirements/ACCEPTANCE_CRITERIA.md) also preserves exercise
criteria that are separate from the final project.

## Implemented and demonstrated

| Area | Evidence | Status |
|---|---|---|
| GitHub Flow and protected merges | CONTRIBUTING, CI red/green screenshots, merged PR history | Owner verified protection and CI gates earlier |
| Multi-stage, non-root image | Dockerfile and required Container build job | Built and checked in CI according to owner reports |
| PostgreSQL persistence | Compose volume and repository restart test | Owner observed grade 5.25 before and after Compose recreation |
| Lint, tests, coverage, image build | CI workflow with 80% coverage minimum | PR #20 reported green and merged |
| CI-gated Render deployment | Deploy workflow, Render health and deploy-hook screenshots | Owner demonstrated automatic deployment |
| Terraform | Lock file, variables, lifecycle transcript | Apply, health, no-change plan, and destroy recorded |
| Kubernetes | Manifests and scale/rollout/rollback transcripts | Three ready replicas and 120 successful rollout requests recorded |
| Monitoring | Dashboard JSON, load screenshot, alert screenshot | Owner verified traffic response and alert recovery |
| Security gate | Trivy before/after reports and CI workflow | One fixable HIGH finding remediated; full reports retain unfixed findings |
| Architecture and decisions | C4 overview and two ADRs | Owner reviewed the architecture and provisional self-assessment |

## Before final submission

- [x] Owner confirmed the instructor's collaborator invitation.
- [x] Owner confirmed current branch protection and required checks.
- [x] Owner reviewed the architecture and the draft scores in `BEWERTUNG.md`.
- [x] Owner started an isolated fresh clone using README, confirmed startup,
      and removed the test stack afterward.
- [x] Record successful Terraform init/validate output in
      [the validation transcript](evidence/terraform-validation.txt).
- [x] Record Terraform's expected rejection of host port 80 in
      [the validation transcript](evidence/terraform-validation.txt).
- [x] Owner performed a Render rollback, verified the old SHA and login,
      and confirmed login after manual redeployment.
- [x] Restored Render health SHA matches the original commit and readiness passed.
- [x] Perform a bounded credential-pattern and local-secret-value review of
      reachable text history. Scope and results are in
      [the review record](evidence/credential-review.md).
- [x] Recheck the final main CI and automatic deploy, then retain the matching
      live SHA and public health response.
- [x] Recheck Kubernetes rollout, three ready Pods, health, and readiness;
      see [the final check](evidence/k8s-final-check.txt).
- [x] Owner rechecked monitoring after restarting the Compose monitoring
      services and confirmed visible traffic and zero server errors.
- [x] Owner accepted the provisional self-assessment; independent-reader
      verification remains unrecorded and the documentation estimate stays 9/12.
- [ ] Create and push an annotated `v1.0.0` tag on the accepted final commit.
- [ ] Publish the GitHub release with public URL, capabilities, and limitations.

The course deadline is 18 January 2027 at 12:00. Tag and release creation
follow final acceptance.

The first fresh-clone attempt reported an unhealthy web service while using
the existing `devops-gradebook` Compose project name. The owner confirmed
that an isolated project started successfully using README, then removed it.
README documents isolation for a second checkout on the same machine.

## Scope and limitations

The browser forms are login and logout. Course and grade actions use the API.
The owner chose to keep this scope and focus on the DevOps submission.
UI design is excluded from the course's grading rubric.

Render and kind currently use memory. Their deployment evidence does not
establish shared persistent Gradebook data across replicas. Compose and the
database integration tests establish PostgreSQL persistence.

The CD smoke test verifies the deployed SHA, health, and readiness. Domain
behavior is tested in CI and in the local Compose demonstration. It does not
perform the weekly suggested create/read/delete round trip on Render because
the current domain API has no delete operation.

Historical ADRs retain the verification status recorded when each decision
was made. Later verification is recorded in the evidence index and PRs.
