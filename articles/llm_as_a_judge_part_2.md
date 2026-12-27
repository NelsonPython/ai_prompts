<img src="images/llm_as_judge.jpg" width=1000 height=250>

# Towards LLM-as-a-Judge for Regulatory Compliance

*Part 2*

[Part 1](llm_as_a_judge_part_1.md) introduced the challenge of automating a NIST AI RMF to EU AI Act of 2024 crosswalk.  Part 2 details how LLM-as-a-Judge was used to validate summaries of each Article.  The goal is for AI to generate trustworthy summaries of each Article with minimal Human oversight.  The approach is to rank AI generated summaries and find the model that generates the best scores.


Ask a Human regulatory compliance specialist to review a subset of Articles and write a Human Ground Truth (HGT) summary for each.  Prompt AI to summarize each Article.  Use another model to compare and rank how well AI performed against HGT.  This technique is called "LLM-as-a-Judge".  Try different models until AI writes acceptable summaries, then use this model to generate the remaining summaries for Human review.  This approach is designed to speed up delivery while prioritizing human learning.  

## Validating AI-generated Summaries

First, a Human reviews a subset of EU AI Act Articles and writes a Human Ground Truth (HGT) summary for each one.  Then, AI follows the instructions in this prompt to generate another subset:

```
prompt = f"""Evaluate the following text and provide a clear, accurate, and concise summary of 
each Article  for Article 1 - Article 27.  Begin each summary with the Article number.
Keep only key facts, obligations, or main points from the original text of the Article.
Add a one sentence summary for any referenced Article plus the Article number and any paragraph citation.  

Here is an example:
Article 7 empowers the Commission to adopt delegated acts per Article 97 to amend high-risk use cases 
in Annex III. Article 7(2) defines criteria for classifying use cases as high risk.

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

**Article 1**

```
EU AI Act of 2024 Article 1

Subject matter

1.   The purpose of this Regulation is to improve the functioning of the internal market and promote the uptake of human-centric and trustworthy artificial intelligence (AI), while ensuring a high level of protection of health, safety, fundamental rights enshrined in the Charter, including democracy, the rule of law and environmental protection, against the harmful effects of AI systems in the Union and supporting innovation.

2.   This Regulation lays down:

(a) harmonised rules for the placing on the market, the putting into service, and the use of AI systems in the Union;

(b) prohibitions of certain AI practices;

(c) specific requirements for high-risk AI systems and obligations for operators of such systems;

(d) harmonised transparency rules for certain AI systems;

(e) harmonised rules for the placing on the market of general-purpose AI models;

(f) rules on market monitoring, market surveillance, governance and enforcement;

(g) measures to support innovation, with a particular focus on SMEs, including start-ups.

```

### Gemini Summary

```
"article_number": "1",
"article_summary": "Article 1 establishes the purpose of the Regulation to improve the functioning of the
internal market, promote human-centric and trustworthy AI, and ensure a high level of protection for health, 
safety, and fundamental rights while supporting innovation. Article 1(2) sets out harmonised rules for
placing AI systems on the market, prohibited practices, high-risk AI requirements, transparency rules, 
general-purpose AI model rules, market monitoring, governance, enforcement, and innovation measures."
```

### Human Ground Truth Summary

The HGT summary was written by a human with experience developing regulatory compliance crosswalks.

```
Article 1 explains that the Regulation aims to promote human-centric and trustworthy AI and improve the internal 
market while ensuring high protection of fundamental rights and safety against AI harms. It establishes harmonized 
rules, prohibitions, and specific requirements for the deployment of all AI systems, including high-risk and 
general-purpose models, while also governing market surveillance and supporting innovation.
```

## LLM-as-a-Judge

How well did AI summarize the EU AI ACT Articles?  Using a technique called "LLM-as-a-Judge" another model compared and scored the summaries.  Here's a prompt used by four different "judges", Gemini Helium, gemini-3.5-flash-lite, Ollama qwen3:1.7b, and Ollama gemma4:latest.

```
    prompt = (
        f"Compare AI SUMMARY against HUMAN GROUND TRUTH for EU AI Act Article {article_num}. "
        "Ignore formatting, \\n, and phrasing style; focus on legal meaning, scope, and exceptions.\n\n"
        "Score meaning_score on a fixed integer scale from 1 to 5:\n"
        "- 5: Faithful legal match; preserves all obligations, scope, and exceptions without unsupported claims.\n"
        "- 4: Accurately captures core legal meaning and scope, with only minor nuance or detail omissions.\n"
        "- 3: Captures the general topic, but misses important legal conditions, thresholds, or exceptions.\n"
        "- 2: Materially incomplete or misleading regarding legal scope, obligations, or exceptions.\n"
        "- 1: Fundamentally incorrect legal meaning or contains major unsupported/hallucinated claims.\n\n"
        f"HUMAN GROUND TRUTH:\n{gt_text}\n\n"
        f"AI SUMMARY:\n{ai_text}"
    )
```

### Gemini Helium Scores

Overall Gemini Helium responded with consistent scores.  Here is the judgement for Article 1:

```
"article_number": "1",
"meaning_score": 4,
"scope_and_exceptions_pass": true,
"no_unsupported_claims_pass": true,
"key_nuance_differences": "The AI summary accurately captures the core purpose and framework of Article 1, 
but differs in minor wording by referring only to placing AI systems on the market rather than covering 
their deployment or use, and mentioning market monitoring rather than market surveillance. It also omits
explicit mention of protection against AI harms, while adding accurate Article 1 details not noted in 
the human ground truth, including health protection, transparency rules, governance, enforcement, and 
the reference to Article 1(2)."
```

### Ollama qwen3:1.7b Scores

qwen3:1.7b computed the most consistent scores for small Ollama models.  Here is the Article 1 feedback:

```
"article_number": "1",
"meaning_score": 5,
"scope_and_exceptions_pass": true,
"no_unsupported_claims_pass": true,
"key_nuance_differences": "The AI SUMMARY mentions 'Article 1(2)' which is explicitly referenced in the 
HUMAN GROUND TRUTH, and includes all the key elements of the scope (high-risk and general-purpose models, 
prohibitions, requirements, market monitoring, governance, enforcement, innovation measures) without any 
unsupported claims. The legal meaning and scope are accurately captured, with minor differences in 
phrasing but no material omissions or misleading information."
```

### Meaning of Scores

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

### Next Steps

The next step is to reason about which core functions apply to each Article.




