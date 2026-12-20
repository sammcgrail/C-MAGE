# syntax=docker/dockerfile:1.7
#
# C-MAGE web app: the pipeline image plus a small FastAPI front end.
#
# Build from the REPOSITORY ROOT so the pipeline and its UI ship together:
#
#     docker build -t cmage:allinone -f Dockerfile.allinone .        # the pipeline
#     docker build -t cmage-webapp   -f webapp/Dockerfile .          # this image
#
# or, with compose:  docker compose -f webapp/docker-compose.yml up --build -d
#
# The base image already carries the three stage environments under
# /opt/cmage/.venvs and the model weights, so this layer only adds the web
# server's own (pure-Python) dependencies and the app itself. Point BASE_IMAGE
# at any image built from Dockerfile.allinone.
ARG BASE_IMAGE=cmage:allinone
FROM ${BASE_IMAGE}
# Build steps need root even when BASE_IMAGE is an earlier build of THIS image
# (which ends in USER 10001).
USER root

ENV CMAGE_ROOT=/opt/cmage \
    CMAGE_DATA=/data \
    CMAGE_PORT=8080 \
    DECIMER_CACHE=/opt/cmage/models/decimer/mask_rcnn_molecule.h5 \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

# review-2026-11-01 #280: web venv pinned to the newest 3.12 patch (uv 0.11.29 only knew 3.12.13), and
# apt-get upgrade pulls Debian security fixes the base layer lacks (brotli KEV, openssl).
# uv comes from its official image; the base image deliberately does not ship it.
COPY --from=ghcr.io/astral-sh/uv:0.13.9 /uv /usr/local/bin/uv
# uv's managed interpreter goes beside the base image's own (/opt/python), not
# under /root/.local: the server runs as an unprivileged user (see USER below),
# and /root is mode 700, so a venv whose python lives there cannot even start.
ENV UV_PYTHON_INSTALL_DIR=/opt/python

WORKDIR /opt/cmage

# The web layer gets its own interpreter + venv so nothing is added to the
# stage environments (their pins are load-bearing).
COPY webapp/requirements.txt /opt/cmage/webapp/requirements.txt
RUN --mount=type=cache,target=/var/cache/uv \
    UV_CACHE_DIR=/var/cache/uv uv venv --clear /opt/cmage/webapp/.venv --python 3.12.16 \
    && UV_CACHE_DIR=/var/cache/uv VIRTUAL_ENV=/opt/cmage/webapp/.venv uv pip install -r /opt/cmage/webapp/requirements.txt \
    && apt-get update && apt-get upgrade -y && apt-get install -y --no-install-recommends curl && rm -rf /var/lib/apt/lists/*

# Security floors for the inherited stage-3 venv. The web image is usually
# rebuilt on top of an earlier web image rather than a fresh cmage:allinone, so
# a pin added only to envs/uv/stage3-cxmolscribe.txt would never reach it.
# Exact versions: the build has no supply-chain cooldown of its own.
#   httpx2/httpcore2 2.18.0: CVE-2026-132651, CVE-2026-142020 (review #460).
#   soupsieve 4.1.1 (>=4.0.1 for CVE-2026-126189), pinned exact 2026-12-20 so a rebuild does not pull a release
#   still inside the 7-day PyPI cooldown.
RUN --mount=type=cache,target=/var/cache/uv \
    UV_CACHE_DIR=/var/cache/uv uv pip install --python /opt/cmage/.venv-ms/bin/python \
        "httpx2==2.18.0" "httpcore2==2.18.0" "soupsieve==4.1.1" \
    && uv pip check --python /opt/cmage/.venv-ms/bin/python

# Stage 3 cannot run alone: it reads stage 2's workbook to learn which crops to
# translate. This harness writes that workbook from raw images instead, which is
# how a single-structure image upload skips segmentation. One script, not the
# whole benchmarks tree -- that carries ~21 MB of corpus PDFs the app never uses.
COPY benchmarks/run_stage3_only.sh /opt/cmage/benchmarks/run_stage3_only.sh

COPY webapp/ /opt/cmage/webapp/
# The server parses anonymous uploads (PDFs and images up to the size limit),
# so it does not run as root. uid/gid 10001 own /data; on the host, chown the
# bind-mounted data directory to 10001:10001 before the first start.
RUN chmod +x /opt/cmage/webapp/entrypoint.sh \
    && (getent group 10001 >/dev/null || groupadd --gid 10001 cmage) \
    && (getent passwd 10001 >/dev/null || useradd --uid 10001 --gid 10001 --create-home --home-dir /home/cmage --shell /usr/sbin/nologin cmage) \
    && mkdir -p /data && chown 10001:10001 /data

ENV PATH=/opt/cmage/webapp/.venv/bin:$PATH \
    HOME=/home/cmage
USER 10001:10001
EXPOSE 8080
VOLUME ["/data"]
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s CMD curl -sf http://localhost:8080/api/health || exit 1
ENTRYPOINT ["/opt/cmage/webapp/entrypoint.sh"]
