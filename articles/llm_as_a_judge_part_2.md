<img src="images/llm_as_judge.jpg" width=1000 height=250>

# Towards LLM-as-a-Judge for Regulatory Compliance

*Part 2 This is an open experiment, expect updates.*

[Part 1](llm_as_judge_part_1.md) introduced the challenge of automating a crosswalk identifying NIST AI RMF guidance to support EU AI Act of 2024 compliance.

## Foster Human Learning and Leverage AI Speed

Summarize each Article then compare the summary to the playbook field, `section_about`.  If there is a match, list the core function in the crosswalk.

### Validate the AI Article Summary

1. Ask a Human to review a subset of Articles and write a Human Ground Truth (HGT) summary for each.
2. Prompt AI to summarize each Article in the subset.  Here's the prompt:

```
    prompt = f"""Evaluate the following text and provide a clear, accurate, and concise summary of each Article  for Article 1 - Article 27.  
Begin each summary with the Article number.
Keep only key facts, obligations, or main points from the original text of the Article.
Add a one sentence summary for any referenced Article plus the Article number and any paragraph citation.  Here is an example:
Article 7 empowers the Commission to adopt delegated acts per Article 97 to amend high-risk use cases in Annex III. Article 7(2) defines criteria for classifying use cases as high risk.
Do not add outside assumptions.
Return a list of ONLY the summary text with no surrounding quotes or markdown fences in a json file:
[
{
  "article_number": "7",
  "article_summary": ""
}
]
Text:
{text}
"""
```

3. Use another AI to compare and rank how well AI performed against HGT.  This technique is called "LLM-as-a-Judge".
4. Try different models until AI writes acceptable summaries, then use this model to generate the remaining summaries for Human review.  This approach is designed to speed up delivery while prioritizing human learning.

### Validate Selection of Core Functions

Repeat this process, asking a Human to review the Article and select applicable core functions.  Record this as Human Ground Truth.  Prompt AI to select core functions.  Use another AI to compare the AI selections to HGT.  Once the scores are acceptable, use the model to generate the crosswalk for human review.


### Scores

| Score | Meaning |
| :---: | --- |
| **5** | Core legal meaning, obligations, and nuance match closely. |
| **4** | Mostly accurate with minor wording differences or small omissions that don't change the core rule. |
| **3** | Partially accurate, but missing important details or containing noticeable imprecision. |
| **2** | Major gaps or misleading statements that alter the legal meaning. |
| **1** | Mostly incorrect or unrelated. |
| **0** | Outside the intended 1–5 range (may appear if a model treats the score as 0-indexed or judges a complete mismatch). |

### Other Evaluation Fields

* **scope_and_exceptions_pass** (`true` / `false`): `true` is better.  The AI summary preserved important qualifiers and exceptions without overgeneralizing.
* **no_unsupported_claims_pass** (`true` / `false`): `true` is better.  The AI summary did not invent rules, obligations, or citations not present in the ground truth.
* **key_nuance_differences**: Explains why the score was not a perfect match, ideally empty or noting only minor differences.



