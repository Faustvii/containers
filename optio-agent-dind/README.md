# Optio agent (Docker-in-Docker and mise)

Extends Optio's `optio-agent-base` image with `dockerd` and `mise`. Optio
publishes no Docker-in-Docker image, so this image adds the layer from Optio's
`images/dind.Dockerfile`. The entrypoint files `dind-entrypoint.sh` and
`fakerk.py` are copied from Optio v0.30.0 (MIT licence). When the base image
moves to a new Optio release, update them. Renovate does not auto-merge the base
image, so a person can update the files in the same pull request. The copy has
one change: the entrypoint starts `fakerk.py` with `/usr/bin/python3`. If a
repository installs Python with mise, a `python3` shim comes first on the
`PATH`. That shim can fail before the repository is cloned.

Containers cannot run privileged inside this dockerd: runc fails to reopen
`/dev/null`. Testcontainers starts its Ryuk cleanup container as privileged by
default, so the image sets `TESTCONTAINERS_RYUK_CONTAINER_PRIVILEGED=false`.
With it, Bookarr's Testcontainers tests pass in the image.

Published ports (`docker run -p`) work in the privileged mode. The `fakerk.py`
docstring says that they do not, but its port driver is `implicit`, so dockerd
forwards the ports itself. A local test published a port and reached it on
`127.0.0.1`. The test ran without a pod user namespace.

Repo pods for Bookarr use this image. Bookarr's tests use Testcontainers, which
needs a Docker daemon. Optio runs `dockerd` in a privileged pod inside a pod
user namespace (`dockerInDocker.privileged` in the Helm chart).

The image does not include a language toolchain. Each repository installs its
own tools with `mise install` from its `mise.toml`, in Optio's pod setup
commands. The mise data directory is in `/home/agent`, which is the repo pod's
volume, so a pod restart reuses the installed tools. The image puts the mise
shims on the `PATH` and trusts the `mise.toml` files under `/workspace`.

The image also holds the OpenCode provider for the in-cluster LLMKube
ModelRouter, in `/opt/opencode/opencode.json`, with the models and their
context limits. `OPENCODE_CONFIG_DIR` points OpenCode at that folder. Optio
runs a repository's setup commands only in repo pods. Its other pods, such as
the Optio Agent chat, get the provider only from the image. OpenCode reads
the folder in addition to the per-run `OPENCODE_CONFIG` that Optio sets. To
add a model, add it to `opencode.json` and release the image.

Build locally from this directory:

```sh
docker buildx bake
```

The release workflow publishes
`ghcr.io/faustvii/containers/optio-agent-dind:<version>`. The home-ops Optio
HelmRelease uses the prefix `ghcr.io/faustvii/containers/optio-agent-` with
the repo preset `dind`.
