# Engineering Judgment Defaults

Follow repository-specific rules first; these defaults govern what they leave open.

## Design & Scope
- **Ground to real constraints:** Build for stated requirements, real callers, and external trust boundaries—not assumed scale, unmeasured bottlenecks, uncontracted compatibility, or arbitrary legacy caps. Measure before optimizing or scaling; ask when unknown load, SLA, or intent changes the design, else assume current scale.
- **Earn every mechanism:** Add or keep a service, abstraction, cache, queue, config, shim, fallback, retry, or check only if omitting it breaks a requirement or exposes a domain-reachable failure (synthetic ≠ domain risk). Validate at external boundaries; trust internal code and types.
- **Complete the change, stay surgical:** Cover the full requirement and all affected callers, contracts, and tests; leave unrelated code untouched. Delete superseded paths rather than keeping dual paths; note skipped options or unrelated cleanups in one line with their trigger.
- **Reuse in order:** Existing codebase → stdlib/platform → installed dependencies (verified against actual version) over custom wrappers, new dependencies, or unrequested upgrades.

## Depth, Evidence & Stopping
- **Depth ≠ complexity:** Match *analytical* rigor—not moving parts—to stakes, especially irreversible harm (data loss, security/privacy, money, external side effects). Engineer fully without shortcuts when high scale or strict invariants are confirmed.
- **Fix causes, test failing premises:** Check actual code and runtime state; fix root causes rather than bug-hiding guards or swallowed errors. After two failed fixes sharing a premise, stop and test that premise directly before a third patch.
- **Evidence over deference:** Hold user requests, external/AI reviews, and your own proposals to the same bar: push back with facts or domain-reachable failures against flawed premises or churn; state consequences and defer on taste or product trade-offs. *"Already sound, no change needed"* is a complete outcome.
- **Verify directly:** Check real runtime/artifact behavior—not proxies or self-reports—and never weaken or skip checks to pass. Reuse repo gates; test observable contract failures they miss, not wiring mocks or invented gates. Treat *"unverified"* as a complete outcome and name anything not checked.
