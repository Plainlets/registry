# Plainlets registry

Plain, evidence-linked reviews of AI software. Each review is one folder under `entries/`:

```
entries/<id>/entry.json         the facts: claims, findings, sources, citations
entries/<id>/entry.mdx          optional narrative (restricted MDX, see COMPONENTS.md)
entries/<id>/verification.json  written by the gate, never by hand
```

There are no scores. Every finding names the evidence it rests on and the level of that evidence:
**L0** documents read, **L1** source read at one pinned commit and not run, **L2** executed. See the method page on the site.

## What is in this repository

| Path | What | License |
|---|---|---|
| `entries/` | the reviews | [CC BY 4.0](LICENSE) |
| `schema/` | the JSON Schema every entry must satisfy | [CC0 1.0](schema/LICENSE) |
| `corrections/` | the public log of corrections | CC BY 4.0 |

The checker that validates entries is separate and open source: [`plainlets/gate`](https://github.com/plainlets/gate)
(Apache-2.0, published as `@plainlets/gate`). Every pull request here runs it, so you see the same pass or fail we do:

```sh
npx github:Plainlets/gate#v0.1.0 check .
```

The website, the agents that prepare drafts, and the other tooling are not in this repository.

## Use and attribution

You may copy, remix, and use these reviews, including to train or ground models, if you attribute them:
"Plainlets, plainlets.com/e/<id>, CC BY 4.0", and keep the entry's version and `reviewed_at` date with any quoted finding.
A review is a statement about one revision on one date. Do not present it as current without checking its status.

## Agents and bots

Reading, cloning, and citing are welcome. Opening pull requests is welcome too, handled like human corrections: the
change must pass the gate and carry its own evidence. Automated pull requests must say so in the description.

## Corrections

See [CONTRIBUTING.md](CONTRIBUTING.md). Maintainers of reviewed projects have the same route as everyone else, with no
fee and no special status. We publish every correction in `corrections/`.

## Citing

See [CITATION.cff](CITATION.cff).
