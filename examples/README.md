# Examples

Worked runs of the agent pipeline: intermediate JSON, final hunt packages, and **Sigma sidecars**.

## How to add a run

1. Create a folder: `examples/<case-id>/` (e.g. `salt-typhoon`, `cve-2024-xxxx`).
2. Prefer this layout (agents `01`–`08`):

```text
examples/<case-id>/
  00-source.md              # citation, TLP, link or excerpts (no TLP:RED secrets)
  01-relevance.json
  02-ttps.json
  03-observables.json
  04-hypothesis.json
  05-query-starters.json    # short starters only
  06-sigma-artifacts.json    # index from Sigma generator
  07-package.draft.md       # optional: pre-human-edit draft
  08-qa.json
  HP-YYYY-NNN.md            # final lean package (Sigma index only—no full YAML)
  sigma/
    README.md
    Txxxx.xxx_short_slug.yml
    ...
```

3. Use agents in [agents/](../agents/README.md) in order; stop at hard gates.
4. Final package + `sigma/` must conform to [docs/schema.md](../docs/schema.md).

## Notes

- Do not commit classified or restricted intel. Prefer public advisories or redacted excerpts.
- Real org inventories: keep private; use a sanitized profile in the example if needed.
- Older examples (e.g. without `sigma/`) may predate the sidecar design; new examples should include it.
