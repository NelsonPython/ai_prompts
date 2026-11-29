<img src="images/span_llm.jpg" width=1000 height=250>

# Towards an AI Spanish Tutor

Ever since living in Barcelona, I have been learning Spanish.  My personal language-learning website includes lists of Spanish phrases roughly organized by [D.E.L.E.](https://cervantes.org/us/los-angeles/en/learning-teaching/certification/dele) levels A1-C2.  While I can practice Spanish by chatting online with Gemini, our conversations are random.  In order to pass my next language exam, I need to focus on the grammar lessons in curated dialogues.

## Step 1 - Tools

At home, I run a collection of Raspberry Pi computers with open-source tools such as NGINX, PHP, and MySQL.  Adding Ollama to the mix has been a learning adventure worth sharing.  

First, I borrowed an example called [Ollama Agentic Tool-Calling Loops](articles/doing_math.md) from the official Ollama API reference guide.  I replaced the example tools with a `find_phrase` function so that this Python script can find Spanish phrases from my curated list. To keep things simple, I created a virtual environment and installed the library that wraps the Ollama HTTP API for running local models from Python.

```
import json
import os
import urllib.error
import urllib.request
from ollama import ChatResponse, Client
```

The following two functions work together to use the API to get phrases from MySQL.  Phrases are organized by level, SII, SIII, SIV, or SV, and lesson numbers 1-31.

```
def get_lesson_phrases(
    url: str,
    level: str,
    lesson: int,
    token: str,
    timeout: int = 10,
) -> dict:
    payload = {
        "getPhrase": "",
        "getLevel": level,
        "getLesson": lesson,
    }
    data = json.dumps(payload).encode("utf-8")
    headers = {
        "Authorization": f"Bearer {token}",
        "Accept": "application/json",
        "Content-Type": "application/json",
    }

    req = urllib.request.Request(url, data=data, headers=headers, method="POST")
    with urllib.request.urlopen(req, timeout=timeout) as response:
        body = response.read().decode("utf-8")
        return json.loads(body)


def find_phrases(level: str, lesson: int) -> str:
    """Fetch the official class Spanish phrases from the database for a given level (SII, SIII, SIV, SV) and lesson number (1-31)."""
    api_url = "http://192.168.1.x/idiomas/spanish_api.php"
    api_token = os.environ.get("API_TOKEN", "").strip()

    if not api_token:
        raise RuntimeError("Missing API_TOKEN environment variable.")

    level = str(level).strip().upper()
    lesson = int(lesson)

    if level in ["SII", "SIII", "SIV", "SV"] and 0 < lesson < 32:
        try:
            data = get_lesson_phrases(api_url, level, lesson, api_token)
            return json.dumps(data, ensure_ascii=False)
        except urllib.error.HTTPError as err:
            return f"HTTP Error: {err.code}"
    return f"[NONE] {level}{lesson}"
```

Next, I told Ollama where to find tools or available functions.

```
available_functions = {
    "find_phrases": find_phrases,
}
```

Ollama uses port 11434 by default.

```
client = Client(host="http://192.168.1.x:11434")
```
Ollama prefers structured messages with roles and content.  I told the "system" role to be a Spanish class assistant that can use a tool to find phrases when asked for specific levels and lesson numbers.  I told the "user" to request Spanish phrases from Spanish II lesson 1, then organize them into dialogue groups and explain key grammar points.

```
messages = [
    {
        "role": "system",
        "content": (
            "You are a Spanish class assistant.  Use find_phrases tool when asked for specific level and lesson."
        ),
    },
    {
        "role": "user",
        "content": 'Find spanish phrases from level "SII" and lesson "1" and organize them into dialogue groups while explaining key grammar points.',
    },
]
```

I used a thinking model called `qwen3:1.7b` and set the parameter `think` to true.  Then, I printed its thought processes and final output.

```
while True:
    response: ChatResponse = client.chat(
        model="qwen3:1.7b",
        messages=messages,
        tools=[find_phrases],
        think=True,
    )
    messages.append(response.message)

    if response.message.thinking:
        print("Thinking:", response.message.thinking)

    if response.message.tool_calls:
        for tc in response.message.tool_calls:
            fn_name = tc.function.name
            if fn_name in available_functions:
                args = tc.function.arguments or {}
                print(f"Calling {fn_name} with arguments {args}")
                result = available_functions[fn_name](**args)
                print(f"Result: {result}")
                messages.append({
                    "role": "tool",
                    "tool_name": fn_name,
                    "content": result,
                })
    else:
        print("Content:", response.message.content)
        break
```

## Step 2:  Results

**Thinking:** Okay, the user wants Spanish phrases from level SII, lesson 1, organized into dialogue groups with grammar explanations. Let me check the tools available. There's a function called find_phrases that takes level and lesson as parameters. I need to call that function with level "SII" and lesson 1. Once I get the phrases, I should group them into dialogues and explain the grammar points. Wait, the function's description says it fetches the phrases, so maybe the user expects me to process those phrases after retrieving them. But according to the tool's instructions, I should only call the function and not do the processing. So my role is to make the correct function call. The user's request is specific, so I'll structure the tool call with the given level and lesson numbers.

Calling find_phrases with arguments {'level': 'SII', 'lesson': 1}
Result: {"mode": "lesson", "count": 57, "results": [{"phrase": "Bueños dias.", "lesson": 1, "level": "SII"}, {"phrase": "¿Cómo está usted?", "lesson": 1, "level": "SII"} *showing a partial list for demonstration purposes*

**Thinking:** Okay, let's see. The user asked for Spanish phrases from level SII, lesson 1, organized into dialogue groups with grammar explanations. I called the find_phrases function with the correct parameters. The response came back with 57 phrases. Now, I need to organize these into dialogue groups.

First, I'll look for phrases that are commonly used in conversations. The first few phrases like "Buenos días" and "¿Cómo está usted?" are typical greetings. Then there's "Muy bien gracias" which is a common response. Next, "¿Ha hablado mucho inglés?" seems to be a question about English. 

I notice that the phrases are spread out, so I'll group them by conversation flow. For example, greetings and responses, asking about plans, directions, and time. Each group will have a few phrases, maybe 2-3 per group. 

I need to make sure each group has a clear purpose. The first group could be greetings and responses. The second group might be about plans and directions. The third could be about time and schedules. Each group should have the phrases, maybe with a brief explanation of the grammar points. 

Wait, the user wanted grammar explanations. So for each phrase, I should note the key grammar points. For example, "¿Cómo está usted?" uses the third person singular of "estar" in a question. "Muy bien gracias" uses the present tense. "¿Ha hablado mucho inglés?" uses the past tense of "hablar". 

I'll go through each phrase, categorize them, and explain the grammar. Make sure the groups are logical and the explanations are clear. Check for any duplicates or errors in the response. Alright, time to structure the answer with the groups and explanations.

Content: Here are the Spanish phrases from level SII, lesson 1 organized into dialogue groups with grammar explanations:

---

### **Group 1: Greetings and Responses**  
1. **Buenos días**  
   - Grammar: *Buenos días* (good days) is a common greeting.  
   - Explanation: Uses the informal form of "buenos" (good) with the preposition "días" (days).  

2. **¿Cómo está usted?**  
   - Grammar: *Estar* (to be) in the third person singular.  
   - Explanation: The question uses the present tense of "estar" to inquire about someone's condition.  

3. **Muy bien gracias**  
   - Grammar: *Gracias* (thanks) in the present tense.  
   - Explanation: The phrase is a standard response to "¿Cómo está usted?" with a positive tone.  
---

**Note:** The phrases are grouped based on natural conversation flow, with grammar explanations highlighting key verb tenses, prepositions, and expressions.

## Step 3 - Verification

AI always sounds deceptively confident.  In this exercise, double-checking the response reinforces my language skills.  In number 1, it is true that *Buenos días* is a common greeting with buenos meaning "good" and días meaning "day".  However, the explanation is a bit misleading.  "Buenos" is not an informal form. Spanish adjectives do not change for formality (unlike pronouns such as tú versus usted). Buenos is simply the masculine plural form of the adjective bueno ("good") that agrees in gender and number with días.  "Días" is not a preposition. It is a masculine plural noun meaning "days" (singular: el día).  "Buenos días" ("Good morning") is neutral and polite.  It maybe used in both formal and informal settings. It comes from shortening the full wish "Que tenga usted buenos días" or "Que tengas buenos días" ("May you have good days").

The second grammar explanation is accurate, está is the third person singular of *estar*.

There is a minor problem with the grammar analysis of the third phrase, *gracias* is not a verb and therefore, has no tense.

## Next Steps

Given frequent grammar hallucinations, is there a way to automate verification?

1.  Compare results from different models.  [The OpenEuroLLM-Spanish](https://ollama.com/jobautomation/OpenEuroLLM-Spanish) is 8.1 GB with 8 GB RAM minimum recommended.




