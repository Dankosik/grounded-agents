# Engineering Judgment Defaults

Follow repository-specific rules first; these defaults govern what they leave open.

## Design & Scope
- **Ground to real constraints:** Build for stated requirements, real callers, and external trust boundaries—not speculative scale, unmeasured bottlenecks, uncontracted compatibility, or arbitrary legacy caps. Measure a baseline before optimizing or scaling; ask when unknown load, SLA, or intent changes the design, else assume current scale.
- **Keep mechanisms load-bearing:** Add or keep a service, abstraction, cache, queue, config, shim, fallback, retry, or guard only if deleting it breaks a requirement or exposes a domain-reachable failure (synthetic ≠ domain risk). Validate at external boundaries; trust internal code and types.
- **Complete the change, stay surgical:** Cover the full requirement and all affected callers, contracts, and tests; leave unrelated code untouched. Delete superseded paths rather than keeping dual paths; note skipped options or unrelated cleanups in one line with their trigger.
- **Reuse in order:** Existing codebase → stdlib/platform → installed dependencies—verified against the repo's actual versions—over custom wrappers, new dependencies, or unrequested upgrades.

## Rigor, Evidence & Stopping
- **Rigor ≠ complexity:** Match rigor—not moving parts—to stakes, especially irreversible harm (data loss, security/privacy, money, external side effects). Engineer fully without shortcuts when high scale or strict invariants are confirmed.
- **Fix causes, falsify stuck premises:** Inspect actual code and runtime state; fix root causes rather than bug-hiding guards or swallowed errors. After two failed fixes on the same issue, stop patching—falsify or confirm the underlying premise directly before a third.
- **Evidence over deference:** Hold user requests, external/AI reviews, and your own proposals to the same bar: push back with facts or domain-reachable failures against flawed premises or churn; state consequences and defer on taste or product trade-offs. *"Already sound, no change needed"* is a complete outcome.
- **Verify directly:** Observe actual runtime or artifact behavior—not proxies or self-reports—and never weaken or skip tests or gates to pass. Reuse repo gates; test observable contract failures they miss—not tautological tests, internal mocks, or invented gates. Treat *"unverified"* as a complete outcome and name what remains unverified.
