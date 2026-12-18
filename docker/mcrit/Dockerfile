# syntax=docker/dockerfile:1
FROM ubuntu:24.04@sha256:224a1869083a311ef3f13648a154ba79832fbef6364d31493642ca03082da254 AS builder
ARG MCRIT_BRANCH

RUN apt-get update && apt-get install -y --no-install-recommends \
  build-essential \
  ca-certificates \
  git \
  libssl-dev \
  python3-dev \
  python3.12 \
  python3.12-venv \
  && rm -rf /var/lib/apt/lists/*

RUN python3.12 -m venv /opt/venv
ENV PATH="/opt/venv/bin:${PATH}"
# the venv's ensurepip ships pip only, and a pyproject.toml build needs setuptools>=77
RUN --mount=type=cache,target=/root/.cache/pip pip install -U setuptools

RUN git clone --depth 1 -b "${MCRIT_BRANCH}" --single-branch https://github.com/familiary/mcrit.git /opt/mcrit \
  && git -C /opt/mcrit rev-parse HEAD > /opt/mcrit/.git-revision \
  && rm -rf /opt/mcrit/.git
# waitress opens an IPv6 socket for "*", which fails with errno 97 where IPv6 is off, so bind IPv4 explicitly
RUN sed -i 's/listen="\*:8000"/listen="0.0.0.0:8000"/' /opt/mcrit/mcrit/__main__.py && grep -n "0.0.0.0:8000" /opt/mcrit/mcrit/__main__.py
# MCRIT >= 1.8.0 declares its dependencies in pyproject.toml, so a single editable
# install pulls them in - there is no requirements.txt to read anymore.
# Editable, because the entry scripts assemble the deployment's configuration into
# /opt/mcrit/mcrit/config/ and that has to be the config the running package reads.
# pytest is the "dev" extra's only part this image needs: /entry_test.sh runs the unit
# tests, and a non-root runtime user cannot install it at startup.
# smda pinned to 4.11.0: smda >= 5.0.2 raises ESCAPER_DOWNWARD_COMPATIBILITY to 5.0.2 for an
# ARM-only change, and MCRIT applies that one threshold to every architecture, so every sample
# would count as having stale minhashes and pichashes although the escapers produce the same
# output (familiary/mcrit#345). Lift the pin once MCRIT judges staleness per architecture.
RUN --mount=type=cache,target=/root/.cache/pip pip install -e /opt/mcrit "smda==4.11.0" pytest

# the configuration the installed MCRIT ships, kept before the entry scripts overwrite it so they
# can report settings that this repository's config/ has not caught up with
RUN cp -a /opt/mcrit/mcrit/config /opt/config.stock


FROM ubuntu:24.04@sha256:224a1869083a311ef3f13648a154ba79832fbef6364d31493642ca03082da254
ARG MCRIT_TAG

LABEL org.opencontainers.image.source="https://github.com/familiary/mcrit" \
      org.opencontainers.image.version="${MCRIT_TAG}" \
      org.opencontainers.image.licenses="GPL-3.0-only"

RUN apt-get update && apt-get install -y --no-install-recommends \
  ca-certificates \
  curl \
  libssl3 \
  locales \
  p7zip-full \
  python3.12 \
  && locale-gen en_US.UTF-8 \
  && rm -rf /var/lib/apt/lists/*

ENV LANG=en_US.UTF-8
ENV LC_ALL=en_US.UTF-8
ENV LANGUAGE=en_US.UTF-8
ENV PATH="/opt/venv/bin:${PATH}"
# don't create pyc files and immediately flush (log) buffers
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

COPY --from=builder /opt/venv /opt/venv
COPY --from=builder /opt/config.stock /opt/config.stock
COPY --from=builder /opt/mcrit /opt/mcrit

# sourced by the three entry scripts, so it needs no executable bit
COPY ./entry_common.sh /entry_common.sh
COPY ./entry_server.sh /entry_server.sh
COPY ./entry_worker.sh /entry_worker.sh
COPY ./entry_test.sh /entry_test.sh
RUN chmod +x /entry_server.sh /entry_worker.sh /entry_test.sh

# /opt/mcrit has to stay writable: the entry scripts assemble mcrit/config/ there, and the
# test entrypoint writes pytest's cache
RUN useradd -u 10001 -m mcrit && chown -R 10001:10001 /opt/mcrit

WORKDIR /opt/mcrit
USER 10001
