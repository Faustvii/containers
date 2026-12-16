FROM ghcr.io/home-operations/actions-runner:2.339.1@sha256:134b7ee276b3f4aa1dc2b5284355605110fea03d3517a21d9b14838b1e52a1dc

USER root

# CGO needs both a C compiler and libc headers. The upstream image only
# installs gcc on amd64; build-essential supplies the full toolchain on both
# amd64 and arm64, including libc6-dev and make for Go build/test workflows.
RUN apt-get update \
    && apt-get install -y --no-install-recommends build-essential \
    && rm -rf /var/lib/apt/lists/*

# Workflows install their Go version with Mise or actions/setup-go.
USER runner
