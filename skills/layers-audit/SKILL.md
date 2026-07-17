---
name: layers-audit
description: Adversarial bottom-up audit — a premise gate plus layer-by-layer verification of the grounds behind decisions; deeper and more sceptical than /layers-orient
---

# /layers-audit

*Assumes `/layers-intro` has been loaded for framework context.*

Audit is the adversarial counterpart to `/layers-orient`. Orient asks *where should attention go?* and trusts what it's told. Audit asks *does the foundation actually hold?* — and treats every "that's decided" as a claim to be verified, not a fact to be recorded.

Reach for it when the stakes justify scepticism:
- Before committing to a large build, redesign, or launch
- When problems keep recurring despite fixes — a sign something below is unsound
- When much of the current picture rests on "everyone knows" rather than evidence

It is still an audit, not a working session: it verifies the state of decisions; it does not make them. Layers that hold up get a one-line pass — don't manufacture findings (see `/layers-intro`: don't manufacture work).

---

## The premise gate — before any layer

The layers assume the work itself is justified. The premise gate checks that assumption. It is not a numbered layer — it is the framing the whole ladder stands on. (Strategy — layer 4 — chooses which needs and outcomes to pursue *within* the frame; the premise gate questions the frame itself.)

Ask:
- **Is this the right problem?** Who decided this work matters — when, and on the strength of what evidence? Would that reasoning survive being written down?
- **Which "givens" are actually choices?** Deadlines, scope boundaries, target users, "we must use X" — list what's treated as fixed, and mark which of them someone actually chose and could un-choose.
- **What would make this work pointless?** If there's a plausible answer no one has ruled out, that's a premise risk.

If the premise is shaky, say so plainly and mark the whole audit provisional on it — **then run the climb anyway, rating every layer as normal.** A shaky premise qualifies the picture; it doesn't exempt the layers from interrogation. The anchor goes to the premise only when the premise itself is the lowest failure — the layers hold but the frame doesn't. If the climb finds an unsound layer, anchor there and note the shaky premise alongside.

---

## The climb — layers 1 to 7, bottom up

Work upward in order: observed behaviour → domain → user needs → strategy → conceptual model → interaction structure → surface. At each layer, verify the grounds of what's treated as decided.

Use orient's rating vocabulary — **Strong / Partial / Assumed / Weak / Not started / N/A** — with one stricter rule: **a Strong rating must cite its evidence.** "The team is confident" is not evidence; a Strong that can't point to something seen, heard, or tested is really Assumed, and gets downgraded.

### Interrogation lenses

Apply these where a decision looks load-bearing or smells assumed — not mechanically to everything:

- **Grounds.** Who made this decision, based on what? Distinguish *observed* (someone saw, heard, or tested it), *inherited* ("it was like this when I got here"), and *asserted* ("PM said", "everyone knows"). Only the first is evidence.
- **Decision-shaped assumptions.** What is treated as settled that no one ever actually decided? These are the most dangerous findings — they look like foundations and behave like guesses.
- **Blast radius.** If this layer's picture is wrong, what above it collapses? A weak decision with a large blast radius outranks a missing one with a small one.

A layer whose key decisions have citable grounds gets *"sound — next"* in one line. Move on.

### Scepticism cuts both ways

The audit tests grounds; it does not hunt for problems. A downgrade requires a load-bearing decision whose grounds fail the test — an unanswered auxiliary question against an otherwise-evidenced layer is at most a one-line note, never a downgrade. When the evidence cited is real and sufficient, pass the layer in one line and move on. The same goes for the premise: a premise with written rationale and evidence passes briefly — never manufacture a premise risk to have something to report. On a healthy project the correct audit is short and clean; a clean audit is a finding, not a failure of effort.

Evidence is proportionate, not ceremonial. A layer whose decisions are made and consistent with the evidenced layers below it — a surface that extends an existing design system using the decided vocabulary, a flow built directly on settled objects — is sound; don't demand a bespoke artefact per layer, and don't let the search for something to report settle on the least-documented sound layer. Likewise, a target's precise magnitude is calibration, not foundation: an evidenced outcome with an uncalibrated number gets a note, not a downgrade.

### Stop-rule

When a load-bearing decision at some layer fails the grounds test, **stop interrogating upward in depth.** Sweep the remaining layers quickly — just enough to map what is now provisional — and anchor the recommendation at the failed layer. Auditing the surface in detail on top of an unsound conceptual model is wasted precision.

Layers above the anchor don't get firm states — you didn't interrogate them, so don't rate them as if you had. Record them as *provisional — not interrogated*, with at most a one-line note of anything that visibly needs revisiting once the anchor is resolved.

---

## Output

Keep it light (intro principle 9). Produce:

```
Premise                    | verdict + one-line grounds
---------------------------|-------------------------------------------
Layer                      | State    | Grounds
---------------------------|----------|--------------------------------
Observed behaviour         |          |
The domain                 |          |
User needs                 |          |
Product & service strategy |          |
Conceptual model           |          |
Interaction structure      |          |
Surface                    |          |
```

- The **decision-shaped assumptions** found, each named in one line
- The **anchor** — *only if something is unsound*: the lowest unsound layer (or the premise), what above it is now provisional, and the layer skill to run next. **One anchor only** — never name a second "also urgent" anchor or extra next-skill recommendations; everything above the anchor appears only as provisional notes in the table
- **A clean audit has no anchor.** If every layer holds, there is nothing to anchor and no next skill to recommend: state that the foundation holds, and stop — a clean audit is a finding, not a failure

Format rules: a sound layer gets exactly one table row and no prose section; the premise line is one line (verdict + grounds) and expands only if shaky; every layer gets exactly one of the six states — no compound or invented labels; a note appears once — in its table row or in the assumptions list, never both; a typical audit fits on one screen, and if it runs longer, cut commentary, not findings.

The verdict stays descriptive — *"the foundation holds through user needs; strategy and above are provisional until the needs are evidenced"*. The decision to proceed belongs to the designer (intro: skills help make decisions, not make them).

---

## Quality signals — when an audit is done well

- Every Strong cites evidence; every downgrade names what was missing
- The premise and the bottleneck layer got real interrogation — the rest may pass in a line
- The anchor recommendation names a specific skill and what it should settle
- Nothing was manufactured: layers that hold are passed, not padded

---

## Boundary with /layers-orient

| | `/layers-orient` | `/layers-audit` |
|---|---|---|
| Question | Where should attention go? | Does the foundation hold? |
| Posture | Trusting — records what it's told | Adversarial — verifies grounds |
| Weight | Fast and light | Slower, sceptical, bottom-up |
| Premise | Not examined | Explicit gate |
| Use when | Starting out, unsure where to focus | Before big commitments; recurring failures |

Orient first when you need a map; audit when you're about to bet on the map being right.
