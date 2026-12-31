FROM docker.io/jdxcode/mise:2026.12.23@sha256:dd4b1599cfb3b0d7c06ce8bb91e1bae6d54a871c9734daab45143dfcd176f8b9 AS mise

# Keep this tag on the Optio release that dind-entrypoint.sh and fakerk.py come
# from. Renovate does not auto-merge it (.renovaterc.json5).
FROM ghcr.io/jonwiggins/optio-agent-base:0.30.0@sha256:556ebd059452bf92534947bb839cc55dff4951294dd80cd2125e77629a8b89d1

USER root

# The same layer as Optio's images/dind.Dockerfile (v0.30.0): dockerd for
# Docker-in-Docker repo pods, so Testcontainers can start containers.
# The system libraries that a mise-installed .NET needs, as in Optio's
# images/dotnet.Dockerfile: without libicu, dotnet stops at start.
RUN apt-get update \
    && apt-get install -y --no-install-recommends docker.io iptables fuse-overlayfs \
        libicu74 libssl3t64 zlib1g libgssapi-krb5-2 tzdata \
    && rm -rf /var/lib/apt/lists/* \
    && mkdir -p /var/lib/docker /var/run

# Each repository installs its own toolchain with mise from its mise.toml.
# The data directory stays in /home/agent, the repo pod's volume, so a pod
# restart reuses the installed tools.
COPY --from=mise /usr/local/bin/mise /usr/local/bin/mise

# Optio starts dockerd through this entrypoint (apps/api/src/services/dind-pod.ts).
# Copied from images/ at Optio v0.30.0 (MIT licence). dind-entrypoint.sh has
# one local change, /usr/bin/python3 for fakerk.py (see the README). Keep it
# when you copy a new release.
COPY dind-entrypoint.sh /opt/optio/dind-entrypoint.sh
COPY fakerk.py /opt/optio/fakerk.py
RUN chmod +x /opt/optio/dind-entrypoint.sh

# The OpenCode provider for the in-cluster LLMKube ModelRouter. Optio runs
# a repo's setup commands only in repo pods, so its other pods (the Optio
# Agent chat, PR reviews) get the provider only from the image.
# OPENCODE_CONFIG_DIR is read next to the per-run OPENCODE_CONFIG that Optio
# sets. OpenCode writes a .gitignore into the folder, so agent owns it.
COPY --chown=agent:agent opencode.json /opt/opencode/opencode.json

USER agent

# Testcontainers starts its Ryuk cleanup container as privileged by default.
# The nested dockerd cannot start privileged containers (runc fails
# to reopen /dev/null), so Ryuk runs unprivileged.
ENV DOCKER_HOST=unix:///var/run/docker.sock \
    TESTCONTAINERS_RYUK_CONTAINER_PRIVILEGED=false \
    MISE_YES=1 \
    MISE_TRUSTED_CONFIG_PATHS=/workspace \
    OPENCODE_CONFIG_DIR=/opt/opencode \
    PATH=/home/agent/.local/share/mise/shims:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

ENTRYPOINT ["/opt/optio/dind-entrypoint.sh"]
