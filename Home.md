# Lore OSS

Lore OSS is a local, offline Go CLI for checking the structure of manually supplied request/result JSON and comparing saved structural receipts.

**Status:** The artifact contract is schema 1.0. No GitHub Release or version tag had been published when this page was written on 2026-12-10; see [Releases](https://github.com/Zkrausman/lore-oss/releases) and [tags](https://github.com/Zkrausman/lore-oss/tags) for current status.

## Start here

- [Getting started](Getting-Started) — build, test, and try the fictional examples.
- [CLI reference](CLI-Reference) — commands, output modes, and receipt behavior.
- [Design and scope](Design-and-Scope) — what each result does and does not prove.
- [Development](Development) — repository layout, CI, and contribution workflow.

## What it does

- Checks required fields and supported value shapes in request and result JSON.
- Checks that a supplied result belongs to a supplied request.
- Summarizes supplied metadata without showing the prompt, result prose, or citation references.
- Creates and checks local receipts over the exact input bytes.

## What it does not do

The CLI does not run prompts, contact sources, launch other processes, or assess factual accuracy. A successful structural check is not evidence that citations are authentic, claims are supported, research is complete, or a review was accepted. The included fixtures are fictional.

## Repository map

- `tools/offline-artifact-contract/go-cli/` — Go CLI and tests.
- `tools/offline-artifact-contract/fixtures/` — fictional request/result examples.
- `.github/workflows/ci.yml` — offline Go tests and documented-command smoke checks.

The CLI and tests use the Go standard library only. See the repository's [Actions](https://github.com/Zkrausman/lore-oss/actions) for current CI status.
