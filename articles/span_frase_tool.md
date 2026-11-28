# Interpreting Spanish Phrases

Ever since living in Barcelona, I have been learning Spanish.  My personal language-learning website includes lists of Spanish phrases roughly organized by [D.E.L.E.](https://cervantes.org/us/los-angeles/en/learning-teaching/certification/dele) levels A1-C2.  While I can practice Spanish by chatting online with Gemini, our conversations are random.  In order to pass my next language exam, I need to focus on the grammar lessons in the dialogues in my database.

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

The following two functions use an API written in PHP to get phrases from MySQL.  Phrases are organized by level, SII, SIII, SIV, or SV, and lesson numbers 1-31.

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

```
available_functions = {
    "find_phrases": find_phrases,
}

client = Client(host="http://192.168.1.x:11434")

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


