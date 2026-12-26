# MDX components (public contract)

`entry.mdx` is optional narrative that sits beside the structured facts in `entry.json`. It runs in **safe mode**:
no `import`, no `export`, no JavaScript expressions, no raw HTML. Only the components below may appear.

This file is a contract (names, props, meaning), not an implementation: anyone may render these their own way.

Status: draft. The component set is finalised with schema 1.1.

| Component | Props | Meaning |
|---|---|---|
| `<Claim id="C3" />` | `id`: a claim id in `entry.json` | Renders the claim with its status and evidence |
| `<Evidence ref="C3" />` | `ref`: a claim or finding id | Renders only the evidence list |
| `<Callout kind="note\|caveat">` | `kind` | An aside, never a verdict |
