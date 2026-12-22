# docs

Written documents for the Short Link project — the things a **person reads**.

| File | What it is |
|---|---|
| `architecture.md` | Component diagram, request paths, data model |
| `sprint-01.md` | Sprint 1 scope, task list, estimates, acceptance criteria |
| `container-requirements.md` | Requirement brief for sprint-01 T-02/T-03/T-04 (historical — written before those tasks were done) |

## Where the deployment artifacts live

`docker-compose.yml` and `.env.example` moved to the **`infra`** repo on 2026-09-26:
https://github.com/devops-journey-shortlink/infra

The boundary: `docs` holds what a person reads, `infra` holds what a machine runs. Kubernetes
manifests and Helm values live in `infra` too.

Older documents in this repo still refer to those two files by name. Those references are left
as written — they are a record of what the task looked like at the time, not a live path.

## Governing documents

**DOP-001**, **IRD-001** (`link-api`), **IRD-002** (`link-web`), **IRD-003** (infrastructure) —
all in Notion. Read DOP-001 plus the relevant IRD before implementing anything.
