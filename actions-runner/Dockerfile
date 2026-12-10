FROM ghcr.io/home-operations/actions-runner:2.339.0@sha256:3e45750261eb93878836409c04d1cd7a36a1c4fa7e77de994d33cb8e70f9a1f2

USER root

# CGO needs both a C compiler and libc headers. The upstream image only
# installs gcc on amd64; build-essential supplies the full toolchain on both
# amd64 and arm64, including libc6-dev and make for Go build/test workflows.
RUN apt-get update \
    && apt-get install -y --no-install-recommends build-essential \
    && rm -rf /var/lib/apt/lists/*

# Workflows install their Go version with Mise or actions/setup-go.
USER runner
