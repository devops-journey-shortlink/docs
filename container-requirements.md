# Container requirements - what is left for you to write

The application code for `link-api` and `link-web` is finished and verified. The two Dockerfiles
and the Compose wiring are **not**, on purpose: they are sprint-01 tasks T-03 and T-04, and they
are the part of this project the course is actually teaching. What follows is the requirement
list, not the answer.

Governing documents: **IRD-003** sections 4, 5, 6, 7 and 10 - **DOP-001** acceptance criterion 13
("a clean checkout, one `docker compose up`, all three components healthy, no manual steps").

---

## First, a gap to close before anything else

`.env.example` currently lists three keys: `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`.

T-02 requires **every key from IRD-001 section 2**. A fresh clone must be able to read that file
and know what the stack needs. Missing today: the `SPRING_DATASOURCE_*` trio, `APP_SHORT_DOMAIN`,
`APP_IP_HASH_SALT`, `APP_CORS_ALLOWED_ORIGINS`, and `API_BASE_URL` for `link-web`. Placeholders
only - no real value, and `.env` stays untracked.

While you are there: `APP_IP_HASH_SALT` is a secret by IRD-001 section 2. Decide where it comes
from and record it.

---

## T-03 - Dockerfile for `link-api`

Build context: the `link-api` repository root. `.dockerignore` is already written.

| # | Requirement | Where it comes from |
|---|---|---|
| 1 | Multi-stage: a Maven build stage and a separate runtime stage | IRD-003 section 4 |
| 2 | Runtime stage on a **JRE** image, not a JDK | IRD-003 section 4 |
| 3 | Both base images pinned to an explicit tag - never `latest` | IRD-003 section 4 |
| 4 | Dependencies resolved in a layer **before** the source is copied | IRD-003 section 4 |
| 5 | Runs as a non-root user | IRD-003 section 4 |
| 6 | No secret in any layer | IRD-003 section 4 |
| 7 | Built with the committed `mvnw`, so the build needs no local Maven | IRD-001 section 1 |
| 8 | Container listens on the port from `SERVER_PORT`, default 8080 | IRD-003 section 10 |

Questions the Dockerfile has to answer, and that you should be able to answer out loud:

- Requirement 4 is the one people skip. Which two Maven commands does it take, and what exactly
  goes wrong in CI if you copy `src/` before resolving dependencies?
- A JVM service takes 5-15 seconds to start. Which probe does that break if you get it wrong, and
  what is the setting that fixes it?
- `mvnw` downloads Maven itself on first run. What does that do to a build with no network, and
  what would you change if CI had none?

> A `.gitattributes` was added to both repositories, pinning `mvnw` and every `*.sh` to LF. This
> machine has `core.autocrlf=true`, so without it git would hand the next checkout a CRLF `mvnw`
> and the Maven build stage would fail with `#!/bin/sh: not found` - an error that names the
> shebang and says nothing about line endings. That one is fixed for you; the exec bit below is
> not.

Done when: the image builds; `docker image inspect` shows a non-root user; there is no `javac` in
the runtime layer; and the container starts and answers `/actuator/health/readiness` with 200
once PostgreSQL is reachable.

---

## Dockerfile for `link-web`

Build context: the `link-web` repository root. `.dockerignore`, `nginx/default.conf` and
`docker-entrypoint.sh` are already written.

| # | Requirement | Where it comes from |
|---|---|---|
| 1 | No build stage - static files are copied into an nginx image as-is | IRD-003 section 4 |
| 2 | Base image pinned to an explicit tag | IRD-003 section 4 |
| 3 | Runs as a non-root user | IRD-003 section 4 |
| 4 | `nginx/default.conf` replaces the stock `conf.d/default.conf` | IRD-002 section 1 |
| 5 | `docker-entrypoint.sh` runs **before** nginx and `exec`s it | IRD-002 section 2 |
| 6 | The same image runs in every environment - nothing environment-specific baked in | IRD-002 section 6 |
| 7 | Container port 80 | IRD-003 section 10 |
| 8 | `docker-entrypoint.sh` is executable inside the image | see the third trap below |

Three traps here:

- The entrypoint writes `config.js` and `healthz` **into the web root**. A non-root user cannot
  write to a directory it does not own. What does the Dockerfile have to do about that?
- Requirements 3 and 7 are in tension. A non-root process cannot bind port 80 on most base
  images. Resolve it - and if your resolution changes the port, **update IRD-003 section 10
  first**, because the document decides the port, not the image.
- `git config core.filemode` is `false` on this machine, so git records `docker-entrypoint.sh` as
  mode `100644` - not executable - no matter what the working-tree permissions look like. The
  image therefore cannot rely on the checked-out bit. There are two ways to fix it in the
  Dockerfile and one way to fix it in git; pick one and say why.

Done when: `docker run -e API_BASE_URL=... <image>` serves `/healthz` with `ok` and a `config.js`
carrying exactly that URL, and starting it with no `API_BASE_URL` fails immediately with a
readable message instead of serving a broken page.

---

## T-04 - Compose wiring

`docker-compose.yml` already has `db` with a named volume and a `pg_isready` health check. Add the
two services.

| # | Requirement | Where it comes from |
|---|---|---|
| 1 | `link-api` built from `link-api/`, `link-web` from `link-web/` | IRD-003 section 6 |
| 2 | `link-api` depends on `db` with `condition: service_healthy` | IRD-003 section 6 |
| 3 | `link-web` depends on `link-api` with `condition: service_healthy` | IRD-003 section 6 |
| 4 | Every service declares a health check - a service without one cannot be waited on | IRD-003 section 6 |
| 5 | `link-api` health check hits `/actuator/health/readiness`, with a start period longer than the measured cold start | IRD-003 section 3 |
| 6 | `link-web` health check hits `/healthz` | IRD-003 section 3 |
| 7 | Ports: 8080:8080, 3000:80, 5432:5432 | IRD-003 section 10 |
| 8 | One user-defined bridge network; services address each other by service name | IRD-003 section 6 |
| 9 | All configuration from `.env`; no value hardcoded in the Compose file | IRD-003 section 7 |
| 10 | No image reference uses `latest` | IRD-003 section 5 |

The one that will bite you: `link-api` and `link-web` need **different** values for the same
logical thing. `link-api` reaches the database as `db:5432`, but the browser reaches `link-api` as
`localhost:8080` - not `link-api:8080`, which the browser cannot resolve. Write down which value
belongs to a container-to-container call and which belongs to the browser before you fill them in.

Second one: the `link-api` image tag. IRD-003 section 5 says the only tag ever deployed is the
short git SHA. Decide now how Compose gets that tag, because the answer shapes the Week 5
pipeline.

Done when: from a cold start on a clean checkout, `docker compose up` brings all three to healthy
with no manual step, `link-api` never crashes on a not-yet-ready database, and the UI at
`localhost:3000` can create a link, list it, open its stats and disable it.

---

## How to check your work

Bring the stack up and walk DOP-001 acceptance criteria 1 to 13 by hand. The application code
passes all of them already - `./mvnw verify` in `link-api` runs 48 tests against a real
PostgreSQL - so anything that fails at this point is a container or wiring problem, which is
exactly the signal you want.
