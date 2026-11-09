# zarish-server: the ZarishHealth API, built from the `core` repository and shipped
# in a minimal runtime image.
#
# The build context is a checkout of `core` (task R-01), not of this repository:
#
#   docker build -f containers/zarish-server/Dockerfile -t zarish-server:dev /path/to/core
#
# Rules that apply to this file:
#
#   - Base images are pinned by digest. A tag can move; a digest cannot. Update a
#     digest deliberately, in its own commit, after reading the release notes
#     (`zarishhealth-dependency-management`).
#   - No secrets, no tokens and no real hostnames. Configuration arrives at run time
#     as environment variables and mounted files; a vault credential is injected by
#     the deploy task, never baked in.
#   - No Java and nothing JVM-based is installed here, ever (rule 14).

# --- build ---------------------------------------------------------------------
# rust 1.99-slim-bookworm, pinned 2026-10-19.
FROM rust:1.99-slim-bookworm@sha256:24707e70a4f1e23d9a7b25202ec43126d28a52294b96aad5c670df1fd1f1d400 AS build

WORKDIR /build

# The manifest set and the lockfile first, so the dependency layer is cached and
# only the workspace crates are rebuilt when the source changes.
COPY Cargo.toml Cargo.lock rust-toolchain.toml ./
COPY crates ./crates
# SQLx needs the migrations to embed them, and `.sqlx/` to compile offline.
COPY migrations ./migrations
COPY .sqlx ./.sqlx

RUN cargo build --locked --release --package zarish-server

# --- runtime -------------------------------------------------------------------
# debian bookworm-slim, pinned 2026-10-19.
FROM debian:bookworm-slim@sha256:734a72b3d6142a71993b4bc580ca01d8ca687f77a2c422d96a961d3376b179bc AS runtime

LABEL org.opencontainers.image.title="zarish-server" \
      org.opencontainers.image.description="The ZarishHealth HTTP API: /fhir, /api/v1, the MCP host and the well-known metadata" \
      org.opencontainers.image.source="https://github.com/zarishhealth/core" \
      org.opencontainers.image.licenses="Apache-2.0"

# `ca-certificates` is needed for outbound TLS; nothing else is installed, and the
# package lists are removed in the same layer.
#
# DL3008 asks for a pinned version. It is suppressed here on purpose: the base image
# is pinned by digest, but `apt-get update` still reads the live Debian archive, so an
# exact version would break the build as soon as Debian supersedes it — and this is
# the trust store, which must take security updates rather than be frozen. Reproducibility
# comes from the digest; freshness of the trust store comes from here.
# hadolint ignore=DL3008
RUN apt-get update \
    && apt-get install --no-install-recommends --yes ca-certificates \
    && rm -rf /var/lib/apt/lists/*

COPY --from=build /build/target/release/zarish-server /usr/local/bin/zarish-server

# Unprivileged, and never root. The uid is fixed so a mounted volume keeps its owner
# across image rebuilds.
RUN groupadd --system --gid 10001 zarish \
    && useradd --system --uid 10001 --gid 10001 --no-create-home zarish
USER 10001:10001

EXPOSE 8080

ENTRYPOINT ["/usr/local/bin/zarish-server"]
