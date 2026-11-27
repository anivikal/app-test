---
name: awsdevops
description: "Operate and troubleshoot the Task Tracker application, trace deployed versions to source commits, and investigate AWS deployment failures without guessing infrastructure details."
---

# AWS DevOps: Task Tracker

Use this guide to investigate this application's build, deployment, and runtime issues. Treat repository contents and live AWS configuration as separate sources of truth. Do not assume an AWS service, account, region, pipeline, or deployment currently exists just because this skill covers AWS troubleshooting.

## Application and repository

- The source repository is `anivikal/app-test`; inspect the active branch and commit rather than assuming a branch or revision.
- `app.py` implements a Python HTTP server and JSON task API. `static/index.html` is the browser UI.
- Tasks are held in memory and are lost when the process restarts.
- The server binds to `0.0.0.0` and reads its port from `PORT` (default `8000`).
- Endpoints: `GET /`, `GET /health`, `GET /api/tasks`, `POST /api/tasks`, `PATCH /api/tasks/{id}`, and `DELETE /api/tasks/{id}`.
- `Dockerfile` builds from `python:3.13-slim`, copies `app.py` and `static/`, runs as the `app` user, and starts `python app.py`.
- `compose.yaml` builds the image locally and maps host port 8000 to container port 8000. This is the deployment configuration currently present in the repository.

### Runtime behavior

The application starts an HTTP server; it should not start CPU or memory stress workers. If startup creates unexpected child processes or causes unusual resource consumption, inspect the deployed revision and startup logs before proceeding. Tasks are in memory and are lost when the process restarts.

## Establish where a deployment comes from

There are no AWS deployment manifests, infrastructure-as-code files, or CI/CD workflow files in the repository inventory. Do not tell an operator that this repository deploys to a particular AWS service or pipeline without confirming it.

For an incident, identify the deployed artifact first, then trace it back to source:

1. Confirm the AWS account and region using the approved operator profile. `aws sts get-caller-identity` can confirm the account; do not expose credentials or paste sensitive identity details into reports.
2. Identify the live service and its deployment mechanism from the AWS console or read-only CLI inspection. Determine whether it is ECS, EKS, App Runner, EC2, or another service; do not run commands for a guessed service.
3. Record the deployed image URI and immutable image digest, task or workload revision, deployment identifier, and deployment time. Prefer an image digest over a mutable tag such as `latest`.
4. Trace that artifact through the confirmed pipeline or build system to its source repository, branch, and full commit SHA. Inspect build metadata, pipeline execution details, image labels, and release records as available.
5. Compare the deployed SHA with the intended release and the last known-good deployment. If the artifact cannot be tied to a source revision, report that gap rather than guessing.

The repo's `docker compose up --build` flow is for building and running locally; it does not establish an AWS release path.

## Investigate a failure

### 1. Capture the incident facts

Record the observed symptom, start time and timezone, affected environment, recent deployment ID, deployed image digest or revision, and any relevant request or correlation IDs. Redact secrets, tokens, customer data, and sensitive account details.

### 2. Check application behavior and regression tests

For local reproduction, use:

```powershell
docker compose config
docker compose ps
docker compose logs --tail 200 app
python -m unittest discover -s tests -v
```

Check `GET /health` and reproduce the affected UI or API operation. The health endpoint only confirms that the HTTP server responds; it does not prove that task data persists or that AWS dependencies and routing are healthy. The current app has no external database integration.

### 3. Check the confirmed AWS runtime

Use read-only inspection first:

- For ECS, inspect service events, desired versus running task counts, task definition revisions, stopped-task reasons, container exit codes, and the configured CloudWatch log group/stream.
- For EKS, inspect the relevant deployment, pod events and status, container logs, image digest, and service/ingress routing.
- For App Runner or another platform, inspect its deployment events, active source/image revision, instance health, and application logs.
- Check load balancer target health, security groups/network paths, listener and health-check configuration, and IAM permissions only when evidence points to those areas.
- Review the actual pipeline execution and build logs. A successful build does not prove that the expected artifact was deployed or that it became healthy.

Use the platform's configured log and event sources; do not assume log group names, cluster names, service names, or regions.

### 4. Trace source changes and isolate the cause

From a clean or understood working tree, inspect recent changes:

```powershell
git status --short
git log --oneline --decorate -10
git show --stat <commit-sha>
git show <commit-sha>
git diff <known-good-sha>..<deployed-sha> --
```

Check the full commit SHA and examine changes to `app.py`, `static/index.html`, `Dockerfile`, `compose.yaml`, and any confirmed deployment configuration. Separate application defects from image/build problems, runtime configuration, networking, health checks, and IAM issues. Correlate timestamps with deployment and runtime events; do not attribute an incident to the latest commit without evidence.

### 5. Resolve and verify safely

State the evidence, root cause, and proposed smallest corrective action. Do not modify production resources, restart services, change IAM, or roll back without the required authorization and change process. If rollback is approved, use the known-good immutable artifact/revision through the normal deployment mechanism; do not rewrite shared Git history or rely on a mutable image tag.

After an approved change, verify deployment health, application logs, `/health`, the original failing operation, and relevant regression tests. Record the deployed artifact digest, source commit, action taken, and verification result.
