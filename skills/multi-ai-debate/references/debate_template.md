# Output template for `multi-ai-debate`

The synthesized debate file is the **only deliverable the user reads in full**. Each persona's raw eval is preserved (as a section or a linked `/memories/session/debate_<persona>.md` file) but the synthesis is the product. Use this structure verbatim — the synthetic example at `../../../examples/synthetic-debate.md` (in the repo) is the canonical worked example.

**File name:** `<topic>_debate_<YYYY-MM-DD>.md` in the project root (or `debates/` if the project has one).
**Length target:** 1500–3500 lines is fine; this is a reference doc, not a chat reply.

---

## File skeleton (copy this)

```markdown
# <Project / Topic> — A Debate Between <N> Evaluations

**Participants:**
- **<Persona 1 model>** `<source eval file if any>` — the "<archetype>" posture
- **<Persona 2 model>** `<source eval file>` — the "<archetype>" posture
- **<Persona 3 model>** `<source eval file>` — the "<archetype>" posture
<repeat for each persona>

**Date:** <YYYY-MM-DD>
**Format:** Opening positions → points of agreement (handshake) → contested topics (debate, one round each) → synthesis where both/all concede.

**Why this document exists:** <2–3 sentences: what single-evaluation posture hid, what the panel exposes. Frame the user's actual decision.>

---

## 0. The five-second summary

| | <Persona 1> | <Persona 2> | <Persona 3> |
|---|---|---|---|
| One-line thesis | "<...>" | "<...>" | "<...>" |
| Posture | <ship/refine/architect/...> | <...> | <...> |
| Sees <Issue X> as | <severity + framing> | <...> | <...> |
| Sees <Issue Y> as | <...> | <...> | <...> |
| Top near-term proposal | <letter> | <letter> | <letter> |
| Architecture changes | <for/against + why> | <...> | <...> |
| Tone | <...> | <...> | <...> |

---

## Part I — Opening positions

### <Persona 1 model>'s opening

> "<direct quote or paraphrase of the persona's opening position, in its own voice>"

<1–2 paragraphs explaining the posture: how it frames the project, what it treats as the scarce resource, what it therefore recommends.>

### <Persona 2 model>'s opening
<same structure>

### <Persona 3 model>'s opening
<same structure>

**The fundamental axis of disagreement:** <1–2 sentences naming the single axis the personas diverge along (e.g. ship-vs-refine, scope-freeze-vs-depth, structure-vs-iteration). Both/all postures are internally coherent; the maintainer's actual <routing variable> determines which is right — and <none/which> of the evaluations asked that question.>

---

## Part II — Points of agreement (the handshake)

Before the debate, the full list of convergences — these are not in dispute and should just be done:

1. **<Agreement 1.>** <1 sentence each persona's endorsement.>
2. **<Agreement 2.>** <...>
<... continue — usually 6–12 items.>

**Where they shake hands immediately:** <1 sentence: items N–M are design/approach endorsements — no action. Items P–Q are concrete shared to-dos.>

---

## Part III — The debates

### Debate 1 — <topic, phrased as a question>

**<Persona A>'s position: <one-line stance>.**
<2–4 paragraphs: the position, the reasoning, what it rules out. Quote the persona's eval where useful.>

**<Persona B>'s position: <one-line stance>.**
<2–4 paragraphs: the response. Concedes what, defends what.>

<If a 3rd persona weighs in, add its position here.>

**The handshake:** <1–2 sentences: where they actually agree under the disagreement, what the resolution pattern is.>
- <Persona A> concedes: <concrete>
- <Persona B> concedes: <concrete>

> **Resolution:** <sequence / empirical test / routing question / exception>. <1–2 sentences on the resolution and why.>

---

### Debate 2 — <topic>
<same structure>

### Debate 3 — <topic>
<same structure>

<Continue for each posture-driven disagreement. Bound: usually 3–7 debates. Don't exceed the number of genuine posture-driven disagreements — filler debates waste the reader's attention.>

---

## Part IV — Where the debate reveals a deeper question

<2–4 paragraphs. This is the highest-value section of the file.>

The <N> evaluations, taken together, expose a question <none / only some> of them ask directly: **<the deeper question, often the routing variable>.**

- If <branch A> is the near-term goal, <Persona 1>'s posture is correct: <what it implies>.
- If <branch B> is the actual situation, <Persona 2>'s posture is correct: <what it implies>.

**The maintainer should answer this explicitly and record the answer in <project's status file>.** All evaluations implicitly assume one posture or another and <none/which> checks. This is the single highest-value action item from the debate — it determines which proposal list to follow.

A useful diagnostic: <a concrete question the maintainer can answer to route — e.g. "is there a deadline?", "is this for internal use or external users?", "is the foundation stable or still shifting?">. If <answer A>, <Persona 1> wins. If <answer B>, <Persona 2> wins. <Persona 3>'s <hygiene/safety/concerns> win as always-good regardless.

---

## Part V — The unified handshake (concrete merged action list)

Synthesizing the debate resolutions into one priority-ordered list. Notation: **[<P1>]** = <Persona 1> origin, **[<P2>]** = <Persona 2> origin, **[B]** = both, **[<P1>+<P2>]** = sequenced from both.

### Tier 0 — Prerequisite decision (do first, blocks tiering)
1. **[Meta]** <the routing question — maintainer decides and records in <status file>. This determines Tier 1 vs Tier 2 priority.>

### Tier 1 — <Posture-independent label, e.g. Correctness / unblock> (all postures agree; do regardless)
2. **[<P?> <letter>]** <action>
3. **[<P?> <letter>]** <action>
<... 4–8 items. These are the things every persona flagged.>

### Tier 2 — If <routing answer A> posture (<Persona 1> prioritized)
9. **[<P1> <letter>]** <action>
<...>
**OR**
### Tier 2′ — If <routing answer B> posture (<Persona 2> prioritized)
9′. **[<P2> <letter>]** <action>
<...>

### Tier 3 — <Posture-independent label, e.g. Hygiene> (both postures; do whenever)
15. **[<P1>+<P2> <letter>]** <action>
<...>

### Tier 4 — Deferred to <milestone> (<reason>)
29. **[<P?> <letter>]** <action>
<...>

---

## Part VI — Closing statements

### <Persona 1 model>'s closing
<2–3 sentences: one concrete concession, one thing it stands by, one thing the panel collectively missed.>

### <Persona 2 model>'s closing
<same structure>

### <Persona 3 model>'s closing
<same structure, if 3+ personas>

### Shared closing
<2–4 sentences: the meta-take. "The N evaluations are complements, not substitutes." Which posture wins under which routing. What all postures missed. The Tier 0 routing question is the highest-value output.>

---

*End of debate. This document is a synthesis of <source eval files>, all dated <date>. No code was modified; no project files were changed. The merged action list (Part V) supersedes neither source evaluation — it routes between them based on the maintainer's posture, which <none/which> source asked about.*
```

---

## Worked example (abridged from the RegStatusNet debate)

The canonical full example is `regstatusnet-debate.md` in the repo's `examples/` folder. Key move it makes that any new debate should copy:

1. **The five-second summary table** (Part 0) lets the reader see all postures at a glance before committing to read 3000 lines.
2. **The handshake (Part II) is explicit about which agreements are "approach endorsements, no action" vs "shared to-dos"** — prevents the reader from re-litigating settled items.
3. **Each debate (Part III) ends with a `> Resolution:` line** — the reader can skim just the resolutions if they're short on time.
4. **The deeper question (Part IV) names the routing variable explicitly** — in the RegStatusNet case it was "is there a submission deadline?" That single question routes the entire Tier 2 vs Tier 2′ split.
5. **Tiers 2 and 2′ are alternatives, not accumulations** — the user picks one based on the Tier 0 answer. Don't merge them into one big list; that defeats the point.
6. **Each closing statement contains exactly one concrete concession** — "GLM concedes that gate re-estimation is zero-cost correctness, not capability expansion, and should be excepted from the freeze." Vague concessions ("GLM concedes DeepSeek has a point") are useless.
7. **The footer names what the panel missed** — the routing question — rather than claiming the panel was complete.

---

## Quality checklist (before writing the file)

- [ ] Every persona's raw eval is preserved (section or linked memory file), not lost in synthesis.
- [ ] The five-second summary table has one row per persona.
- [ ] The handshake lists concrete agreements, not vague "they broadly agree on X."
- [ ] Each debate has both/all positions stated before the resolution.
- [ ] Each resolution is one of: **sequence / empirical test / routing question / exception** — not "they sort of agreed."
- [ ] The Tier 0 routing question is **bolded and at the top of Part V**, not buried in Tier 3.
- [ ] Tier 2 and Tier 2′ are alternatives, not concatenated.
- [ ] Every action item is tagged `[<persona letter>]` for provenance.
- [ ] Each closing statement has exactly one concrete concession.
- [ ] The footer names the question the panel missed.
- [ ] The file is dated and placed in project root or `debates/`.

If any checkbox fails, revise before returning the file to the user.
