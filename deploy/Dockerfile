# SPDX-FileCopyrightText: 2026 digitalgrease
# SPDX-License-Identifier: AGPL-3.0-or-later
#
# Multi-stage build. The runtime stage carries the burn engines because the
# same image runs both `serve` and `burn-worker`; only the worker container
# ever receives a device, so the server cannot use them.
#
# Every base image is pinned by digest, so a release rebuilt from its tag uses
# the same bases, and the SBOM and SOURCES.md name exactly what shipped. The
# tag beside each digest says what it is; to move to newer bases, pull the
# tag and replace the digest with `docker image inspect --format
# '{{index .RepoDigests 0}}' <tag>`.

# The web UI: a static build, served by the server from the same origin as
# the API. Node exists only in this stage; the runtime image has none.
FROM node:26-trixie-slim@sha256:5adad64f9a1fca2d51972caa65983634c8a774eb300d72b20f7f2a0f60368072 AS web
WORKDIR /web
RUN npm install --global pnpm@11.28.11
# Dependencies first, from the lockfile alone, so they are cached across
# source changes. pnpm-workspace.yaml carries the install-script allowlist.
COPY web/package.json web/pnpm-lock.yaml web/pnpm-workspace.yaml ./
RUN pnpm install --frozen-lockfile
COPY web ./
RUN pnpm build

FROM rust:1.100-trixie@sha256:d8efef4176c256ac3b3a94cb964ce570e37906df5a818b4e8a0993a886b5932f AS build
WORKDIR /src

# Cache dependencies separately from source.
COPY Cargo.toml Cargo.lock rust-toolchain.toml ./
COPY crates ./crates
COPY migrations ./migrations
RUN cargo build --release --locked -p tangible-app
# The licence notices of every crate compiled in, from the sources the build
# just used, so they always match the binary. MIT and Apache-2.0 require them
# to travel with it.
COPY deploy/third-party-notices.py ./deploy/
RUN python3 deploy/third-party-notices.py > THIRD_PARTY_NOTICES-rust.txt

# pg_dump and pg_restore, which take and restore copies of the database
# (ADR 0026), from Debian's postgresql-client-17: 17, the major version of
# the PostgreSQL the Compose files run, since pg_dump copies no newer
# server. Only those two programs go on to the runtime image. The package
# brings psql and the rest of PostgreSQL's client programs, and Perl, about
# 50 MB, for wrapper scripts Tangible never runs. The version is kept, so
# the runtime installs the library the two use from the same build.
FROM debian:trixie-slim@sha256:f6b08b09a05725f9431502d3b5714f5c4576e82c1a84fa1debe0c24a7e0c3ec4 AS pg-tools
RUN apt-get update \
 && apt-get install --no-install-recommends -y postgresql-client-17 \
 && dpkg-query -W -f '${Version}' postgresql-client-17 > /postgresql-client-version \
 && rm -rf /var/lib/apt/lists/*

FROM debian:trixie-slim@sha256:f6b08b09a05725f9431502d3b5714f5c4576e82c1a84fa1debe0c24a7e0c3ec4 AS runtime

# xorriso for ISO-oriented workflows, cdrdao for DAO/audio/mixed-mode CD,
# mame-tools for chdman, which makes CHD derivatives (it brings SDL2 and its
# libraries, about 75 MB; Debian builds chdman only in that package).
# ca-certificates for TLS to the database and integration endpoints.
# libpq5, and the compression and TLS libraries, for pg_dump and pg_restore
# (the pg-tools stage above). libpq5 is built from the same Debian source,
# postgresql-17, so it is pinned to the version the two programs came from:
# SOURCES.md and the vulnerability scan, which read the installed packages,
# then name the source and version of all three. A local build whose
# pg-tools stage was cached before a newer PostgreSQL release reached the
# archive fails here, for want of that version: rebuild with
# --no-cache-filter pg-tools. The release builds without a cache.
#
# Installed from distro packages on purpose: publishing this image conveys
# object code for every GPL binary in it, and distro packaging means the
# corresponding source is already archived upstream. pg_dump and pg_restore
# are Debian's own builds too, from the package named above.
#
# NEVER ADD, in any form:
#   cdrtools / cdrkit / wodim / genisoimage  CDDL+GPL mix, not distributable
#   cdrdao built --with-libscg               same CDDL problem
#   ffmpeg --enable-nonfree                  makes the whole image
#                                            unredistributable
#   unrar                                    binds RARLAB source; non-free
#   libdvdcss / libaacs / libbdplus          never in the published image;
#   dvdbackup                                an operator who wants to rip
#                                            encrypted discs builds
#                                            deploy/decryption/Dockerfile,
#                                            and the release refuses an
#                                            image holding any of them
# Adding any of these breaks distribution of the entire image, not just the
# one package. Adding to this list is a licence decision, not a build tweak.
#
# The upgrade applies Debian security fixes published since the base image
# was cut: Debian refreshes its images about monthly, its security archive
# daily, and the release workflow refuses an image with a fixable high or
# critical vulnerability. SOURCES.md is read from the built image, so it
# names the upgraded versions.
COPY --from=pg-tools /postgresql-client-version /tmp/postgresql-client-version
RUN apt-get update \
 && apt-get upgrade -y \
 && apt-get install --no-install-recommends -y \
      xorriso \
      cdrdao \
      mame-tools \
      ca-certificates \
      "libpq5=$(cat /tmp/postgresql-client-version)" \
      liblz4-1 \
      libssl3t64 \
      libzstd1 \
      zlib1g \
 && rm -rf /var/lib/apt/lists/* /tmp/postgresql-client-version

# Where Debian's package puts them, which is where the server looks
# (TANGIBLE_POSTGRES_TOOLS_DIR). Each must start, every library found.
COPY --from=pg-tools /usr/lib/postgresql/17/bin/pg_dump /usr/lib/postgresql/17/bin/pg_restore \
     /usr/lib/postgresql/17/bin/
RUN set -e; for tool in pg_dump pg_restore; do \
      "/usr/lib/postgresql/17/bin/$tool" --version; \
      if ldd "/usr/lib/postgresql/17/bin/$tool" | grep 'not found'; then exit 1; fi; \
    done

# Unprivileged by default. The worker gains device access through the device
# mapping in compose.hardware.yaml, not through user privilege. The group's
# number is fixed too, as it always was: compose.yaml's backup service joins
# it to share the backups volume with the server (ADR 0026).
RUN groupadd --system --gid 999 tangible \
 && useradd --system --create-home --uid 10001 --gid tangible tangible

# The directories the Compose files mount named volumes on, created here and
# owned by the user the process runs as. Docker gives a new named volume the
# ownership of the directory it is mounted over, and a directory the image
# does not have is created owned by root: the first end-to-end run found the
# server refused its own library ("Permission denied") on a fresh deployment,
# and the worker's state volume would have failed the same way.
# The database-password directory stays readable by others: PostgreSQL reads
# its password there as its own user. `tangible init` makes the key in the
# secrets directory readable by this user alone. The backups directory is
# its group's and setgid, as the backup service makes the volume, so a volume
# made from it is shared the same way.
RUN mkdir -p /var/lib/tangible/library /var/lib/tangible/staging /var/lib/tangible/secrets \
      /var/lib/tangible/database-password /var/lib/tangible/backups /var/lib/tangible-worker \
 && chown -R tangible:tangible /var/lib/tangible /var/lib/tangible-worker \
 && chmod 2770 /var/lib/tangible/backups
USER tangible

COPY --from=build /src/target/release/tangible /usr/local/bin/tangible
COPY --from=web /web/build /usr/share/tangible/web
# Third-party licence notices: the Rust crates in the binary, and the
# JavaScript bundled into the web UI (also served beside it). Debian's own
# packages keep theirs under /usr/share/doc as usual.
COPY --from=build /src/THIRD_PARTY_NOTICES-rust.txt /usr/share/doc/tangible/
COPY --from=web /web/build/THIRD_PARTY_NOTICES.txt /usr/share/doc/tangible/THIRD_PARTY_NOTICES-web.txt
COPY LICENSE /usr/share/doc/tangible/LICENSE

# Serve the UI built above. Unset it to run the API alone.
ENV TANGIBLE_WEB_ROOT=/usr/share/tangible/web

# Set by the release workflow; a local build says what it is not. Last, so
# a new version or revision does not rebuild the layers above.
ARG VERSION=dev
ARG REVISION=unknown
ARG CREATED=unknown

# The same, for the program itself: issue reports and diagnostics name the
# build they come from. `dev` and `unknown` read as a local build.
ENV TANGIBLE_BUILD_VERSION=${VERSION} \
    TANGIBLE_BUILD_REVISION=${REVISION}

# Where the Corresponding Source is: this image conveys object code for every
# GPL program in it, and for Tangible itself under the AGPL. SOURCES.md, with
# each release, lists the Debian source package of everything installed.
LABEL org.opencontainers.image.title="Tangible" \
      org.opencontainers.image.description="Self-hosted disc-image preservation, cataloguing and burning" \
      org.opencontainers.image.source="https://github.com/digital-grease/tangible" \
      org.opencontainers.image.url="https://github.com/digital-grease/tangible" \
      org.opencontainers.image.licenses="AGPL-3.0-or-later" \
      org.opencontainers.image.vendor="digitalgrease" \
      org.opencontainers.image.version="${VERSION}" \
      org.opencontainers.image.revision="${REVISION}" \
      org.opencontainers.image.created="${CREATED}"

ENTRYPOINT ["tangible"]
CMD ["serve"]
