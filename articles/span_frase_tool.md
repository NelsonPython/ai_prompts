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
Ollama uses port 11434 by default so I set the Ollama client to the host address.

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

I used a thinking model called `qwen3:1.7b` and set the parameter `think` to true.  Then, I gave Ollama the message and recorded its thought processes and final output.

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

## Result

```
$ API_TOKEN="c634d27aaafb55c7afa5885d13c80a1cd8f8309c3de1daed623f33f83cadd30f" python3 spanollama.py
Thinking: Okay, the user wants Spanish phrases from level SII, lesson 1, organized into dialogue groups with grammar explanations. Let me check the tools available. There's a function called find_phrases that takes level and lesson as parameters. I need to call that function with level "SII" and lesson 1. Once I get the phrases, I should group them into dialogues and explain the grammar points. Wait, the function's description says it fetches the phrases, so maybe the user expects me to process those phrases after retrieving them. But according to the tool's instructions, I should only call the function and not do the processing. So my role is to make the correct function call. The user's request is specific, so I'll structure the tool call with the given level and lesson numbers.

Calling find_phrases with arguments {'level': 'SII', 'lesson': 1}
Result: {"mode": "lesson", "count": 57, "results": [{"phrase": "Bueños dias.", "lesson": 1, "level": "SII"}, {"phrase": "¿Cómo está usted?", "lesson": 1, "level": "SII"}, {"phrase": "Bien Señor ?y used?", "lesson": 1, "level": "SII"}, {"phrase": "Muy bien gracias.", "lesson": 1, "level": "SII"}, {"phrase": "Digame ¿usted está en Beijing ¿verdad?", "lesson": 1, "level": "SII"}, {"phrase": "Sí, he estado aquí dos semanas.", "lesson": 1, "level": "SII"}, {"phrase": "¿Ha hablado mucho inglés?", "lesson": 1, "level": "SII"}, {"phrase": "Entonces puedes ayudarme con mi inglés.", "lesson": 1, "level": "SII"}, {"phrase": "Sí, como no con mucho gusto, Señor.", "lesson": 1, "level": "SII"}, {"phrase": "Voy al cine.", "lesson": 1, "level": "SII"}, {"phrase": "¿Qué película va a ver?", "lesson": 1, "level": "SII"}, {"phrase": "Hay una película mexicana.", "lesson": 1, "level": "SII"}, {"phrase": "Voy a verla.", "lesson": 1, "level": "SII"}, {"phrase": "Voy a verla para aprender más español.", "lesson": 1, "level": "SII"}, {"phrase": "¿Cómo se llama?", "lesson": 1, "level": "SII"}, {"phrase": "No puedo decirle porque no me acuerdo.", "lesson": 1, "level": "SII"}, {"phrase": "Pero alguien me ha dicho que la película es muy buena.", "lesson": 1, "level": "SII"}, {"phrase": "Alguien me ha dicho que la pelicula es muy buena.", "lesson": 1, "level": "SII"}, {"phrase": "Me gusta el cine, pero prefiero el teatro.", "lesson": 1, "level": "SII"}, {"phrase": "El teatro también es muy bueno.", "lesson": 1, "level": "SII"}, {"phrase": "En el cine y en el teatro la gente habla demasiado rápido.", "lesson": 1, "level": "SII"}, {"phrase": "La gente habla demasiado rápido.", "lesson": 1, "level": "SII"}, {"phrase": "Puedo ayudarle con su español y puede ayudarme con me inglés.", "lesson": 1, "level": "SII"}, {"phrase": "Sí, por supuesto.", "lesson": 1, "level": "SII"}, {"phrase": "Sí, ¿Cómo no?", "lesson": 1, "level": "SII"}, {"phrase": "De acuerdo", "lesson": 1, "level": "SII"}, {"phrase": "¿Dónde queda?", "lesson": 1, "level": "SII"}, {"phrase": "¿Puede decirme dónde queda?", "lesson": 1, "level": "SII"}, {"phrase": "¿Queda cerca o lejos?", "lesson": 1, "level": "SII"}, {"phrase": "Lejos de aquí.", "lesson": 1, "level": "SII"}, {"phrase": "Pero puede ir en Metro. No queda lejos en Metro.", "lesson": 1, "level": "SII"}, {"phrase": "¿Va ahora?", "lesson": 1, "level": "SII"}, {"phrase": "Sí, ¿quiere ir conmigo?", "lesson": 1, "level": "SII"}, {"phrase": "No puede tengo que trabajar.", "lesson": 1, "level": "SII"}, {"phrase": "¿Dónde trabaja? ¿Queda lejos?", "lesson": 1, "level": "SII"}, {"phrase": "Voy en Metro. En el Metro, hay demasiado gente.", "lesson": 1, "level": "SII"}, {"phrase": "Prefiero ir a pie. ¿En cual calle queda el cine?", "lesson": 1, "level": "SII"}, {"phrase": "El cine queda en la calle california.", "lesson": 1, "level": "SII"}, {"phrase": "¿Cuánto tiempo para llegar?", "lesson": 1, "level": "SII"}, {"phrase": "Media hora para llegar en Metro.", "lesson": 1, "level": "SII"}, {"phrase": "Entonces tengo que irme ahora y yo tengo que trabajar.", "lesson": 1, "level": "SII"}, {"phrase": "Trabaja mucho. Es verdad.", "lesson": 1, "level": "SII"}, {"phrase": "¿Qué tal? ¿Cómo estás? ¿A dónde vas?", "lesson": 1, "level": "SII"}, {"phrase": "Voy al cine. ¿Quires ir conmigo?", "lesson": 1, "level": "SII"}, {"phrase": "Sí, voy contigo.", "lesson": 1, "level": "SII"}, {"phrase": "¿Vamos juntos? Sí, tu y yo y mi esposo. Sí, ¿Cómo no?", "lesson": 1, "level": "SII"}, {"phrase": "¿y tu esposa? No, ella está en chile ahora.", "lesson": 1, "level": "SII"}, {"phrase": "¿A cual cine? Vamos al cine Broadway.", "lesson": 1, "level": "SII"}, {"phrase": "¿Dónde queda? Queda en la calle California.", "lesson": 1, "level": "SII"}, {"phrase": "Alguien me ha dicho, que queda en la avenida Juarez.", "lesson": 1, "level": "SII"}, {"phrase": "¿Cuánto tiempo para llegar? Media hora en Metro.", "lesson": 1, "level": "SII"}, {"phrase": "¿A qué hora vamos? A las siete y media.", "lesson": 1, "level": "SII"}, {"phrase": "Primero, tengo que trabajar y después todos vamos al cine. Sí podemos ir después.", "lesson": 1, "level": "SII"}, {"phrase": "Hasta lluego.", "lesson": 1, "level": "SII"}, {"phrase": "Un momentito, quiero hablar de otra cosa, pero hay demasiada gente aquí.", "lesson": 1, "level": "SII"}, {"phrase": "¿Tienes tiempo para un café?", "lesson": 1, "level": "SII"}, {"phrase": "Ahora no.  Primero voy a estudiar y después podemos ir al cine.", "lesson": 1, "level": "SII"}]}
Thinking: Okay, let's see. The user asked for Spanish phrases from level SII, lesson 1, organized into dialogue groups with grammar explanations. I called the find_phrases function with the correct parameters. The response came back with 57 phrases. Now, I need to organize these into dialogue groups.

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

### **Group 2: Asking About Plans and Directions**  
4. **¿Ha hablado mucho inglés?**  
   - Grammar: *Hablar* (to speak) in the past tense.  
   - Explanation: The question uses the imperfect tense to ask about past conversations.  

5. **Sí, he estado aquí dos semanas**  
   - Grammar: *Haber estado* (to have been) in the past perfect.  
   - Explanation: The phrase explains a past action (being here) with a specific time frame.  

6. **¿A dónde vas?**  
   - Grammar: *A dónde* (to where) is a prepositional phrase.  
   - Explanation: A common question about destination.  

---

### **Group 3: Time and Schedules**  
7. **¿Cuánto tiempo para llegar?**  
   - Grammar: *Tiempo* (time) in the noun form.  
   - Explanation: The question uses the noun "tiempo" to ask about arrival duration.  

8. **Media hora para llegar en Metro**  
   - Grammar: *Media hora* (half an hour) in the phrase.  
   - Explanation: The structure "para llegar" (to arrive) is used with a time expression.  

9. **Hasta lluego**  
   - Grammar: *Lluego* (then) in the infinitive form.  
   - Explanation: A casual way to say "I will arrive soon."  

---

### **Group 4: Travel and Communication**  
10. **¿Dónde queda?**  
    - Grammar: *Quedar* (to be located) in the infinitive.  
    - Explanation: The phrase is used to ask about the location of a place.  

11. **Puedo ayudarle con su español**  
    - Grammar: *Aprender* (to learn) in the infinitive.  
    - Explanation: The phrase emphasizes the speaker's willingness to help with Spanish.  

12. **Sí, ¿Cómo no?**  
    - Grammar: *Cómo no* (how could it be) in the interjection.  
    - Explanation: A confident expression used to confirm the speaker's ability.  

---

### **Group 5: Conversation Flow**  
13. **¿Vamos juntos?**  
    - Grammar: *Vamos* (let's go) in the infinitive.  
    - Explanation: A casual way to ask if someone wants to go together.  

14. **Sí, tu y yo y mi esposo**  
    - Grammar: *Tu* (your) in the third person plural.  
    - Explanation: The phrase lists three people (you, me, my husband) going together.  

15. **¿Y tu esposa?**  
    - Grammar: *Tu* (your) in the third person singular.  
    - Explanation: A follow-up question about the speaker's partner.  

---

**Note:** The phrases are grouped based on natural conversation flow, with grammar explanations highlighting key verb tenses, prepositions, and expressions. Let me know if you'd like further breakdowns!

```


