# Architecture — Short Link

**Project:** Short Link (URL shortener with per-channel click analytics)
**Owner:** Tho Chau (solo)
**Last updated:** 2026-12-22 (Day 21 audit against DOP-001)

## System diagram

```mermaid
graph TD
  Creator([Creator - online seller])
  Visitor([Visitor - buyer clicking from Facebook/Zalo])

  subgraph Services
    WEB["link-web<br/>nginx - static HTML/JS<br/>port 8080"]
    API["link-api<br/>Spring Boot<br/>port 8080"]
  end

  subgraph Storage
    PG[("PostgreSQL 15<br/>schema shortlink<br/>port 5432")]
  end

  Creator -->|"1 - load page"| WEB
  Creator -->|"2 - POST /links, GET stats (browser fetch)"| API
  Visitor -->|"3 - GET /r/code  HOT PATH"| API
  API -->|"4 - SELECT link WHERE code"| PG
  API -.->|"5 - INSERT click (async, fire-and-forget)"| PG
```

## How to read this diagram

- **Solid arrow** = synchronous call. The caller waits. Every solid arrow on a
  request's path is a place that can fail the whole request.
- **Dashed arrow** = asynchronous. The caller does not wait. Failure here
  degrades analytics only — never the redirect.
- **Cylinder** = stateful component. Everything else is stateless and can be
  killed and restarted at any time without data loss.
- **Ports** are container ports. Under Docker Compose `link-web` is published on
  host port 3000 for local work. On Kubernetes, calls 1–3 enter through one
  Ingress host that routes by path (IRD-003 §12.2). The logical flow is the same.

## Why the visitor does not go through link-web

`link-web` serves the creator UI only. The redirect path `GET /r/{code}` is hit
directly on `link-api` from wherever the short link was posted (Facebook, Zalo,
SMS, a printed QR code). Consequences:

- `link-web` can be down and the redirect still works. The two services have
  different criticality and will get different replica counts in Kubernetes.
- The hot path has no authentication and no frontend hop — it is the shortest
  possible path: one HTTP request, one indexed lookup, one 302.

## State ownership

| Component | Stateless? | Owns |
|---|---|---|
| `link-web` | Yes | UI only. No database, no business rules. |
| `link-api` | Yes | All data: tables `link` and `click`. All business rules. |
| PostgreSQL | **No** | The only stateful component in the system. |

## Planned evolution

| When | Change | Why |
|---|---|---|
| ~~Week 4~~ Week 6-7 | Click write moves from an in-process background task to a durable queue | An in-process queue is lost when the pod is killed. **Not done in Week 4**, which went to EKS, Bash and Terraform. Carried to Week 6-7, where the row below makes Redis the click queue anyway. |
| Week 6-7 | Redis added as cache-aside in front of `SELECT link WHERE code` | Measurable p99 improvement on the hot path |
| Week 6-7 | Redis also becomes the click event queue | Survives pod restarts; decouples write spikes |

Redis is **not** in the diagram above because it does not exist yet. The diagram
describes the system as built, not as hoped for.
