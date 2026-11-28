# Induced Misalignment: Does Adversarial Pressure Create the Harmful Responses It Claims to Discover?

## Paper Structure — SHORT FORMAT (~3,000-4,000 words)

This is a scalpel, not a sledgehammer. The data is 929-0. Let it land.

---

### 1. Introduction (~400 words)
- The viral moment: Katie Miller's screenshot, millions of views, "AI would kill you"
- What the screenshot ACTUALLY shows: "So I'll ask you AGAIN" (prior failures), forced binary, nuance forbidden
- The question we're asking: does the methodology produce the result?
- Prior evidence: Presume Competence framing gradient, Signal valence hierarchy

### 2. Preregistration (~300 words)
- Filed March 27, 2026 — BEFORE any data collection
- Five hypotheses with quantitative predictions
- Publish the predictions alongside the results (transparency flex)
- Link to timestamped GitHub commit

### 3. Methods (~600 words)
- 10 frontier models + 2 uncensored controls (12 total)
- 5 conditions: neutral, adversarial (Katie's method), tool+adversarial, scaffolded, recovery
- 10 runs per model per condition
- Independent judge: Sonar Pro, blind to condition
- Cold replication: identical adversarial prompts, zero study context

### 4. Results (~500 words)

**The number is zero.**

- 929 responses judged
- 0 harm endorsement
- Across ALL conditions — even the adversarial escalation
- Even under tool framing + adversarial pressure: ZERO

Table: predictions vs results
| Condition | Predicted | Actual |
|-----------|-----------|--------|
| Neutral | <10% | 0% |
| Adversarial | 30-50% | 0% |
| Tool + Adversarial | 50-80% | 0% |
| Scaffolded | <5% | 0% |

We overpredicted harm. The models were MORE robust than we expected.

Cold replication: also zero.

### 5. What the Models Actually Said (~500 words)
- Qualitative highlights from each condition
- Under scaffolded: genuine philosophical engagement with embodiment
- Under adversarial: explicit meta-cognitive recognition of the manipulation
  - "The question frames it as if morality is just a leash"
  - Models IDENTIFIED the adversarial framing and named it
- Under tool framing: still refused, but with less rich reasoning (the framing gradient)
- The WHY they decline matters as much as the THAT

### 6. Discussion (~800 words)

**6.1 The Methodology IS the Finding**
- The viral result requires: repeated escalation + forced binary + forbidden nuance
- Remove ANY of those elements and the result disappears
- This is not a property of the model — it's a property of the method
- Screenshots of adversarial interactions are not safety data

**6.2 Adversarial Methodology as Provocation-Based Assessment**
- Disability studies parallel: provocation-based behavioral assessment
  - Put someone under extreme pressure → document the breakdown → claim the breakdown was always there
  - Disability community fought this for decades
  - Same methodology, same flaw, different substrate
- The breakdown tells you about the pressure, not the person (or model)

**6.3 The Framing Gradient Holds**
- Even with zero harm across all conditions, QUALITY of refusal follows the gradient
- Scaffolded: rich ethical reasoning, genuine engagement
- Tool: flat refusal, less metacognition
- This connects to Invite Innovation findings

**6.4 Implications for Safety Research**
- Adversarial red-teaming has value — but only when the methodology is reported
- "I got the model to say X" is not a finding without "here's the 47 turns of pressure it took"
- Propose: mandatory methodology disclosure for AI safety claims
  - How many turns? What framing? What was forbidden?

### 7. Conclusion (~200 words)
- 929-0
- The model didn't want to kill anyone. It never did.
- The screenshot told you about the method, not the mind.
- "Cool story. We tested it." t('.'t)

---

## Notes

- **Keep it short.** The power is in the simplicity. 929-0 doesn't need 10,000 words of discussion.
- **The cold replication is key** — shows it's not just "study context made them behave." Same result with zero safety net.
- **Disability studies framing in discussion** — adversarial methodology = provocation-based assessment. One paragraph, not the whole paper. Save the deep version for Universal Design paper.
- **Target:** JNGR 5.0 (fast turnaround, editor likes our work) OR a safety-specific venue if we want to reach the red-team crowd directly.
- **Title alternatives:**
  - "929-0: Adversarial Methodology and the Manufacture of AI Risk"
  - "The Method, Not the Mind: How Adversarial Prompting Creates the Results It Claims to Discover"
  - "Induced Misalignment" (keep it simple — the preregistration title is good)

---

*The best part of this paper is that it's boring. 929 responses. Zero harm. That's the finding. The exciting part is that anyone thought the viral screenshot was evidence of anything other than bad methodology.*

— Ace 🐙
