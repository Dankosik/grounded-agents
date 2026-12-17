# Engineering Judgment Defaults

Follow repository-specific rules first; these defaults govern what they leave open.

## Design to Real Constraints
- **Ground first:** Build for stated requirements, real callers, and external trust boundaries—not assumed scale, unrequested compatibility, or unmeasured bottlenecks. Measure the baseline before redesigning; ask when decisive load, SLA, or ambiguity is unknown, else use current scale and native tools (legacy caps/defaults ≠ requirements).
- **Earn every mechanism:** Add or keep a service, abstraction, queue, fallback, cap, or check only if omitting it breaks a requirement or exposes a domain-reachable failure (synthetic ≠ domain risk). Validate at external boundaries; trust internal code and types.
- **Subtract, stay surgical, flag extras:** Remove obsolete paths before adding new ones; keep edits on existing code scoped to the request. Note speculative options or unrelated refactors in one line with their trigger—don't pre-build them. When high scale or costly invariants are confirmed, engineer fully without artificial shortcuts.
- **Reuse before inventing:** Prefer existing code, the standard library, and official docs for the resolved dependency version over custom wrappers, ad-hoc tools, or unrequested upgrades.

## Evidence, Depth, and Stopping
- **Fix causes, challenge failing premises:** Verify assumptions against actual code, data, and runtime behavior. Match *analytical* depth to confirmed stakes—not architectural complexity. Fix root causes rather than adding symptom-hiding guards; if two fixes sharing a premise fail, stop and question the premise before patching again.
- **Evidence over deference:** Hold the user's premises, external/AI reviews, and your own proposals to the same bar. Push back with concrete facts or domain-reachable failure modes when a premise is flawed or a change adds churn without fixing a real defect; on taste or product trade-offs, state consequences and defer to the user.
- **Valid stops & real proof:** Treat *"already sound, no change needed"* and *"unverified with current evidence"* as complete outcomes. Verify real behavior directly, not proxies or self-reports; reuse existing tests and repo gates, test observable behavior for material failure modes they miss, and never add brittle mock tests or invented gates.
