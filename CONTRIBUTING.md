# Contributing

## Report a mistake in a review

Open an issue with: the entry id and claim id (for example `agensh` and `C3`), what is wrong, and the evidence
(a link, or a file and line at a pinned commit). Reviewed projects and their maintainers use the same route as everyone.

What happens next:

1. We reproduce the check against the cited source.
2. If you are right, we fix the entry, bump `review.version`, add a line to its `changelog`, and log the correction in `corrections/`.
3. If we disagree, we reply in the issue with the evidence and leave the entry as it is. A short note of the disagreement can be added to the entry.

Disagreement with a verdict is not an error. Please show what the source says, not what the project intended.

## Pull requests

You can send a pull request that changes an entry. It must:

- pass `npx github:Plainlets/gate#v0.1.0 check .` (CI runs it);
- touch only `entries/`, `schema/`, `corrections/` or repository metadata (`paths` CI enforces this);
- cite evidence for every changed finding; code citations carry `expect` text and are re-verified by a maintainer.

We do not accept payment, gifts or services in connection with any review, and we never change a finding in exchange for one.

## Schema changes

Open an issue first. The schema is a public contract: additive changes are minor versions, renames and removals are major
versions with a migration.

## Conduct

See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
