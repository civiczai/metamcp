# metamcp

Automated native `linux/arm64` GHCR builds of [`Umbrella-IT-Group/metamcp`](https://github.com/Umbrella-IT-Group/metamcp) (`umbrella` branch).

## Usage

```bash
docker pull ghcr.io/civiczai/metamcp:latest
```

Available tags:
- `:latest`
- `:sha-<short>` (matches the upstream `Umbrella-IT-Group/metamcp` `umbrella` commit SHA built into the image)

## Automation

A scheduled GitHub Actions workflow checks daily on `ubuntu-24.04-arm` for new commits on `Umbrella-IT-Group/metamcp` (`umbrella`) and builds/pushes an updated `linux/arm64` OCI index to GHCR whenever the commit SHA changes (`io.civiczai.upstream.fingerprint`), skipping unchanged runs cleanly.
