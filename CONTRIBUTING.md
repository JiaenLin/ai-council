# Contributing to `council`

Thanks for considering a contribution. `council` is small on purpose — the goal is **more postures, more worked examples, broader agent support** — not framework growth.

---

## The three contributions that matter most

### 1. New personas (highest value)

The persona library is the heart of `council`. More postures = more divergence = better debates.

**Add one** by appending to [`skills/multi-ai-debate/references/personas.md`](skills/multi-ai-debate/references/personas.md) with this exact structure:

```markdown
### N. <Model name> — The <Archetype>

**Posture:** <one sentence — the stance this persona takes>
**Lens:** <what it pays attention to>
**What it tells you to do:** <guidance>
**Quote style:** <voice examples>
**Known blind spot:** <so the moderator can call it out>

**SYSTEM PROMPT:**
<the prompt to paste into the subagent>
```

**Naming convention:** `<model>-<number> — The <Archetype>`. Keep the model name accurate if you're routing through that model for real; otherwise it's a label — be honest about that.

**Most-needed archetypes** (open issues for these):

| Archetype | What it adds | Why it's missing |
|---|---|---|
| **Domain Expert** | Field-specific scientific/technical claim-checking | Requires per-domain variants |
| **Reviewer** | Peer-review simulation; "would this pass?" | Hard to make non-generic |
| **Maintainer** | 2-year-later maintenance cost | Different lens from Architect |
| **Customer** | End-user perspective | Domain-dependent |
| **Skeptic** | Assumes artifact is wrong until proven otherwise | Adversary-adjacent but constructive |

**Persona review criteria:**
- [ ] The posture genuinely diverges from existing personas (would change at least one debate outcome)
- [ ] The blind spot is named honestly (so the moderator can call it out)
- [ ] The system prompt is self-contained and pasteable into a subagent
- [ ] The quote style is distinct from existing personas

### 2. Worked examples

Real debates are the best documentation. Drop a sanitized debate output into `examples/`:

- File name: `<short-name>-debate.md`
- Must include the full structure (5-second summary → handshake → debates → Tier 0 routing question → tiered action list)
- Must be real (or clearly marked as synthetic)
- Strip sensitive info (project names, internal paths, identifying details)

The synthetic example ([`examples/synthetic-debate.md`](examples/synthetic-debate.md)) is the template for quality.

### 3. Agent adapters

If you've wired `council` into an agent not in the README's "Works with" table, document the install path:

- Where the skill folder goes
- Any quirks (does the agent support subagents? parallel subagents? file output?)
- A 3-line install snippet

Update the README's "Works with" table and the install section in the same PR.

---

## Code of conduct

Be constructive, be honest about blind spots (in personas and in people), and remember that the goal is **structured divergence** — not consensus. If a PR flattens disagreement into averaged consensus, it's probably going against the skill's design.

---

## What `council` is *not* trying to be

- ❌ A framework (don't add abstractions, registries, plugin systems)
- ❌ A platform (don't add a server, API, UI)
- ❌ A multi-model router (that's OpenRouter's job — `council` just hooks in)
- ❌ A consensus engine (the value is *visible disagreement*, not agreement)

If your PR adds complexity in any of these directions, expect pushback. The smallest version that ships the value is the right version.

---

## Dev setup

```bash
git clone https://github.com/JiaenLin/ai-council.git
cd ai-council
# No build step. The skill is just markdown files.
# To test: copy skills/multi-ai-debate into your agent's skills folder and invoke /multi-ai-debate
```

The skill's only "dependencies" are:
- An agent that loads skills from a folder
- Subagent support (for the parallel persona step)

---

## Filing issues

- **Bug in the flow** (handshake didn't surface X, debate ran forever, Tier 0 missing) → file with the input that triggered it
- **Persona is weak** (doesn't diverge, blends into another) → file with the eval output showing the problem
- **Feature request** → check the "What council is not trying to be" list first

---

## License

By contributing, you agree your contributions are licensed under the [MIT license](LICENSE).

---

<p align="center">
  <em>The disagreement is the product. Ship more of it.</em>
</p>
