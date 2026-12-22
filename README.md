# grounded-agents

A minimal, ~460-word `AGENTS.md` behavioral core that stops AI coding agents from inventing problems, fake scale, speculative architecture, and hardcoded open-domain heuristics—without suppressing serious engineering when requirements and stakes are actually confirmed.

Zero code. Zero scripts. Zero frameworks. Just one drop-in file: [`AGENTS.md`](./AGENTS.md).

## Why this exists

Frontier coding agents—especially reasoning models at high effort—rarely fail because they don't know design patterns. They fail because they **invent constraints that don't exist**:

- Silently assuming enterprise traffic, multi-AZ HA, or live-user backwards compatibility on small or pre-launch systems.
- Designing multi-stage rewrites before measuring the current baseline.
- Treating *synthetically reproducible* edge cases as real domain risks (fueling endless adversarial review loops).
- Conflating *analytical depth* ("be thorough where failure is costly") with *architectural complexity* (extra services, layers, caps, and fallback paths).
- Preserving arbitrary legacy limits or heavy status-quo checks during redesigns.
- Hardcoding open-ended domain variation (unseen tenants, product verticals, natural language, arbitrary schemas) into static keyword lists or hand-rolled heuristics, then growing them via cross-session whack-a-mole patches.

Common fixes miss the mark:

- **Slogans (`KISS`, `YAGNI`, "keep it simple") fail:** models simply reclassify imagined scale or hypothetical risks as "current requirements." In [Desai et al. (arXiv:2612.04613)](https://arxiv.org/abs/2612.04613), a baseline prompt already saying *"Make the smallest correct fix"* still produced bloated patches across 11 of 14 agents; explicit exclusions of unsolicited mechanisms drove the real drop.
- **Raw line-minimization backfires:** telling models to *"modify as few lines as possible"* caused under-editing and empty-patch regressions on OpenAI models (`GPT-5.4: -7.6 pp`) in the same study—and undermines legitimately complex work.
- **Long instruction files degrade adherence:** instruction-following decays past ~150 total instructions (with a strong primacy effect, [IFScale, arXiv:2507.11538](https://arxiv.org/abs/2507.11538)), and bloated context files hurt both success rate and cost ([Gloaguen et al., arXiv:2602.11988](https://arxiv.org/abs/2602.11988)).

## Install

Place the contents of [`AGENTS.md`](./AGENTS.md) **at the top** of your global or repository instruction file (above tool routing and repo commands, so primacy works in your favor):

- **Codex:** `~/.codex/AGENTS.md` or `<repo>/AGENTS.md`
- **Claude Code:** `~/.claude/CLAUDE.md` or `<repo>/CLAUDE.md`
- **Gemini / Antigravity:** `~/.gemini/GEMINI.md`
- **Cursor / other harnesses:** global user rules or `<repo>/AGENTS.md`

Fetch directly:

```bash
curl -fsSL https://raw.githubusercontent.com/Dankosik/grounded-agents/main/AGENTS.md
```

## What each bullet closes

| Rule | Failure mode it targets |
| --- | --- |
| **Ground to real constraints** | Speculative FAANG scale, unmeasured optimizations (before measuring a baseline), uncontracted compatibility, and arbitrary legacy caps—while explicitly protecting **external trust boundaries** (auth, SSRF, untrusted input, resource caps) and real contracts. |
| **Keep mechanisms load-bearing** | Adding *or keeping* unjustified services, abstractions, caches, queues, configs, shims, fallbacks, retries, or guards that fail the deletion test; endless synthetic puzzle spirals (`synthetic ≠ domain risk`); scattered internal defensive guards (`validate at external boundaries; trust internal code and types`). |
| **Keep open-ended variation out of code** | Closing an open-ended domain axis (tenants, verticals, natural language, external schemas, adversarial inputs) with hardcoded word lists, regexes, or hand-rolled heuristics, and cross-session whack-a-mole patching—while keeping closed invariants (protocols, standards, math, finite states) direct in code without speculative rule engines. |
| **Complete the change, stay surgical** | Under-editing (leaving broken callers, contracts, or tests behind), bolting V2 onto V1 instead of deleting superseded paths, drive-by refactors on untouched code, and RLHF over-delivery (channeled into a 1-line prose note with its trigger). |
| **Reuse in order** | Hand-rolled engines (stemmers, parsers, splitters), custom wrappers, unnecessary new dependencies, reinventing repo/stdlib/platform capabilities, and guessing APIs or suggesting unrequested upgrades instead of verifying against the repo's actual versions. |
| **Rigor ≠ complexity** | Conflating *analytical rigor* with extra moving parts; calibrates rigor to **irreversible harm** (data loss, security/privacy, money, external side effects) and explicitly permits full-depth engineering when high scale or strict invariants are confirmed. |
| **Fix causes, falsify stuck premises** | Symptom-hiding guards or swallowed errors, and confirmation-bias patching loops where repeated attempts on the same issue fail without falsifying or confirming the underlying premise. |
| **Evidence over deference** | Sycophantic agreement with flawed requests or pasted AI reviews, review churn where models refuse to return *"already sound, no change needed"*, and overriding the user on taste/product trade-offs. |
| **Scope verification** | Rerunning the full suite after a local edit that leaves earlier results valid, or assuming a one-line change to a shared contract affects only the edited file. |
| **Verify directly** | Proxy/self-report verification, weakening or skipping failing tests or gates to turn CI green, tautological tests, internal mocks, or invented gates, and hiding gaps instead of reporting *"unverified"* and naming what remains unverified. |

## Prior work & evidence

This file synthesizes empirical findings and distilled ideas from practitioner work while dropping the parts that backfire in an always-on global file:

- **[multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)** — inspired surgical-edit discipline and explicit assumptions; `grounded-agents` adds architecture/baseline/domain-risk gating and replaces raw code-minimization with confirmed-stakes symmetry.
- **[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)** — inspired the ordered reuse ladder (*existing codebase → stdlib/platform → installed dependencies*), blast-radius completeness ("lazy about the solution, never about the change"), and explicitly naming unverified gaps, without the lazy-dev persona or custom code-comment conventions.
- **[unclebob/ub-mode](https://github.com/unclebob/ub-mode)**, **[@poteto's pstack](https://github.com/backnotprop/pstack)** / **[noodle](https://github.com/poteto/noodle)**, and **[garrytan/gstack](https://github.com/garrytan/gstack)** (`ETHOS.md`) — inspired *Boundary Discipline*, *Subtract Before You Add*, *Attack the Premise*, *Prove It Works*, *Honest Work* (never weakening or skipping checks), and calibrating rigor to *irreversible user harm*, distilled into a tool-free core without mandatory CLI gate loops, default tool-building, or multi-skill routers.
- **[mattpocock/skills](https://github.com/mattpocock/skills)** (`writing-for-agents`, `tdd`, `diagnosing-bugs`) — inspired sharpening wording with high-prior *leading words* (`load-bearing`, `baseline`, `falsify`, `tautological`, `internal mocks`), removing overloaded terms (`check`, `depth`), and turning soft triggers into binary checks.
- **Empirical literature & vendor guidance:**
  - [Desai, Wu & Sengamedu (arXiv:2612.04613)](https://arxiv.org/abs/2612.04613) — Over-Engineering Score, enumerated exclusions vs minimality slogans, and GPT-5.x over-suppression.
  - [Zhu, Lim & Kan (arXiv:2609.04061)](https://arxiv.org/abs/2609.04061) — reasoning models over-edit more when unconstrained, and obey scope constraints better when explicitly bounded.
  - [Zhu, Tsantalis & Rigby (arXiv:2605.02741)](https://arxiv.org/abs/2605.02741) — *Modular Mirage* and the Reasoning-Complexity Paradox.
  - [Gloaguen et al. (arXiv:2602.11988)](https://arxiv.org/abs/2602.11988) & [Jaroslawicz et al. (arXiv:2507.11538)](https://arxiv.org/abs/2507.11538) — `AGENTS.md` bloat costs and instruction primacy/decay ceilings.
  - [Anthropic Engineering: *Redesigning source control*](https://www.anthropic.com/research/redesigning-source-control) & [Claude Prompting Best Practices (`Overeagerness`)](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices).

## Honest limits (what this file won't fix alone)

- **Unbounded adversarial loops:** running *"review until zero findings"* without a domain threat-model ceiling will still manufacture synthetic edge cases. Cap iterations and require domain-reachable impact.
- **Self-inflicted prompt bloat:** task prompts full of unscoped adjectives (*"production-grade"*, *"handle every edge case"*) or 300-line LLM-written checklists will override short global defaults.
- **Evidence scope:** controlled prompt-ablation studies so far evaluate bug-fix benchmarks rather than greenfield architecture RCTs. Treat this file as a sharp, evidence-informed default and validate it against your own workflows.

## License

[MIT](./LICENSE)
