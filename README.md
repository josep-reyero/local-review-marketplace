<!-- Copyright The Linux Foundation and each contributor to LFX. -->
<!-- SPDX-License-Identifier: MIT -->

# local-review-marketplace

A **distribution test artifact**, not a product.

This repository exists to answer one question that a local checkout cannot
answer: does the LFX local pre-PR review plugin still work when a developer
installs it the ordinary way — from a Claude Code marketplace on GitHub — and
then runs it in some *other* repository that supplies its own reviewer brains?

The skill files here are copied **byte for byte** from
[`linuxfoundation/lfx-skills`](https://github.com/linuxfoundation/lfx-skills)
at commit `ca43ebb` on **`main`**. They are not maintained here and should never
be edited here — a fork that drifts proves nothing about the thing under test.
The only files authored in this repository are the two manifests and this
README.

Earlier versions mirrored the `feat/LFXV2-2895-local-review` branch while it was
open. That branch was merged upstream on 2026-07-31, so `main` is now the
source and this mirror follows it.

| Plugin version | Mirrors | What it added |
|---|---|---|
| `0.3.0` | `ca43ebb` (`main`, merged) | data-privacy/PII criteria in the general reviewer; `--base` range guards |
| `0.2.1` | `bcf2914` | says whose copy to repair when a skill is present but unusable |
| `0.2.0` | `f35aa7f` | plugin-install fault attribution; namespaced-name warning |
| `0.1.0` | `74899c2` | initial mirror |

Upstream's own plugin version is `0.1.1`. The versions in this table are **this
test artifact's**, and count re-syncs rather than tracking upstream's numbering
— see below for why they move at all.

### Why every re-sync bumps the version

Claude Code caches an installed plugin at
`<config>/plugins/cache/<marketplace>/<plugin>/<version>/` and records the
`gitCommitSha` it came from in `installed_plugins.json`.

**Republishing under the same version is therefore a live trap**, and not only
an ambiguity about provenance: someone who installed before the republish keeps
a cache directory that looks correct, is named correctly, and holds the old
tree. Bumping the version makes the two copies distinguishable both in the
cache path and in the recorded commit, so "which copy was actually tested?"
stays answerable afterwards.

That applies to any marketplace plugin under active iteration, not just this
one — bump on every republish a human might install, whether or not the change
is user-visible.

Upstream is the Linux Foundation's; this copy is MIT-licensed exactly as the
original is.

## Install

```text
/plugin marketplace add josep-reyero/local-review-marketplace
/plugin install local-review@local-review-marketplace
```

The plugin is deliberately named `local-review` rather than `lfx-skills`, so it
cannot collide with the real LFX plugin in a session that already has it
installed.

## What it ships

| Path | What it is |
|---|---|
| `skills/lfx-local-review/SKILL.md` | the host: probes the harness, launches the trio, relays the reports |
| `skills/lfx-local-review/scripts/run-pi.sh` | the launcher — readiness decision and three headless Pi children |
| `skills/lfx-local-review/references/pi-setup.md` | installing and authenticating Pi, and choosing the model |
| `skills/lfx-local-review/references/repo-brains.md` | the adoption contract for a repo that wants local review |
| `skills/lfx-general-code-review/SKILL.md` | the `general` reviewer, the one role central owns |

The other two reviewers — `repo_code` and `repo_learnings` — are **not** here by
design. They belong to the repository under review, because they encode that
repository's own conventions and its own review history.

## The consuming side

[`josep-reyero/local-review-testbed`](https://github.com/josep-reyero/local-review-testbed)
is a small invented project that adopts this plugin: it owns the two reviewer
brains, a fallback launch table, and a review knowledge base, written against
`references/repo-brains.md`.

## Running the review

From inside a repo that owns its brains, with this plugin installed:

```text
/local-review:lfx-local-review
```

Or check the harness decision without launching anything:

```bash
"$CLAUDE_PLUGIN_ROOT/skills/lfx-local-review/scripts/run-pi.sh" \
  --readiness --repo /path/to/the/repo
```
