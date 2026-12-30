# Build a Self-Hosted GitHub Actions Runner System

## Objective

Build a lightweight, secure and cost-effective self-hosted GitHub Actions runner system using Docker.

The system must support multiple private GitHub repositories and run on a local Mac computer or a Linux VPS such as DigitalOcean Droplet.

Avoid Kubernetes, Jenkins and unnecessary infrastructure dependencies.

## Assumptions

Item 1 is confirmed. Items 2 and 3 are defaults; confirm them before implementation.

1. **Account type (confirmed):** repositories belong to a personal GitHub account, so only repository-level runners are available. Organization-level runners and runner groups are not.
2. **Docker in jobs:** the MVP gives jobs no Docker access. Phase 2 adds image builds through BuildKit. `services:`, `container:` jobs, `docker run` and Compose inside jobs are out of scope unless a project needs them.
3. **Dedicated host:** the runner host does not run production applications or databases.

## Technology Stack

- Docker and Docker Compose
- GitHub Actions self-hosted runners
- GitHub REST API
- Golang for runner management, if required. Evaluate GitHub's `actions/scaleset` client first (see Development Approach)
- YAML-based configuration
- Persistent Docker volumes

## Core Requirements

### 1. Ephemeral runners

- Create an isolated runner container for each GitHub Actions job.
- Use GitHub's ephemeral or just-in-time runner registration.
- Automatically remove the container after the job completes or fails.
- After unexpected container termination, clean up and restore runner capacity. Never rerun the interrupted job automatically, because it may repeat side effects such as deployments.
- On manager restart, reconcile existing containers and GitHub registrations without interrupting healthy jobs.
- Clean up expired runner registrations.
- Never reuse a completed runner registration.

### 2. Persistent dependency caching

Keep dependency caches outside disposable containers using Docker volumes.

Support:

- Go module cache
- Go compilation cache
- npm cache
- pnpm store
- Yarn cache
- Gradle cache
- Docker BuildKit cache

Deleting a runner container must not delete its dependency caches.

Cache isolation:

- Never share caches between repositories.
- Treat every shared cache as untrusted, because any job in the repository, including a pull request job, may have written to it.
- Run release and deployment jobs on a separate profile that mounts no shared cache.
- Do not treat a runner label as proof of trust. A pull request can change `runs-on`.

Cache keys and eviction:

- Key caches by repository, tool, toolchain version, operating system and architecture.
- Do not clear Go, npm, pnpm or other content-addressed caches when dependency files change.
- Evict caches by age and size, and only when no running job is using them.
- Define concurrent access for each cache. Where a tool does not support safe concurrent writers across containers, give each concurrent job its own cache or allow one writer at a time. Check Gradle specifically.

### 3. Runner images

Create configurable runner images with preinstalled build tools:

- Git
- GitHub CLI
- Golang
- Node.js
- npm, pnpm and Yarn
- Docker CLI and Buildx
- Common Linux build utilities
- JDK and Android SDK (mobile profile only; confirm Linux ARM64 support, otherwise limit this profile to AMD64)

Support version configuration and separate runner profiles for different project types.

Avoid installing the same tools during every job.

Runner updates:

- Pin the GitHub runner version in the image and rebuild when a new version is released.
- If automatic updates are disabled, update within 63 days of each release. GitHub stops assigning jobs to older runners, and may require critical security updates sooner.
- Warn before the installed version reaches that limit.

### 4. Multi-repository support

- Use repository-level runners, with a separate registration for each repository. Organization-level runners are out of scope unless the repositories move to an organization.
- Share host capacity fairly between repositories, so one busy repository cannot block the others.
- Allow multiple private repositories to share one host.
- Support custom runner labels.
- Restrict runner access to an explicit list of authorized repositories. Enforce it in the manager's configuration and by installing the GitHub App only on those repositories.
- Support different runner profiles for backend, frontend and mobile projects. Mobile means Android only on Linux runners.

### 5. Resource management

Make the following settings configurable:

- Maximum concurrent jobs
- CPU limits per container
- Memory limits per container
- Maximum job duration
- Maximum cache size, enforced by the manager because standard Docker volumes have no portable size limit
- Minimum available disk space

When the host reaches its resource limits, stop creating runners and leave jobs in GitHub's queue. Do not build a second job queue. GitHub fails jobs that stay queued for more than 24 hours, so alert well before then.

Never terminate healthy running jobs simply to free space.

### 6. Automatic cleanup

Implement automatic cleanup policies for:

- Completed runner containers
- Failed runner containers
- Expired runner registrations
- Unused Docker images
- Old build caches
- Temporary files

When disk usage reaches a configurable threshold, remove eligible unused resources and expired caches.

Label every container, volume, network and image this system creates. Cleanup must only delete resources carrying that label, and must never run a host-wide Docker prune.

If disk space is still below the minimum after cleanup, stop accepting jobs and send an alert.

Never remove active containers, active volumes, or production application data.

Provide a dry-run cleanup command.

### 7. Security

- Run containers as non-root where possible.
- Use minimum required GitHub permissions. Repository-level runners need the `administration` permission, which also allows changes to repository settings, so treat the GitHub App private key as highly sensitive.
- Limit each installation token to the one repository and the permissions it needs.
- Prefer GitHub App authentication with short-lived tokens.
- Never hardcode credentials or tokens.
- Prevent runner jobs from accessing the host filesystem, production databases or unrelated secrets.
- Restrict execution to trusted private repositories.
- Never mount the host Docker socket in a job container, and never run job containers in privileged mode.
- Use an isolated BuildKit builder or another secure build mechanism. Do not share a builder between repositories.
- Verify webhook signatures if webhooks are used.
- Ensure sensitive information is not exposed in logs.

Manager trust boundary:

- The manager needs Docker API access, which is effectively root on the host. Treat it as a trusted component and keep it minimal.
- Job containers must not be able to reach the manager, its Docker API or its GitHub App private key.
- Pass a job container only its own single-use runner configuration.

Network isolation:

- Allow job containers outbound internet access, but block the host, local network, cloud metadata endpoints and other containers. The job's own isolated builder is the only exception.
- Verify these rules separately on Linux and on Docker Desktop for Mac.

Containers share a kernel and are not a complete security boundary. Do not run code from public forks or unknown contributors, and do not host production workloads on the same machine.

Treat AI-generated pull request code as potentially unsafe until validated.

### 8. Monitoring

Provide visibility into:

- Running jobs
- Queued jobs
- Completed and failed jobs
- CPU utilization
- Memory utilization
- Disk utilization
- Cache size
- Build duration
- Runner availability

Provide structured logs and optional Slack webhook notifications.

### 9. Platform compatibility

Support:

- Linux AMD64
- Linux ARM64
- Apple Silicon Mac through Docker Desktop or a Linux VM

Support cross-platform Docker image builds where necessary.

Document that Linux containers on macOS cannot execute native Xcode or iOS builds. Those require a separate native macOS runner.

## Suggested Project Structure

This structure is provisional. Finalize it after the review of existing solutions, and omit packages that a reused component makes unnecessary.

```text
github-action-runner/
├── cmd/
│   └── manager/
├── internal/
│   ├── github/
│   ├── runner/
│   ├── docker/
│   ├── scheduler/
│   ├── cache/
│   ├── cleanup/
│   ├── config/
│   └── monitoring/
├── images/
│   ├── base/
│   ├── golang/
│   ├── nodejs/
│   └── android/
├── configs/
│   └── config.example.yaml
├── scripts/
│   ├── setup.sh
│   ├── cleanup.sh
│   └── healthcheck.sh
├── examples/
│   └── workflows/
├── docker-compose.yml
├── Dockerfile
├── .env.example
├── Makefile
├── AGENTS.md
└── README.md
```

## Deliverables

1. Working Docker Compose configuration.
2. Runner Dockerfiles.
3. Automatic runner lifecycle management.
4. GitHub authentication and registration.
5. Persistent dependency caching.
6. Resource limits and safe cleanup.
7. Example Golang and Next.js GitHub Actions workflows.
8. Installation guide for macOS and Ubuntu.
9. Unit and integration tests.
10. Security and operational documentation.

## Development Approach

### Phase 0: Evaluate existing solutions

Review maintained open-source runner solutions and official GitHub documentation. Prefer reusable components over building a custom orchestration system unnecessarily.

Evaluate [`actions/scaleset`](https://github.com/actions/scaleset) first. It is GitHub's Go client for runner scale sets, polls GitHub instead of requiring a public webhook endpoint, and does not need Kubernetes. It is in public preview, so confirm its current status and that it supports repository-level scale sets on a personal account and the required custom labels. Use webhooks only if polling is unsuitable.

Check GitHub's current Actions billing page. GitHub announced a per-minute charge for self-hosted runners on private repositories in December 2025, then postponed it. Include any active charge in the cost estimate.

Record the decision and reasons before writing the manager.

### Phase 1: MVP

Implement the smallest working system:

- One repository
- One Linux architecture
- One Go or Node.js profile
- One ephemeral runner at a time
- One persistent dependency cache
- No Docker access inside jobs

The MVP is complete when tests show that:

1. Each job runs in a new container, which is removed after success, failure or timeout.
2. A second run reuses the dependency cache.
3. Killing the job container or restarting the manager leaves no stale container or runner registration, and a manager restart does not interrupt a healthy job.
4. A job cannot reach the Docker socket, host filesystem, local network, cloud metadata or GitHub App private key.
5. Cleanup dry-run lists only resources labelled by this system and deletes nothing.

### Phase 2: Expansion

After the MVP passes, add multiple repositories and concurrent runners, the remaining profiles and architectures, isolated image builds, monitoring and notifications.

"Autoscaling" means starting runners on one host up to its configured limits. Creating additional hosts automatically is out of scope.

Prioritize simplicity, security, maintainability and low infrastructure cost.

Do not deploy to production or create paid cloud resources without explicit approval.
