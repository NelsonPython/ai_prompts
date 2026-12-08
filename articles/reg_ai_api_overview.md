<img src="images/reg_ai.jpg" width=1000 height=250>

# Ground Truth and Regulations

Regulations.ai offers live access to laws governing AI.  *[Connect your AI assistant to AI regulation data](https://regulations.ai/mcp)* explains how to use the Regulations.ai MCP server.  Here is an example finding and verifying California AB 1979 - Health Care Services:  Artificial Intelligence.

## Search Regulations

Use `search_regulations("AB 1979", "California")` to get results in JSON format.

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

Validate results by checking against another reputable source, for example, [Bill Text: CA AB1979 | 2025-2026 | Regular Session | Chaptered](https://legiscan.com/CA/text/AB1979/id/3461144)

```
    ground_truth = {
        "jurisdiction": "California",
        "titleEnglish": (
            "AB-1979 Health care services: artificial intelligence."
        ),
        "snippet": ("This bill would require a health facility, clinic, physician’s office, or office of a
group practice to take reasonable steps to ensure that a licensed health care professional, acting within
their scope of practice, retains the ability to exercise independent professional judgment in their care of
a patient whenever that care is informed by the output of a clinical decision support system, as defined.
The bill would prohibit a health facility, clinic, physician’s office, or office of a group practice from
using or deploying a tool, system, or device that includes artificial intelligence to independently perform
any clinical function that is required by law to be performed by a person with a professional license.")
    }
```

Perform a keyword search and semantic search via FastMCP using small Ollama models to determine whether these two versions are the same. 

```
Validating jurisdiction with a keyword search:
[JURISDICTION] California, United States

Validating title with a keyword search followed with a semantic search if no keywords are found.

                               ╭──────────────────────────────────────────────────────────────────────────────╮                                
                               │                                                                              │                                
                               │                                                                              │                                
                               │                         ▄▀▀ ▄▀█ █▀▀ ▀█▀ █▀▄▀█ █▀▀ █▀█                        │                                
                               │                         █▀  █▀█ ▄▄█  █  █ ▀ █ █▄▄ █▀▀                        │                                
                               │                                                                              │                                
                               │                                                                              │                                
                               │                                                                              │                                
                               │                                FastMCP 4.1.6                                 │                                
                               │                            https://gofastmcp.com                             │                                
                               │                                                                              │                                
                               │                 🖥  Server:      Job Processing Server, 4.1.6                 │                                
                               │                 🚀 Deploy free: https://horizon.prefect.io                   │                                
                               │                                                                              │                                
                               ╰──────────────────────────────────────────────────────────────────────────────╯                                

[11/08/26 17:14:30] INFO Starting MCP server 'Job Processing Server'

-> Running keyword search...
[TITLE] California AB 1979 — Health Care Services: Artificial Intelligence

-> Running semantic search...
True
The input text 'AB-1979 Health care services: artificial intelligence' is essentially the same as the official name 'California AB 1979 — Health Care Services: Artificial Intelligence'. The only difference is the abbreviation 'AB' at the beginning, which is a common practice in legislation numbering systems. The rest of the text is identical, including the name of the legislation and the description of the subject matter. Therefore, these two texts refer to the same legislation.
[TITLE] California AB 1979 — Health Care Services: Artificial Intelligence
```

---

**Sources for Human review**

Last Updated:  October 9, 2026

Regulations.ai Analysis:  https://regulations.ai/regulations/RAI-US-CA-AB19790-2026

Official California sources:

- https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202520260AB1979

- https://www.gov.ca.gov/2026/09/30/californias-nation-leading-ai-framework-just-got-stronger-governor-newsom-signs-more-first-in-the-nation-worker-protections-and-more/

