## Where to get the image

| Registry | Image | Use it for |
|---|---|---|
| Docker Hub | [`bp3global/camunda-lint`](https://hub.docker.com/r/bp3global/camunda-lint) | **Released versions.** This is the official source, and what the examples in this wiki use. |
| GitHub Container Registry | `ghcr.io/bp3/camunda-lint` | The same released versions, plus builds of `main` and of pull request branches. Useful if Docker Hub's rate limits on anonymous pulls are a problem, or to try a fix before it's released. |

## Tags

| Tag | Docker Hub | ghcr.io | What it is |
|---|---|---|---|
| A release, e.g. `1.4.0` | ✅ | ✅ | That release. It never changes. |
| `latest` | ✅ | – | The most recent release. |
| `main` | – | ✅ | The latest build of the `main` branch: what the next release will be. Not a release, and changes without notice. |
| A branch name | – | ✅ | A build of a pull request branch, for testing it. Deleted or replaced at any time. |

Release tags have no `v` prefix: `1.4.0`, not `v1.4.0`.

A release doesn't rebuild anything: it gives the tested `main` image the release tag. So a release tag and the `main` build it came from are the same image.

> [!TIP]
> **In CI/CD pipelines, pin a release tag** such as `bp3global/camunda-lint:1.4.0`, not `latest`. A new release can bring new rules or new versions of the rule plugins, and with them new findings. With a pinned tag, that only happens when you change the tag.

The [release notes](https://github.com/BP3/camunda-lint/releases) list what changed in each release, including rule changes you may see as new findings.

## Platforms (Apple silicon, arm64)

**From 1.4.0**, the image is published for `linux/amd64` and `linux/arm64`. Docker picks the right one, so it runs natively on Apple silicon Macs and on arm64 CI runners (for example GitHub's `ubuntu-24.04-arm`). You don't need `--platform`.

**1.3.1 and older** are `linux/amd64` only. On Apple silicon they run under emulation, which is slower, and Docker prints:

```
WARNING: The requested image's platform (linux/amd64) does not match the detected host platform (linux/arm64/v8) and no specific platform was requested
```

The run still works. Adding `--platform linux/amd64` to `docker run` removes the warning; upgrading to 1.4.0 or later removes the emulation.
