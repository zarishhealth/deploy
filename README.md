# deploy

Everything needed to run the server and to build a field image — and **nothing that
is secret**. `CATALOGUE.md` §3.10 has the layout.

| Path | What it is | Status |
| --- | --- | --- |
| `containers/zarish-server/Dockerfile` | The API image, built from the `core` repository | ready; image build not run |
| `images/field-pi/` | The Raspberry Pi image for a camp site | placeholder |
| `provisioning/ansible/` | Bare-metal and field-laptop setup | placeholder |
| `infra/opentofu/` | The central tier | only after the hosting decision |
| `backup/` | Client-side encrypted backup and restore | placeholder; waits on `D-10` |
| `monitoring/prometheus/`, `monitoring/grafana/` | Metrics and dashboards | placeholder |
| `policies/` | OPA rules | Phase 2 |

`kubernetes/` and `gitops/` arrive in Phase 2, once a central cluster exists.

## The server image

The build context is a checkout of `core`, not of this repository:

```sh
docker build -f containers/zarish-server/Dockerfile -t zarish-server:dev ../core
docker run --rm -p 8080:8080 zarish-server:dev
```

Base images are pinned by digest. A tag can move; a digest cannot. Update a digest in
its own commit, after reading the release notes (`zarishhealth-dependency-management`).

The build needs a `core` checkout whose `Cargo.lock` resolves the workspace; it runs
`cargo build --locked --release --package zarish-server`. The runtime image is
`debian:bookworm-slim` plus the `zarish-server` binary, runs unprivileged as uid
10001, listens on 8080 and installs no JVM.

## Verify

```sh
scripts/check.sh                    # shell, hadolint, naming, reuse, gitleaks
scripts/check.sh shell              # only the named check
```

No workflow is committed: the checks run on the machine that made the change. `shell`
runs `shellcheck` over every `*.sh` in the repository and `hadolint` over every
`Dockerfile`; a tool that is missing is reported as **skipped**, never as passing.

## Rules

- **No secrets, ever.** No token, no password, no key, no `.env` with real values, no
  Cloudflare tunnel token. Only `*.example` files with placeholders are committed, and
  the examples are obviously fake.
- **No real hostnames.** Use a placeholder in an example; the real value is set at the
  site. The API host stays `{API_ORIGIN}` until decision `D-01` names it.
- The container registry host is not decided here either: it is a placeholder in the
  build command and a setting in the deployment.
- Cloudflare and DNS work is the maintainer's; nothing in this repository logs in to
  Cloudflare or creates a token.
- No Java and nothing JVM-based is installed in an image (rule 14).
