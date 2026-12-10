# Getting started

## Requirements

- Go 1.22 or newer.
- Git to clone the repository.

The CLI has no third-party Go dependencies. The test and build commands below set `GOPROXY=off` so Go will not fetch modules.

## Clone, test, and build

```sh
git clone https://github.com/Zkrausman/lore-oss.git
cd lore-oss/tools/offline-artifact-contract/go-cli
GOTOOLCHAIN=local GOPROXY=off go test ./...
GOTOOLCHAIN=local GOPROXY=off go build -trimpath -o lore-artifact .
```

The build creates `lore-artifact` in the current directory.

## Try the fictional examples

Run these commands from `tools/offline-artifact-contract/go-cli`:

```sh
./lore-artifact --help
./lore-artifact validate-request ../fixtures/request.json
./lore-artifact validate ../fixtures/request.json ../fixtures/result.json
```

A successful request check prints a `VALID` message for the request's structure. A successful pair check confirms the documents conform to the contract and the request IDs match. Neither check verifies research.

For complete command forms and optional output modes, see the [CLI reference](CLI-Reference). Every example file in the repository is fictional.
