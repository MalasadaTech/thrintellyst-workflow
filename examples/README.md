# Examples

Worked runs of the agent pipeline: intermediate JSON + final hunt packages.

## How to add a run

1. Create a folder: `examples/<case-id>/` (e.g. `salt-typhoon`, `cve-2024-xxxx`).
2. Prefer this layout:

```text
examples/<case-id>/
  00-source.md              # citation, TLP, link or excerpts (no TLP:RED secrets)
  01-relevance.json
  02-ttps.json
  03-observables.json
  04-hypothesis.json
  05-query-starters.json
  06-package.draft.md       # optional: pre-human-edit draft
  07-qa.json
  HP-YYYY-NNN.md            # final package after hard gates
```

3. Use agents in [agents/](../agents/README.md) in order; stop at hard gates.
4. Final package must conform to [docs/schema.md](../docs/schema.md).

## Notes

- Do not commit classified or restricted intel. Prefer public advisories or redacted excerpts.
- Real org inventories: keep private; use a sanitized profile in the example if needed.
