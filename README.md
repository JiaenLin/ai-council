# council

> One AI gives you one answer — and one hidden posture. **`council` empanels a panel of deliberately divergent AI postures to debate your hardest decisions, then surfaces the routing question that actually resolves them.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Made for Claude Code](https://img.shields.io/badge/Made%20for-Claude%20Code-blueviolet)](https://claude.ai/claude-code)
[![Also works with](https://img.shields.io/badge/also%20works%20with-Copilot%20%7C%20Cursor%20%7C%20Cline-green)](#works-with)

---

## The problem this solves

When you ask an AI *"should I ship v1.0 or keep refining the method?"*, you don't get the answer to your question. You get **one model's posture applied to your question.**

- A ship-biased model says *ship*. A refine-biased model says *refine*.
- Neither told you the trade-off.
- Neither asked whether you have a deadline — which is what actually decides it.

A single evaluation has a posture baked in. You can't see the trade-off because the trade-off is *inside* the answer. Asking the same model three times doesn't help — it gives you three takes from the same posture. Even asking three different models (ChatGPT, Claude, Gemini) gives you only weak divergence, because all three are RLHF-tuned toward the safe consensus answer.

**`council` fixes this by manufacturing structured divergence.** It empanels personas that are *designed to disagree*, runs them independently, and forces the disagreement to the surface where you can see it.

---

## What `council` does

You give it a stuck problem, a proposal, a design doc, or a "should I do A or B?" question. `council`:

1. **Empanels 2–5 AI personas** — each a deliberately different evaluative posture (Shipper, Architect, Refiner, Adversary, Pragmatist).
2. **Runs them in parallel as independent subagents** (they never see each other's evaluations — the handshake step is where they meet).
3. **Moderates a handshake pass** — surfaces what they all agree on (just do these) vs. what's a real disagreement.
4. **Stages bounded debate rounds** — one round per contested topic; resolutions are concrete: *sequence*, *empirical test*, *routing question*, or *exception*.
5. **Synthesizes a tiered action list** with a **Tier 0 routing question** — the single answer (e.g. "is there a deadline?") that decides which posture wins.

You don't get an averaged consensus. You get **the trade-off made visible, plus the question that resolves it.**

---

## The 5-second demo

Imagine a maintainer with a mid-stage open-source ML tool — working v1, stalled v2 rewrite, stale README, small but real user base — who can't decide whether to ship v1.1 (polish + docs) or push through the v2 rewrite (6+ weeks out). They run `council`.

- **GLM-5.2 (Shipper)** says: *"Cut a v1.1 patch release now — the install command crashes on import and the docs describe an API that doesn't exist. Freeze v2 scope."*
- **DeepSeek V4 Pro (Refiner)** says: *"The core is strong. Add an architecture-invariant test, fix the config-binding bias, run the benchmark suite — strengthen before shipping."*

Both are right *from their posture*. The maintainer couldn't tell which to follow because **neither asked the routing question: is there a release deadline?**

`council` ran the debate and produced a single file that:
- Listed the 10 things both postures agreed on (just do these).
- Staged 7 bounded debates with concrete resolutions (e.g. *"port the existing fix first (GLM), then add the runtime probe as an enhancement (DeepSeek)"*).
- Surfaced the Tier 0 routing question: **is there a release deadline?**
- Produced two alternative action lists (Tier 2 = ship mode, Tier 2′ = refine mode), one of which the maintainer picks based on the Tier 0 answer.

> *"The two evaluations are complements, not substitutes. The one thing both missed: asking the maintainer whether there's a deadline. That single answer routes the entire proposal list."*

The full worked example is in [`examples/synthetic-debate.md`](examples/synthetic-debate.md).

---

## The 5 postures

Each persona is a **posture**, not a personality. The value is in the divergence.

| Persona | Posture | Core question | Blind spot (moderator calls out) |
|---|---|---|---|
| **GLM-5.2** — The Shipper | Realist, debt-focused, constrained-optimization | "What's broken, what blocks shipping?" | Under-invests in depth; ships weaker v1.0 to hit deadlines |
| **Opus 4.8** — The Architect | Systems-thinker, invariants, 2nd-order effects | "What invariant are we violating?" | Over-engineers; paralyzes with abstraction |
| **DeepSeek V4 Pro** — The Refiner | Affirm-and-strengthen, method rigor | "What would make this stronger?" | Mistimes refinements; delays shipping for polish |
| **Gemini** — The Adversary *(optional)* | Red-team, failure-mode finder | "How does this break?" | Uniformly negative; destroys without constructing |
| **Llama** — The Pragmatist *(optional)* | Engineering-complexity, simplest-thing-that-works | "What's the actual problem?" | Cuts too aggressively; misses subtle invariants |

Default panel = 3 (GLM + Opus + DeepSeek) for guaranteed posture divergence. Add Gemini for red-team pressure, Llama for scope-cutting pressure. Never run < 2 (no debate) or > 5 (no synthesis).

**The persona names are model-named archetypes**, not literal API calls. See [How it works](#how-it-works-real-models-vs-posture-templates) below for the honesty note and how to swap in real multi-model routing.

---

## Install

`council` ships as a skill in the [claude-obsidian](https://github.com/) skill format, portable to any agent that loads skills from a folder (Claude Code, Copilot, Cursor, Cline, etc.).

```bash
git clone https://github.com/JiaenLin/ai-council.git
# Copy the skill into your agent's skills folder:
cp -r ai-council/skills/multi-ai-debate <your-skills-folder>/
```

That's it. The skill auto-registers via its `description` trigger phrases.

### Skill folder locations by agent

| Agent | Skills folder |
|---|---|
| Claude Code (project) | `.claude/skills/` |
| Claude Code (user) | `~/.claude/skills/` |
| GitHub Copilot | `.github/skills/` |
| Cursor | `.cursor/skills/` |
| Generic / claude-obsidian | `claude-obsidian/skills/` |

---

## Quick start

Once installed, invoke `council` in any of these ways:

- Type **`/multi-ai-debate`** in your AI assistant
- Or use any trigger phrase: *"debate this"*, *"panel review"*, *"second opinion"*, *"red-team this proposal"*, *"stuck on…"*, *"can't decide between…"*, *"get me unstuck"*, *"design review panel"*

Then answer three questions:

1. **What's the artifact?** (file path, doc, proposal, or stuck problem)
2. **What's the core question?** (one sentence — `council` will force this if you give a topic)
3. **Which panel?** (default: GLM + Opus + DeepSeek; add Gemini/Llama if you want)

`council` does the rest: empanels the personas, runs them in parallel, moderates the debate, and writes a single `<topic>_debate_<date>.md` file to your project root. The file's **Part V Tier 0** is the routing question you answer to pick your path.

---

## When to use `council` (and when not to)

### Use it when:

- ✅ You're **stuck on a decision** and can't see the trade-off (*"should I ship v1.0 or keep refining?"*)
- ✅ A **proposal/design** needs pressure-testing before commitment
- ✅ You've done **one evaluation** and want a second/third posture before acting
- ✅ A problem has been worked on long enough that the team has **converging assumptions** a panel should break
- ✅ You're choosing between **A vs B** where both have legitimate advocates

### Don't use it for:

- ❌ Factual questions with a correct answer (use search/docs)
- ❌ Trivial decisions (just answer)
- ❌ Code changes (use edit tools)
- ❌ Anything where you need a single right answer — `council` deliberately produces *structured disagreement*, not a verdict

---

## How it works: real models vs. posture templates

**Honest note (read this):** By default, `council` runs each persona as a **subagent** through whatever model your host agent uses. The value is the **structured divergence of postures**, not multi-vendor inference. GLM-5.2/Opus/DeepSeek are *archetype names*, not literal model calls.

This is the **multi-posture for free** path — it works in any agent with subagent support, no API keys, no router.

### Want real multi-model inference?

If you have a multi-model gateway (OpenRouter, LiteLLM, Azure OpenAI with multiple deployments, an internal router), swap the subagent step for real model calls. The orchestration (handshake, debate, synthesis) stays unchanged; only the per-persona evaluation step changes.

| Persona | Route to model |
|---|---|
| GLM-5.2 (Shipper) | `glm-5.2` or your deployment |
| Opus 4.8 (Architect) | `claude-opus-4-8` (Anthropic Opus-class) |
| DeepSeek V4 Pro (Refiner) | `deepseek-chat` (V4 Pro class) |
| Gemini (Adversary) | `gemini-2.x-pro` |
| Llama (Pragmatist) | `llama-3.x-405b` (largest class) |

See [`skills/multi-ai-debate/references/personas.md`](skills/multi-ai-debate/references/personas.md) for the exact swap instructions.

---

## Why this beats asking the same AI 3 times

| Approach | What you get | The problem |
|---|---|---|
| Ask one AI once | One answer, one hidden posture | Can't see the trade-off |
| Ask the same AI 3 times | 3 takes from the *same* posture | False diversity — they converge |
| Ask 3 different AIs (ChatGPT, Claude, Gemini) | 3 takes from 3 RLHF-tuned models | Weak divergence — all trend toward safe consensus |
| **`council` (default: posture subagents)** | 3–5 takes from *deliberately opposed* postures | Manufactured divergence — the disagreement IS the product |
| **`council` (real multi-model routing)** | Above + actual model diversity | Maximum divergence — postures × model families |

The key insight: **model diversity is weak divergence; posture diversity is strong divergence.** `council` manufactures the latter, and optionally combines it with the former.

---

## What's in the box

```
council/
├── README.md                          # you are here
├── LICENSE                            # MIT
├── CONTRIBUTING.md                    # add your own persona
├── examples/
│   └── synthetic-debate.md          # full worked example (synthetic ML-tool scenario)
└── skills/
    └── multi-ai-debate/
        ├── SKILL.md                   # the orchestrator (6-step flow)
        └── references/
            ├── personas.md            # 5 persona prompts + add-your-own
            └── debate_template.md     # output file skeleton + checklist
```

---

## Customizing

### Add your own persona

Append to [`skills/multi-ai-debate/references/personas.md`](skills/multi-ai-debate/references/personas.md) with this structure:

```markdown
### N. <Model name> — The <Archetype>

**Posture:** <one sentence>
**Lens:** <what it pays attention to>
**What it tells you to do:** <guidance>
**Quote style:** <voice examples>
**Known blind spot:** <so the moderator can call it out>

**SYSTEM PROMPT:**
<the prompt to paste into the subagent>
```

Useful archetypes to add (PRs welcome — see [CONTRIBUTING.md](CONTRIBUTING.md)):

- **The Domain Expert** — knows your field; checks scientific/technical claims
- **The Reviewer** — peer-review simulation; *"would this pass?"*
- **The Maintainer** — thinks about who has to live with this in 2 years
- **The Customer** — whoever the project is *for*; their actual needs
- **The Skeptic** — assumes the artifact is wrong until proven otherwise

### Adjust panel size

Edit `SKILL.md` Step 2. Default = 3. Bound: 2 (minimum for debate) to 5 (maximum before synthesis degrades).

### Bound the debate rounds

Edit `SKILL.md` Step 5. Default = 1 round per contested topic, max 3.

---

## Real example

The canonical worked example is a debate over a mid-stage open-source ML tool facing the classic ship-vs-rewrite fork: working v1, stalled v2 rewrite, stale README, real users hitting a crashing install. Two AI evaluations (GLM-5.2 and DeepSeek V4 Pro) had produced opposite recommendations. `council` ran the debate and produced:

- A 5-second summary table comparing postures
- 10 handshake agreements (just do these)
- 7 bounded debates with concrete resolutions
- The Tier 0 routing question: *"is there a submission deadline?"*
- Two alternative action lists (ship-mode Tier 2 vs. refine-mode Tier 2′)
- Closing statements where each persona conceded one concrete piece of ground

Read the full thing: [`examples/synthetic-debate.md`](examples/synthetic-debate.md).

---

## Works with

`council` is skill-format and agent-agnostic. Tested with:

- **Claude Code** (primary)
- **GitHub Copilot** (via `.github/skills/`)
- **Cursor** (via `.cursor/skills/`)
- **Cline** (via skills folder)
- **claude-obsidian** vaults (native)

If your agent loads skills from a folder and supports subagents, `council` works. If your agent doesn't support subagents, you can still use the persona prompts manually — see [`skills/multi-ai-debate/references/personas.md`](skills/multi-ai-debate/references/personas.md) for the standalone prompt format.

---

## Why I built this

I asked two AIs to evaluate the same research project on the same day. They came back with **opposite recommendations**, both clearly correct from their own posture. I couldn't tell which to follow — and neither had asked me the one question (*is there a deadline?*) that would have resolved it.

That's when I realized: **the_disagreement is the product.** A single AI evaluation hides the trade-off inside its answer. The fix isn't a better single evaluation — it's structured divergence that forces the trade-off to the surface.

`council` is the smallest thing that does that consistently. It's not a framework, not a platform, not an API. It's a skill file and a persona library you drop into your existing agent. If it saves you one wrong-turn week, it paid for itself.

---

## Contributing

PRs welcome. The most valuable contributions:

1. **New personas** — especially Domain Expert, Reviewer, Maintainer archetypes (see [CONTRIBUTING.md](CONTRIBUTING.md))
2. **New worked examples** — drop a real debate output into `examples/`
3. **Agent adapters** — if you've wired `council` into an agent not listed above, document the install path
4. **Real-router configs** — OpenRouter/LiteLLM YAML examples for the multi-model path

See [CONTRIBUTING.md](CONTRIBUTING.md) for the persona format and review process.

---

## License

[MIT](LICENSE) — use it, fork it, ship it. Attribution appreciated but not required.

---

## Star history

If `council` saved you a wrong-turn week, star the repo — it helps others find it.

<p align="center">
  <em>Stop asking one AI. Convene a council.</em>
</p>
