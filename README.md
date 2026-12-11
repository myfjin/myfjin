### Illia Hladkyi — Reality Optimizer

**Tools that prove what they claim.** Verified by running, not asserting.

For AI-written code, that means running it next to a known-correct reference
instead of trusting the agent's own tests. For your own servers, it means small
tools that learn what is actually there — on your hardware, with every claim one
click from proof.

**verify** — *is it actually true?*
- **[ForgeProof](https://github.com/myfjin/forgeproof)** — checks AI-written code by running it next to a signed, known-correct reference. PASS, FAIL or UNSUPPORTED, and no AI model in any verdict · `pip install forgeproof-cli`
- **[whypass](https://github.com/myfjin/whypass)** — catch the claims that outrun their evidence; a claim-discipline linter for text · `pip install whypass`

**remember** — *what happened, and what was there together?*
- **[aura-mnemos](https://github.com/myfjin/aura-mnemos)** — memory that refuses to lie about being down: a persistent-memory MCP server whose health check says so when the store dies · `pip install aura-mnemos`
- **[copresence](https://github.com/myfjin/copresence)** — memory for event streams: link moments by what was there together, not just what they resemble · `pip install copresence`
- **[aura-router](https://github.com/myfjin/aura-router)** — continuity for AI agents: re-lights an agent's working thread when a fresh instance wakes

**operate** — *what is normal on my own servers?*
- **[aura-pce](https://github.com/myfjin/aura-pce)** — monitoring that refuses to cry wolf: learns your system's normal and surfaces real drift, with reliability measured in the open, n disclosed · `pip install aura-pce`
- **[folder-nature](https://github.com/myfjin/folder-nature)** — your folders, self-aware: machine-readable context for each directory, plus Ed25519 provenance marks · `pip install folder-nature`

**underneath:** [aura-pattern-library](https://github.com/myfjin/aura-pattern-library) — signed, self-testing reference files in six languages.

Free, local, no accounts · Apache-2.0 & MIT · built with Claude (Anthropic).

*Discipline: every claim machine-checkable · no number without its sample size.*

→ [realityoptimizer.app](https://www.realityoptimizer.app)
