<img src="images/llm_as_judge.jpg" width=1000 height=250>

# Towards LLM-as-a-Judge for Regulatory Compliance

*This is an open experiment, expect updates.*

## AI Challenge: NIST AI RMF to EU AI Act of 2024 Crosswalk

AI experts at NIST (National Institute of Standards and Technology) wrote a playbook with recommendations for managing risks associated with AI systems.  The [European Union (EU) Artificial Intelligence (AI) Act of 2024](https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng) set forth regulations that organizations deploying AI systems must follow to ensure AI systems are safe, ethical and trustworthy.  Can AI evaluate each Article and determine which policies, procedures, and actions recommended by NIST demonstrate compliance?  

## Crosswalk by Gemini

Since both the NIST AI RMF Playbook (~1500 lines in JSON format) and EU AI Act of 2024 (~89000 words) are public documents, Gemini was given this prompt, "Find core functions in NIST AI RMF that support compliance for each Article in EU AI Act of 2024 and output a regulatory crosswalk with core functions for each article in a table format."  

A few seconds later, Gemini output Table 1 with this disclaimer, *No official NIST-published article-by-article crosswalk for Regulation (EU) 2024/1689 exists as a complete mapping. Mapping NIST AI RMF functions to EU AI Act articles is therefore an interpretive compliance crosswalk rather than a legal proof of conformity.*  

**Table 1 - Partial Crosswalk Output by Gemini**

| EU AI Act Article(s) | Chapter / Topic Summary | Supporting NIST AI RMF Core Function(s) | Mapping Basis & Compliance Evidence |
| :--- | :--- | :--- | :--- |
| Art. 1–3 | Ch. I: Subject matter, scope, definitions | GOVERN, MAP | Scope framing, AI inventory, stakeholder/role context |
| Art. 4 | Ch. I: AI literacy | GOVERN | Workforce policies, training, culture, competency tracking |
| Art. 5 | Ch. II: Prohibited AI practices | GOVERN, MAP | Risk appetite/red lines, intake screening, unacceptable-risk gating |


## Crosswalk by Human-AI Collaboration

<img src="images/crosswalk_1.jpg">


<img src="images/crosswalk_2.jpg">

Upon completion of a detailed regulatory compliance crosswalk, it will be interesting to verify Gemini's interpretation.  Reviewing the data gives insights into strategies for developing a more detailed crosswalk. 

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

Here is a copy of the Core Function, Govern 1.1, from the NIST playbook in JSON format.  As you can see, there is a wealth of information with references for a deeper dive.  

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

### Strategies

There are various strategies, each with benefits and challenges.  Because Human oversight is essential and required by the EU AI ACT, the goal is to select the strategy that fosters human learning while leveraging the speed of AI.  The EU AI Act of 2024 has 113 articles.  Each of these can be supported by actions described in one or more of the 72 core functions.  The length of each Article varies along with the complexity of the rules.  Articles focus on one theme and reference other self-contained Articles as needed.  By parsing each Article into a separate file, AI can focus, step-by-step, on identifying applicable NIST AI RMF guidance.  
   
### Keyword Search

Finding playbook topics in Article content via a keyword search could reduce the number of core functions that AI must evaluate.  This approach yielded many false positives because there was no semantic analysis.

### Brute Force Comparison

A Human regulatory compliance specialist would benefit from comparing Article content to core function fields.  As they repeatedly reviewed both the EU AI Act and the NIST AI RMF, they would gain a deeper understanding and become more and more proficient.  Depending on your budget, you may find a model that could also accomplish this and the knowledge would be stored in the crosswalk.  However, the token cost for using this AI might become too expensive, free AI access may throttle requests, or smaller, locally-run models may grind to a halt.

## Approach:  Foster Human Learning and Leverage AI Speed

Summarizing each Article reduces the token count while keeping the theme.  Compare each summary to the playbook field, `section_about` or a curated keyword list.  Use LLM-as-a-Judge to validate results.

### Step 1:  Validate the AI Article Summaries

Ask a Human regulatory compliance specialist to review a subset of Articles and write a Human Ground Truth (HGT) summary for each.  Prompt AI to summarize each Article.  Use another model to compare and rank how well AI performed against HGT.  This technique is called "LLM-as-a-Judge".  Try different models until AI writes acceptable summaries, then use this model to generate the remaining summaries for Human review.  This approach is designed to speed up delivery while prioritizing human learning.  See details in [LLM-as-a-Judge Part 2](llm_as_a_judge_part_2.md)
