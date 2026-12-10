# Development

## Repository layout

- `tools/offline-artifact-contract/go-cli/main.go` — CLI implementation.
- `tools/offline-artifact-contract/go-cli/*_test.go` — unit and executable acceptance tests.
- `tools/offline-artifact-contract/fixtures/` — fictional request/result documents.
- `.github/workflows/ci.yml` — hosted verification on pull requests and pushes to `main`.

## Local verification

From `tools/offline-artifact-contract/go-cli`:

```sh
GOTOOLCHAIN=local GOPROXY=off go test -count=1 ./...
GOTOOLCHAIN=local GOPROXY=off go build -trimpath -o lore-artifact .
./lore-artifact --help
```

The workflow runs Go tests and smoke checks for documented command examples. It disables module fetching; the project uses no third-party Go packages.

## Contributing

Report problems through [GitHub Issues](https://github.com/Zkrausman/lore-oss/issues) and propose changes through pull requests. For behavior changes, add or update focused Go tests and keep the CLI offline: no prompt execution, source fetching, or subprocess behavior.

Keep fixtures fictional and documentation claims within the structural guarantees the code can demonstrate. A passing test suite verifies implementation behavior against tests; it does not verify research or factual claims.

## Maintenance and synchronization

Lore OSS is the public home for this standalone offline CLI. The private Lore knowledge base, source registry, prompts, and internal research records remain private and are not mirrored here.

Public issue and pull request review is best effort. There is no response-time, long-term support, or release-cadence commitment. Check [Releases](https://github.com/Zkrausman/lore-oss/releases) and [tags](https://github.com/Zkrausman/lore-oss/tags) for published versions; the current build and CI state is visible on [GitHub Actions](https://github.com/Zkrausman/lore-oss/actions).

There is no automatic synchronization or feature-parity guarantee between Lore and Lore OSS. If a change is useful in both repositories, port it explicitly through a separate reviewed pull request and run the destination repository's checks. Keep private corpus and internal evidence out of the public repository.

The repository includes an [MIT License](https://github.com/Zkrausman/lore-oss/blob/main/LICENSE) for project-authored code. Any third-party or upstream material retains its own applicable license terms and notices.
