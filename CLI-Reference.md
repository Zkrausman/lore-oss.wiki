# CLI reference

Build the executable as described in [Getting started](Getting-Started). Run commands from `tools/offline-artifact-contract/go-cli`; use `./lore-artifact --help` and each command's `--help` for the current full usage text.

## Commands

| Command | What it checks or prints |
| --- | --- |
| `validate-request REQUEST.json` | Request structure only. No result or research is checked. |
| `validate-result RESULT.json` | Result structure only. The request ID is not matched to a request. |
| `validate REQUEST.json RESULT.json` | Both structures and exact request ID match. |
| `summary REQUEST.json RESULT.json` | Supplied structural and review metadata; does not show prompt, result prose, citation titles, or references. |
| `receipt REQUEST.json RESULT.json` | Emits a local structural receipt containing exact input byte hashes and supplied, unverified review metadata. |
| `verify-receipt RECEIPT.json REQUEST.json RESULT.json` | Checks that a saved receipt matches the current local input bytes. |
| `schema` | Prints a static human reference for the schema. |

## Optional output

- `--json` is available for the single-document checks, pair validation, summary, and receipt verification. Success objects explicitly retain `research_verified: false`; they do not include source prose or citation strings.
- `summary --distinct-references` reports supplied citation rows and exact distinct reference strings separately. It does not normalize or dereference those strings.
- `schema --json` emits descriptive reference data. It is not an executable JSON Schema or a validation result.
- Each command accepts `-h` or `--help` as its sole argument.

## Examples

```sh
./lore-artifact validate-result ../fixtures/result.json
./lore-artifact summary ../fixtures/request.json ../fixtures/result.json --distinct-references
./lore-artifact summary ../fixtures/request.json ../fixtures/result.json --json
./lore-artifact receipt ../fixtures/request.json ../fixtures/result.json > /tmp/lore-receipt.json
./lore-artifact verify-receipt /tmp/lore-receipt.json ../fixtures/request.json ../fixtures/result.json
./lore-artifact schema --json
```

The shell redirection in the receipt example saves the CLI's stdout locally. The CLI does not modify the supplied request or result files.

## Reading results

- `VALID` means the supplied JSON conforms to the structural contract for that command.
- `MATCH` means the saved receipt matches the current input bytes.
- `INVALID` reports a structural, pair, receipt, or input problem.

None of these results establishes factual accuracy, source authenticity, citation support, actual research completion, or review acceptance. A supplied review disposition remains supplied metadata.
