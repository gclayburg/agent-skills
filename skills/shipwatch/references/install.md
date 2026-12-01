# Installing shipwatch

shipwatch is one self-contained binary for macOS and Linux (no runtime dependencies other
than `git`). Releases are published as GitHub Releases of `gclayburg/agent-skills` (the repository
that also distributes this skill) under the tag `shipwatch/v<version>`, with one tarball per
platform and a `checksums.txt`.

Replace `VERSION` below with the release you want (for example `0.1.1-dev`).

## macOS (Apple Silicon)

```bash
VERSION=0.1.1-dev; curl -fsSLO "https://github.com/gclayburg/agent-skills/releases/download/shipwatch/v${VERSION}/shipwatch_${VERSION}_darwin_arm64.tar.gz"
```

## macOS (Intel)

```bash
VERSION=0.1.1-dev; curl -fsSLO "https://github.com/gclayburg/agent-skills/releases/download/shipwatch/v${VERSION}/shipwatch_${VERSION}_darwin_amd64.tar.gz"
```

## Linux (x86-64)

```bash
VERSION=0.1.1-dev; curl -fsSLO "https://github.com/gclayburg/agent-skills/releases/download/shipwatch/v${VERSION}/shipwatch_${VERSION}_linux_amd64.tar.gz"
```

## Linux (arm64)

```bash
VERSION=0.1.1-dev; curl -fsSLO "https://github.com/gclayburg/agent-skills/releases/download/shipwatch/v${VERSION}/shipwatch_${VERSION}_linux_arm64.tar.gz"
```

## Verify and install

Download `checksums.txt` from the same release, check the tarball, and put the binary on
your `PATH`:

```bash
curl -fsSLO "https://github.com/gclayburg/agent-skills/releases/download/shipwatch/v${VERSION}/checksums.txt"
```

```bash
shasum -a 256 -c checksums.txt --ignore-missing
```

```bash
tar -xzf shipwatch_${VERSION}_*.tar.gz shipwatch && install -m 0755 shipwatch ~/.local/bin/shipwatch
```

```bash
shipwatch version
```

`shipwatch version` prints `shipwatch <version> (<commit>, <go version>, <os>/<arch>)`.

## With the GitHub CLI

Instead of `curl`, `gh` can download a tarball and the checksums in one step:

```bash
gh release download "shipwatch/v${VERSION}" --repo gclayburg/agent-skills --pattern "shipwatch_${VERSION}_linux_amd64.tar.gz" --pattern checksums.txt
```

## On a Jenkins agent image

Add the binary to the agent's Docker image so pipelines (or agents running inside them) can
call it:

```dockerfile
ARG SHIPWATCH_VERSION=0.1.1-dev
RUN curl -fsSL "https://github.com/gclayburg/agent-skills/releases/download/shipwatch/v${SHIPWATCH_VERSION}/shipwatch_${SHIPWATCH_VERSION}_linux_amd64.tar.gz" \
    | tar -xz -C /usr/local/bin shipwatch && shipwatch version
```
