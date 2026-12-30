# GitHub Actions Runner

A lightweight, self-hosted GitHub Actions runner system for multiple private repositories. It uses Docker on a single Mac or Linux host, without Kubernetes or Jenkins.

> **Status: planning.** Nothing is implemented yet, so there is nothing to install or run. The design below describes the intended system. See [docs/spec.md](docs/spec.md) for the full requirements.

## How it will work

1. A workflow job waits in GitHub's queue.
2. When the host has capacity, the manager starts a new container with a single-use runner registration.
3. The container runs that one job, using dependency caches stored in Docker volumes.
4. The manager removes the container when the job succeeds, fails or times out. The caches remain for later jobs.

## Planned features

- A new, isolated container for every job
- Persistent caches for Go, npm, pnpm, Yarn, Gradle and BuildKit, never shared between repositories
- Runner profiles for backend, frontend and Android projects
- Configurable limits for concurrency, CPU, memory, job duration, cache size and disk space
- Automatic cleanup limited to resources this system created, with a dry-run command
- Monitoring, structured logs and optional Slack notifications

## Security model

- Use it only with trusted private repositories. Containers share the host's kernel and are not a complete security boundary.
- Use a dedicated host that runs no production applications or databases.
- Jobs get no access to the host Docker socket, host filesystem, local network or GitHub App private key.
- Shared caches are treated as untrusted, so release jobs run without them.

## Platforms

| Platform | Planned support |
| --- | --- |
| Linux AMD64 | Yes |
| Linux ARM64 | Yes; Android tooling still to be confirmed |
| Apple Silicon Mac | Yes, through Docker Desktop or a Linux VM |
| Native Xcode and iOS builds | No; these need a separate native macOS runner |

The first version will not give jobs Docker access. Image builds are planned for a later phase. `services:`, `container:` jobs, `docker run` and Compose inside jobs are currently out of scope.

## Roadmap

- [ ] **Phase 0:** evaluate existing solutions, starting with [`actions/scaleset`](https://github.com/actions/scaleset), and record the decision
- [ ] **Phase 1:** MVP with one repository, one architecture, one Go or Node.js profile, one runner at a time and one persistent cache
- [ ] **Phase 2:** multiple repositories and concurrent runners, more profiles and architectures, image builds, monitoring and notifications

The MVP's completion checks are in [docs/spec.md](docs/spec.md#phase-1-mvp).
