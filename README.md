# grounded-agents

A minimal, ~315-word `AGENTS.md` behavioral core that stops AI coding agents from inventing problems, fake scale, and speculative architecture—without suppressing serious engineering when requirements and stakes are actually confirmed.

Zero code. Zero scripts. Zero frameworks. Just one drop-in file: [`AGENTS.md`](./AGENTS.md).

## Why this exists

Frontier coding agents—especially reasoning models at high effort—rarely fail because they don't know design patterns. They fail because they **invent constraints that don't exist**:

- Silently assuming enterprise traffic, multi-AZ HA, or live-user backwards compatibility on small or pre-launch systems.
- Designing multi-stage rewrites before measuring the current baseline.
- Treating *synthetically reproducible* edge cases as real domain risks (fueling endless adversarial review loops).
- Conflating *analytical depth* ("be thorough where failure is costly") with *architectural complexity* (extra services, layers, caps, and fallback paths).
- Preserving arbitrary legacy limits or heavy status-quo checks during redesigns.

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
| **Ground first** | Assumed FAANG scale, unrequested live-traffic compatibility, redesigning before measuring the baseline, and carrying arbitrary legacy caps into greenfield designs—while explicitly keeping **external trust boundaries** (auth, SSRF, untrusted input) protected. |
| **Earn every mechanism** | Adding *or keeping* unjustified services, layers, fallbacks, caps, or checks; endless synthetic puzzle spirals (`synthetic ≠ domain risk`); scattered internal defensive checks (`validate at boundaries; trust internals`). |
| **Subtract, stay surgical, flag extras** | Bolting V2 onto V1, refactoring untouched code, and RLHF over-delivery—gives helpfulness a 1-line prose outlet while explicitly permitting full-depth engineering when scale or costly invariants *are* confirmed. |
| **Reuse before inventing** | Custom wrappers, ad-hoc tooling, duplicating existing repo/stdlib capabilities, and guessing APIs instead of checking docs for the resolved version. |
| **Fix causes, challenge failing premises** | Conflating analytical rigor with architectural bloat, symptom-hiding guards, and whack-a-mole loops where repeated fixes fail on the same broken premise. |
| **Evidence over deference** | Sycophantic agreement with flawed premises or pasted audits, and ungrounded pushback against sound simple designs. |
| **Valid stops & real proof** | Review churn where models refuse to return "no change needed," proxy/self-report verification, and brittle mock tests or invented process gates. |

## Prior work & evidence

This file synthesizes empirical findings and distilled ideas from practitioner work while dropping the parts that backfire in an always-on global file:

- **[multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)** — inspired the surgical-edit discipline and explicit assumptions; `grounded-agents` adds architecture/baseline/domain-risk gating and replaces raw code-minimization with confirmed-stakes symmetry.
- **[unclebob/ub-mode](https://github.com/unclebob/ub-mode)** and **[@poteto's pstack](https://github.com/backnotprop/pstack)** — inspired *Boundary Discipline*, *Subtract Before You Add*, *Attack the Premise*, *Prove It Works*, and skipping dishonest mock tests, distilled into a tool-free core without mandatory CLI gate loops, default tool-building, or multi-skill routers.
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
