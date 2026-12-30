# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Status

There is no code yet, so there are no build, lint or test commands. `docs/spec.md` is the source of truth. When the first code lands, replace this section with the real commands, including how to run a single test.

## What this is

A self-hosted GitHub Actions runner system for multiple private repositories, using Docker on a single Mac or Linux host. No Kubernetes or Jenkins.

## Before implementing

- The repositories are under a personal GitHub account (confirmed), so only repository-level runners are possible: no organization-level runners or runner groups.
- Two defaults in the "Assumptions" section of `docs/spec.md` are still unconfirmed: no Docker access inside MVP jobs, and a dedicated host. Confirm them with the user first.
- Work follows the phases in `docs/spec.md`: evaluate existing solutions (starting with `actions/scaleset`) and record the decision, then build the MVP, then expand. Do not write the manager before Phase 0 is decided, or add Phase 2 features before the MVP checks pass.
- The project tree in `docs/spec.md` is provisional. Do not scaffold it wholesale.
- Do not deploy to production or create paid cloud resources without explicit approval.

## Intended architecture

A trusted manager holds the GitHub App key (with the broad `administration` permission) and Docker API access. It creates one container per job, using a single-use runner registration, and removes it afterwards. Dependency caches live in Docker volumes that outlast those containers. GitHub holds the job queue; the manager only decides when there is capacity to start another runner.

These constraints cut across components:

- **Job containers are untrusted.** They never get the host Docker socket, privileged mode, or a route to the manager, host, local network, cloud metadata or other containers. An isolated image builder (Phase 2) is the only network exception.
- **Runner labels are not a trust boundary**, because a pull request can change `runs-on`. Every shared cache is therefore untrusted, and release jobs use a profile that mounts none.
- **Caches are never shared between repositories.** Changed dependency files do not invalidate content-addressed caches (Go, npm, pnpm).
- **Interrupted jobs are never rerun automatically.** Recovery means cleaning up and restoring runner capacity.
- **Cleanup only touches resources carrying this system's label.** Never run a host-wide Docker prune. If space is still low, stop accepting jobs and leave healthy ones running.
- **A manager restart must not interrupt running jobs.** It reconciles existing containers and GitHub registrations.
