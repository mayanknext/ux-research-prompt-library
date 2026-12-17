# UX Research Prompt Library

**Prompts for every stage of a UX research study, written by a researcher and built so that AI supports the method without replacing it.**

Each prompt has a defined role, the inputs it needs, an output schema and built-in guardrails such as "flag low-confidence claims" or "never invent quotes". Copy them into any LLM, or chain them in n8n or Dify.

> Author: **Mayank Tiwari** — Research × AI × Design leader

---

## Library map

| Stage | Prompt | Output |
|---|---|---|
| Plan | Research plan from a business question | Objectives, questions, method, sample, timeline |
| Recruit | Screener builder | Screener with disqualifiers and quotas |
| Field | Discussion guide | Warm-up → core → probes → wrap-up |
| Field | Usability task writer | Scenario-based tasks with success criteria |
| Analyse | Transcript coder | Tagged excerpts against a codebook |
| Synthesise | Affinity clustering | Themes with supporting quotes and counts |
| Synthesise | Insight → HMW | Insight statements and How-Might-We questions |
| Model | Evidence-based persona | Persona traceable to source data |
| Report | Exec summary | One-page decision brief |

## Example: insight-to-HMW

```text
ROLE: You are a senior UX researcher.
INPUT: A list of research themes, each with supporting quotes.
TASK: For each theme write
  1. An insight statement: "[User] needs [need] because [reason], but [barrier]."
  2. Three How-Might-We questions, each at a different scope: narrow, mid and broad.
RULES:
  - Use only the evidence provided. Never invent quotes or users.
  - If a theme has fewer than 3 supporting quotes, mark it LOW CONFIDENCE.
  - Keep the user's language; do not turn it into marketing copy.
OUTPUT: Markdown table with the columns Theme | Insight | HMW (narrow) | HMW (mid) | HMW (broad) | Confidence
```

## Example: evidence-based persona

```text
ROLE: You are a research synthesist.
INPUT: Coded interview excerpts tagged by participant ID.
TASK: Build one persona that is grounded in the data.
RULES:
  - Every attribute must cite participant IDs, e.g. (P3, P7).
  - Separate OBSERVED behaviour from INFERRED motivation.
  - Do not add demographic details that are not in the data.
OUTPUT: Goals, behaviours, pain points, context of use, quotes, evidence table.
```

## Principles

1. **The method comes first and the model second.** Prompts encode research rigour.
2. **Traceability.** Every output links back to evidence.
3. **Honest uncertainty.** Low-confidence claims are flagged and never hidden.

## Roadmap

- [ ] `prompts/`: one file per prompt, with its version history
- [ ] `chains/`: end-to-end study chains (plan → report)
- [ ] `eval/`: test cases for each prompt in promptfoo

## Related

[synthetic-to-validated](https://github.com/mayanknext/synthetic-to-validated) · [ai-research-agents](https://github.com/mayanknext/ai-research-agents) · [awesome-ai-ux-research](https://github.com/mayanknext/awesome-ai-ux-research)

## License

MIT
