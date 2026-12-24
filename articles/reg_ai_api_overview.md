<img src="images/reg_ai.jpg" width=1000 height=250>

# AI Agent Seeking the Ground Truth

The ability of AI to summarize legal documents appears to offer time-saving research options for legal professionals.  However, an attorney must use AI responsibly.  In the landmark case, Mata v. Avianca (2023), AI hallucinations were found in a legal motion submitted by the plaintiff's attorney and the American Bar Association issued a formal ethics opinion along with dismissing the case and fining the attorney.[1]  Since then, the growing number of hallucinated citations has prompted California legislators to pass [SB-574](https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202520260SB574).  Beginning January 2027, an attorney may not delegate the practice of law to generative artificial intelligence.  Among a list of SB-574 requirements, an attorney must verify the accuracy of generative AI outputs and correct any hallucinations.  

How can attorney verify the accuracy of AI outputs?  Obviously, they can review citations.  Note, that in Meni-Siliga v. A's Contractor, Inc. (also State Farm General Insurance Company), an attorney for State Farm mistakenly assumed that Irys was plugged into Westlaw and that citations were being checked.[2]

# Towards Checking Citations

As AI Agents become more capable, it may be possible for an AI Agent to check citations against a ground truth.  *The following example is for discussion purposes only and I do not recommend that any attorney copy this AI Agent for any reason.*

When attempting to generate a list of AI regulations for health care services, the AI Agent found a website called Regulations.ai that tracks AI regulations.  Regulations.ai offers live access to laws governing AI through a Model Context Protocol (MCP) server.  *[Connect your AI assistant to AI regulation data](https://regulations.ai/mcp)* explains how to use the Regulations.ai MCP server.  

This is an example of finding *California AB 1979 - Health Care Services:  Artificial Intelligence* and using ground-truth validation to ensure the right legislation was found.

## Search Regulations

Using `search_regulations("AB 1979", "California")` obtain a response from Regulations.ai in JSON format.  The response includes the title and official sources along with other metadata.

```
{
  "total": 1,
  "returned": 1,
  "results": [
    {
      "id": "RAI-US-CA-AB19790-2026",
      "url": "https://regulations.ai/regulations/RAI-US-CA-AB19790-2026",
      "title": "California AB 1979 — Health Care Services: Artificial Intelligence",
      "titleSimplified": "California Health Care AI Law",
      "titleEnglish": "California AB 1979 — Health Care Services: Artificial Intelligence",
      "jurisdiction": "California, United States",
      "country": "United States",
      "stateRegion": "California",
      "status": "Awaiting Entry",
      "type": "Act",
      "topics": [
        "governance_oversight",
        "transparency_disclosure",
        "fundamental_rights"
      ],
      "lastUpdated": "2026-10-09T09:22:47.205Z",
      "officialSources": [
        "https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202520260AB1979",
        "https://www.gov.ca.gov/2026/09/30/californias-nation-leading-ai-framework-just-got-stronger-governor-newsom-signs-more-first-in-the-nation-worker-protections-and-more/"
      ],
      "contentChangedAt": "2026-10-09T09:11:07.255Z",
      "snippet": "California AB 1979 adds AI-specific limits for health care settings and expands
CMIA privacy protections to certain health care chatbots. It preserves licensed professional judgment 
in clinical care, restricts AI from performing licensed clinical functions, and brings covered chatbot
businesses under provider-like…",
      "fullAnalysisAt": "https://regulations.ai/regulations/RAI-US-CA-AB19790-2026"
    }
  ],
  "note": "Free tier: facts and a snippet. The full analysis, sources and timeline are on the page — open the url and cite it."
}
```

## Validate Findings

Validate results by checking against a reputable source, for example, [Bill Text: CA AB1979 | 2025-2026 | Regular Session | Chaptered](https://legiscan.com/CA/text/AB1979/id/3461144).  Notice that the title is different.  In this example, I provide the jurisdiction, title, and a summary in JSON format, then ask AI to evaluate whether the titles of these two versions indicate that they are essentially the same law.  This is the first step towards validating that the citation from Regulations.ai matches the "ground truth", a copy of the law published at Legiscan.  

```
# Ground truth regulatory snapshot for AB 1979 (CMIA Health Chatbot Amendments)
ground_truth = {
    "jurisdiction": "California",
    "titleEnglish": (
        "AB-1979 Health care services: artificial intelligence."
    ),
    "snippet": ("This bill would require a health facility, clinic, physician’s office,
or office of a group practice to take reasonable steps to ensure that a licensed health
care professional, acting within their scope of practice, retains the ability to exercise
independent professional judgment in their care of a patient whenever that care is informed
by the output of a clinical decision support system, as defined. The bill would prohibit
a health facility, clinic, physician’s office, or office of a group practice from using or
deploying a tool, system, or device that includes artificial intelligence to independently
perform any clinical function that is required by law to be performed by a person with a
professional license.")
}

```

First, I instructed AI to perform a traditional keyword search, then an AI semantic search using a small local model and FastMCP.  Before reading SB-574, I considered this to be private because the model runs on my hardware.  However, whenever I send information through FastMCP to gather data from Registration.ai, it is no longer private. The question of privacy is also addressed by the EU AI Act of 2024.   In this example, there is no client data being sent, but more research is required to accurately navigate privacy regulations.

### Validation Succeeded

```
1. Validating jurisdiction with a keyword search:
[JURISDICTION] California, United States

2. Validating title with a keyword search followed with a semantic search if no keywords are found.

                               ╭──────────────────────────────────────────────────────────────────────────────╮                                
                               │                                                                              │                                
                               │                         ▄▀▀ ▄▀█ █▀▀ ▀█▀ █▀▄▀█ █▀▀ █▀█                        │                                
                               │                         █▀  █▀█ ▄▄█  █  █ ▀ █ █▄▄ █▀▀                        │                                
                               │                                FastMCP 4.1.6                                 │                                
                               │                            https://gofastmcp.com                             │                                
                               │                                                                              │                                
                               │                 🖥  Server:      Job Processing Server, 4.1.6                 │                                
                               │                 🚀 Deploy free: https://horizon.prefect.io                   │                                
                               │                                                                              │                                
                               ╰──────────────────────────────────────────────────────────────────────────────╯                                

[11/08/26 17:14:30] Starting MCP server 'Job Processing Server'

-> Running keyword search...
[TITLE] California AB 1979 — Health Care Services: Artificial Intelligence

-> Running semantic search...
True
Ground truth: "AB-1979 Health care services: artificial intelligence"
is essentially the same as
the input text: "California AB 1979 — Health Care Services: Artificial Intelligence".

The only difference is the abbreviation 'AB' at the beginning, which is a common practice in
legislation numbering systems. The rest of the text is identical, including the name of the
legislation and the description of the subject matter. Therefore, these two texts refer to
the same legislation.

[TITLE] California AB 1979 — Health Care Services: Artificial Intelligence
```

Based on the keyword and semantic analysis above, the AI Agent determined that both versions were the same.  

### Validation Failed

While the original checks passed, after the Regulations.ai API no longer responded with the English title and only provided a simplified title, AI could not match them.

```
Ground truth:  AB-1979 Health care services: artificial intelligence.
Input text:  California Health Care AI Law
-> Running keyword search...
-> Running semantic search...
False
The input text 'AB-1979 Health care services: artificial intelligence' does not match the official name 'California Health Care AI Law'.
The input text is a general statement about artificial intelligence in healthcare services, while the official name is a specific
piece of legislation. They are not the same thing.
```

## Conclusion

Validating citations is a complex task involving not only advanced technology, but also a clear understanding of new laws.  An interesting challenge is developing solutions that can be validated even when technologies or laws change.  

--- 

**References**

[1] Wikipedia Article, Mata v. Avianca, Inc., https://en.wikipedia.org/wiki/Mata_v._Avianca,_Inc. (December 2026)
[2] *State Farm defense lawyers admit AI generated fake cases in LA lawsuit*, Levi Sumagaysay, August 18, 2026 at https://calmatters.org/economy/2026/08/state-farm-lawsuit-ai-hallucinations/ (December 2026)
