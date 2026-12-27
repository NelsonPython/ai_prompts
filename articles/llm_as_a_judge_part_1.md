<img src="images/llm_as_judge.jpg" width=1000 height=250>

# Towards LLM-as-a-Judge for Regulatory Compliance

*This is an open experiment, expect updates.*

## AI Challenge: NIST AI RMF to EU AI Act of 2024 Crosswalk

AI experts at NIST (National Institute of Standards and Technology) wrote a playbook with recommendations for managing risks associated with AI systems.  The [European Union (EU) Artificial Intelligence (AI) Act of 2024](https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng) set forth regulations that organizations deploying AI systems must follow to ensure AI systems are safe, ethical and trustworthy.  Can AI evaluate each Article and determine how policies, procedures, and actions recommended by NIST can demonstrate compliance with the law?  Regulatory compliance specialists store this type of mapping in a crosswalk.  

## Crosswalk by Gemini

Since both NIST AI RMF and EU AI Act of 2024 are public documents, an AI prompt could be very simple, "Find core functions in NIST AI RMF that support compliance for each Article in EU AI Act of 2024 and output a regulatory crosswalk with core functions for each article in a table format."  A few seconds later, Gemini outputs Table 1 with this disclaimer, *No official NIST-published article-by-article crosswalk for Regulation (EU) 2024/1689 exists as a complete mapping. Mapping NIST AI RMF functions to EU AI Act articles is therefore an interpretive compliance crosswalk rather than a legal proof of conformity.*  Impressive speed, given that the EU AI Act has about 89,000 words and the NIST AI RMF playbook in JSON format has almost 1500 lines.     

**Table 1**

| EU AI Act Article(s) | Chapter / Topic Summary | Supporting NIST AI RMF Core Function(s) | Mapping Basis & Compliance Evidence |
| :--- | :--- | :--- | :--- |
| Art. 1–3 | Ch. I: Subject matter, scope, definitions | GOVERN, MAP | Scope framing, AI inventory, stakeholder/role context |
| Art. 4 | Ch. I: AI literacy | GOVERN | Workforce policies, training, culture, competency tracking |
| Art. 5 | Ch. II: Prohibited AI practices | GOVERN, MAP | Risk appetite/red lines, intake screening, unacceptable-risk gating |
| Art. 6–7 | Ch. III Sec. 1: High-risk classification & Annex III updates | MAP, GOVERN | Intended purpose, context/impact mapping, classification sign-off |
| Art. 8 | Ch. III Sec. 2: Compliance with high-risk requirements | GOVERN, MANAGE | Control ownership, lifecycle accountability, sign-off records |
| Art. 9 | Ch. III Sec. 2: Risk management system | GOVERN, MAP, MEASURE, MANAGE | End-to-end risk policy, identification, evaluation, treatment |
| Art. 10 | Ch. III Sec. 2: Data and data governance | MAP, MEASURE, GOVERN | Dataset lineage, bias/representativeness metrics, data policies |
| Art. 11 | Ch. III Sec. 2: Technical documentation | MAP, MEASURE, GOVERN | System specs, design context, validation artifacts |
| Art. 12 | Ch. III Sec. 2: Record-keeping | MEASURE, MANAGE, GOVERN | Telemetry, audit logs, traceability retention |
| Art. 13 | Ch. III Sec. 2: Transparency & deployer information | GOVERN, MAP, MEASURE | Disclosures, limitations, interpretability reporting |
| Art. 14 | Ch. III Sec. 2: Human oversight | GOVERN, MANAGE, MAP | Escalation authority, override controls, human-AI teaming |
| Art. 15 | Ch. III Sec. 2: Accuracy, robustness & cybersecurity | MEASURE, MANAGE, GOVERN | Benchmarks, adversarial/red-team testing, resilience controls |
| Art. 16–21 | Ch. III Sec. 3: Provider obligations, QMS, logs, corrective actions, authorities | GOVERN, MANAGE, MEASURE | Management system, recall/remediation playbooks, audit trails |
| Art. 22–25 | Ch. III Sec. 3: Authorised reps, importers, distributors, value chain | GOVERN, MAP, MANAGE | Third-party/supply-chain risk, contractual accountability |
| Art. 26 | Ch. III Sec. 3: Deployer obligations | GOVERN, MAP, MEASURE, MANAGE | Operational oversight, input monitoring, log retention |
| Art. 27 | Ch. III Sec. 3: Fundamental rights impact assessment (FRIA) | MAP, GOVERN, MEASURE | Affected-group impact mapping, equity metrics, sign-off |
| Art. 28–39 | Ch. III Sec. 4: Notifying authorities & notified bodies | N/A (Institutional/Procedural) | Statutory accreditation/conformity infrastructure; outside RMF scope |
| Art. 40–42 | Ch. III Sec. 5: Standards, common specs, presumption of conformity | MEASURE, GOVERN | Alignment to external test suites and documented standards |
| Art. 43–49 | Ch. III Sec. 5: Conformity assessment, certificates, DoC, CE marking, registration | MEASURE, GOVERN (filing: N/A) | Pre-release verification feeds filings; legal registration/CE marking are statutory |
| Art. 50 | Ch. IV: Transparency obligations for certain AI systems | GOVERN, MAP, MEASURE | Disclosure policies, provenance/watermarking checks, UX review |
| Art. 51–56 | Ch. V: GPAI models, systemic risk, obligations, codes of practice | MAP, MEASURE, MANAGE, GOVERN | Capability/compute scoping, evals, mitigations, AI 600-1 alignment |
| Art. 57–63 | Ch. VI: Sandboxes, testing in real-world conditions, SME measures | MAP, MEASURE, MANAGE | Controlled test environments, informed consent/risk gates, monitoring |
| Art. 64–70 | Ch. VII: AI Office, Board, advisory forum, scientific panel, authorities | N/A (Institutional/Procedural) | Union/Member State governance bodies; no internal RMF equivalent |
| Art. 71 | Ch. VIII: EU database for high-risk AI systems | GOVERN (registry: N/A) | Internal AI inventory supports external filing; portal is statutory |
| Art. 72–73 | Ch. IX Sec. 1–2: Post-market monitoring & serious incident reporting | MEASURE, MANAGE | Drift/telemetry tracking, incident response, escalation workflows |
| Art. 74–94 | Ch. IX Sec. 3–5: Market surveillance, safeguards, testing support, GPAI powers | MANAGE, MEASURE (powers: N/A) | Internal audit readiness & evidence retrieval; enforcement is external |
| Art. 95–96 | Ch. X: Codes of conduct & guidelines | GOVERN | Voluntary policy adoption and industry alignment |
| Art. 97–98 | Ch. XI: Delegation of power & committee procedure | N/A (Institutional/Procedural) | Legislative mechanics; outside RMF scope |
| Art. 99–101 | Ch. XII: Penalties & fines (systems, EU bodies, GPAI) | GOVERN, MANAGE (fines: N/A) | Financial/legal risk tolerance & remediation; statutory penalties are legal |
| Art. 102–113 | Ch. XIII: Amendments, entry into force, transitional provisions | GOVERN (dates: N/A) | Regulatory change management; statutory timelines are legal |

### EU AI Act Article 1

Here's a copy of EU AI Act of 2024 Chapter I, Article 1.

```
Article 1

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

## NIST AI RMF Playbook

*As directed by the National Artificial Intelligence Initiative Act of 2020 (P.L. 116-283), the goal of the AI RMF is to offer a resource to the organizations designing, developing, deploying, or using AI systems to help manage the many risks of AI and promote trustworthy and responsible development and use of AI systems.*  [Executive Summary](https://airc.nist.gov/airmf-resources/airmf/0-ai-rmf-1-0/)

Here is a copy of the Core Function, Govern 1.1, from the NIST playbook in JSON format.  
```json
[
    {
        "type":"Govern",
        "title":"GOVERN 1.1",
        "category":"GOVERN-1",
        "description":"Legal and regulatory requirements involving AI are understood, managed, and documented.",
        "section_about":"AI systems may be subject to specific applicable legal and regulatory requirements. Some legal requirements can mandate (e.g., nondiscrimination, data privacy and security controls) documentation, disclosure, and increased AI system transparency. These requirements are complex and may not be applicable or differ across applications and contexts. \n \nFor example, AI system testing processes for bias measurement, such as disparate impact, are not applied uniformly within the legal context. Disparate impact is broadly defined as a facially neutral policy or practice that disproportionately harms a group based on a protected trait. Notably, some modeling algorithms or debiasing techniques that rely on demographic information, could also come into tension with legal prohibitions on disparate treatment (i.e., intentional discrimination).\n\nAdditionally, some intended users of AI systems may not have consistent or reliable access to fundamental internet technologies (a phenomenon widely described as the \u201cdigital divide\u201d) or may experience difficulties interacting with AI systems due to disabilities or impairments. Such factors may mean different communities experience bias or other negative impacts when trying to access AI systems. Failure to address such design issues may pose legal risks, for example in employment related activities affecting persons with disabilities.",
        "section_actions":"* Maintain awareness of the applicable legal and regulatory considerations and requirements specific to industry, sector, and business purpose, as well as the application context of the deployed AI system.\n* Align risk management efforts with applicable legal standards.\n* Maintain policies for training (and re-training) organizational staff about necessary legal or regulatory considerations that may impact AI-related design, development and deployment activities.",
        "section_doc":"### Organizations can document the following\n- To what extent has the entity defined and documented the regulatory environment\u2014including minimum requirements in laws and regulations?\n- Has the system been reviewed for its compliance to applicable laws, regulations, standards, and guidance? \n- To what extent has the entity defined and documented the regulatory environment\u2014including applicable requirements in laws and regulations? \n- Has the system been reviewed for its compliance to relevant applicable laws, regulations, standards, and guidance? \n\n### AI Transparency Resources\n\nGAO-21-519SP: AI Accountability Framework for Federal Agencies & Other Entities. [URL](https:\/\/www.gao.gov\/products\/gao-21-519sp)",
        "section_ref":"Andrew Smith, \"Using Artificial Intelligence and Algorithms,\" FTC Business Blog (2020). [URL](https:\/\/www.ftc.gov\/business-guidance\/blog\/2020\/04\/using-artificial-intelligence-and-algorithms)\n \nRebecca Kelly Slaughter, \"Algorithms and Economic Justice,\" ISP Digital Future Whitepaper & YJoLT Special Publication (2021). [URL](https:\/\/law.yale.edu\/sites\/default\/files\/area\/center\/isp\/documents\/algorithms_and_economic_justice_master_final.pdf)\n \nPatrick Hall, Benjamin Cox, Steven Dickerson, Arjun Ravi Kannan, Raghu Kulkarni, and Nicholas Schmidt, \"A United States fair lending perspective on machine learning,\" Frontiers in Artificial Intelligence 4 (2021). [URL](https:\/\/www.frontiersin.org\/articles\/10.3389\/frai.2021.695301\/full)\n\nAI Hiring Tools and the Law, Partnership on Employment & Accessible Technology (PEAT, peatworks.org). [URL](https:\/\/www.peatworks.org\/ai-disability-inclusion-toolkit\/ai-hiring-tools-and-the-law\/)",
        "AI Actors":[
            "Governance and Oversight"
        ],
        "Topic":[
            "Legal and Regulatory",
            "Governance",
            "AI Actor Training"
        ]
    },
```

## Strategies

There are various strategies, each with benefits and challenges.  The goal is to select the strategy that fosters human learning while leveraging the speed of AI.  The EU AI Act of 2024 has 113 articles.  Each of these may be supported by actions described in one or more of the 72 core functions.  In theory, AI could read the entire EU AI Act of 2024 then compare each Article to each core function and output a crosswalk.  Depending on your budget, this may be possible or AI may get confused and hallucinate.  

The length of each Article varies along with the complexity of the rules.  Articles focus on one theme and reference other self-contained Articles as needed.  By parsing each Article into a separate file, an AI Agent can focus, step-by-step, on identifying applicable NIST AI RMF guidance.  
   
### Keyword Search

Finding playbook topics in Article content via a keyword search could reduce the number of core functions that AI must evaluate.  This approach yielded many false positives because there was no semantic analysis of the Article.

### Brute Force Comparison

A Human regulatory compliance specialist would benefit from comparing Article content to core function fields.  As they repeatedly reviewed both the EU AI Act and the NIST AI RMF, they would gain a deeper understanding and become more and more proficient.  Depending on your budget, AI could also accomplish this and the knowledge would be stored in the crosswalk, however, the token cost for using AI might become too expensive, free AI access may throttle requests, or smaller models may grind to a halt.

## Approach:  Foster Human Learning and Leverage AI Speed

Summarizing each Article reduces the token count while keeping the theme.  Compare each summary to the playbook field, `section_about` or a curated list of keywords.  Use LLM-as-a-Judge to validate results in the crosswalk.

### Step 1:  Validate the AI Article Summary

Ask a Human regulatory compliance specialist to review a subset of Articles and write a Human Ground Truth (HGT) summary for each.  Prompt AI to summarize each Article.  Use another model to compare and rank how well AI performed against HGT.  This technique is called "LLM-as-a-Judge".  Try different models until AI writes acceptable summaries, then use this model to generate the remaining summaries for Human review.  This approach is designed to speed up delivery while prioritizing human learning.

### Step 2:  Validate Selection of Core Functions

Repeat this process, asking a Human to review the Article and select applicable core functions.  Record this as Human Ground Truth.  Prompt AI to select core functions.  Use another AI to compare the AI selections to HGT.  Once the scores are acceptable, use the model to generate the crosswalk for human review.

## Step 3:  Maintenance

As laws change and guidance grows, leverage AI coding skills to update the LLM-as-a-Judge scripts and continue to validate in support of maintaining compliance.

[LLM-as-a-Judge Part 2](llm_as_a_judge_part_2.md)
