# condition-circleci

[![Latest Release](https://img.shields.io/github/v/release/SemRels/condition-circleci?label=version&color=blue)](https://github.com/SemRels/condition-circleci/releases/latest)
[![CI](https://github.com/SemRels/condition-circleci/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/condition-circleci/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/condition-circleci)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/condition-circleci/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/condition-circleci)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/condition-circleci)](https://api.reuse.software/info/github.com/SemRels/condition-circleci)

Allows releases only when semrel is running inside CircleCI.

This plugin is distributed as the standalone Go binary
`semrel-plugin-condition-circleci`. semrel starts the binary and talks to it over the semrel gRPC plugin
protocol (see [Protocol](#protocol)). Install the binary in
`~/.semrel/plugins/` or anywhere on your `$PATH`.

## Installation

```sh
semrel plugin install @semrel/condition-circleci
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/condition-circleci/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/condition-circleci:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/condition-circleci:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/condition-circleci/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Configuration

```yaml
plugins:
  - uses: "@semrel/condition-circleci"
    phase: condition
    args:
      branch: "main"
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes `args` to the plugin in the gRPC release context. You can also set the
environment variable shown in the table directly (for example as a CI secret)
instead of using `args`; an entry in `args` takes precedence over the
environment variable.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `branch` | `SEMREL_PLUGIN_BRANCH` | no | Optional branch name override. When set, require `CIRCLE_BRANCH` to match this value. | unset |

## `SEMREL_*` release context used

This plugin does not consume any `SEMREL_*` release context variables directly.

## Example behavior

The plugin checks the CI environment and succeeds when `CIRCLECI=true`. If
`SEMREL_PLUGIN_BRANCH` is set, it also requires `CIRCLE_BRANCH` to match.
Outside CircleCI it reports a failure that stops
the release. In dry-run mode it reports the decision (`allow` or `block`) and
the reason instead of failing.

## Testing locally

Build the plugin and call it through semrel, which starts it the same way a
release does:

```sh
task build
semrel plugin call ./bin/plugin --phase condition --arg branch=main
semrel plugin call ./bin/plugin --phase condition --arg branch=main --dry-run --json
```

`semrel plugin call` prints the plugin output and exits non-zero when the
condition fails.

## Protocol

This plugin speaks only the semrel gRPC plugin protocol
([ADR-001](https://github.com/SemRels/semrel/blob/main/docs/adr/ADR-001-grpc-plugin-transport.md),
hashicorp/go-plugin). It requires a semrel core with gRPC plugin support
([SemRels/semrel#432](https://github.com/SemRels/semrel/pull/432)); the legacy
env/stdout/exit-code protocol is no longer supported. Running the binary
directly prints a hint and exits with code 2; `plugin --version` prints the
plugin version.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/conditions/condition-circleci/
