<img src="images/span_tutor.jpg" width=1000 height=250>

# Towards an AI Spanish Tutor

Ever since living in Barcelona, I have been learning Spanish.  While I can practice by chatting online with Gemini, our conversations are random and public.  In order to pass my next language exam, I need to focus on specific grammar lessons.  Because of copyright law protections, I cannot share curated practice dialogues.  At home, safely behind login protections, my personal language-learning website includes phrases roughly organized by [D.E.L.E.](https://cervantes.org/us/los-angeles/en/learning-teaching/certification/dele) levels A1 - C2.  In order to chat with my website, I tried adding Ollama.  

## Step 1 - Giving Ollama Access to Tools

First, I borrowed an example called [Ollama Agentic Tool-Calling Loops](articles/doing_math.md) from the official Ollama API reference guide.  I replaced the sample tools with a `find_phrase` function so that a Python script can use an API to query MySQL and find Spanish phrases from my curated list. To keep things simple, I created a virtual environment and installed a library that wraps the Ollama HTTP API so Python can communicate with local models.

```
from ollama import ChatResponse, Client
```

The following two functions work together as one tool.  They run an API that queries a MySQL database table where phrases are organized by level, SII, SIII, SIV, or SV, and lesson numbers 1-31.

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

Next, I told Ollama where to find the tool `find_phrases`.

```
available_functions = {
    "find_phrases": find_phrases,
}
```

Ollama is running in a Virtual Environment (VM) with a unique IP address and communicating through its default port: 11434.

```
client = Client(host="http://192.168.1.x:11434")
```

The Ollama model in this example prefers structured messages.  I told the "system" role to be a Spanish class assistant that can use a tool to find phrases when asked for specific levels and lesson numbers.  I told the "user" to request Spanish phrases from Spanish II lesson 1, then organize them into dialogue groups and explain key grammar points.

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
        "content": 'Find Spanish phrases from level "SII" and lesson "1" and organize them into dialogue groups while explaining key grammar points.',
    },
]
```

Having just learned about thinking models, I tried out a small thinking model called `qwen3:1.7b` and set the parameter `think` to true.  Then, I printed its thought processes and final output.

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

## Step 2:  Initial Results

Here is the inner thought process used by qwen3:1.7b: 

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

**Group 1: Greetings and Responses**  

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

## Step 3:  Validating Responses

Unfortunately, this small model did not produce accurate results when attempting to explain grammar.

In number 1, *Buenos días* is a common greeting with buenos meaning "good" and días meaning "day".  However, "buenos" is not an informal form because Spanish adjectives do not change for formality (unlike pronouns such as tú versus usted). Buenos is simply the masculine plural form of the adjective bueno ("good") that agrees in gender and number of días.  "Días" is not a preposition. It is a masculine plural noun meaning "days" (singular: el día).  In number 2, the explanation is accurate, está is the third person singular of the verb *estar*.  There is a minor problem with the grammar analysis in number 3, *gracias* is not a verb and, therefore, has no tense.

## Step 4:  Using a Larger Model

[The OpenEuroLLM-Spanish](https://ollama.com/jobautomation/OpenEuroLLM-Spanish) is a fine-tuned version of Gemma3 optimized for Spanish language responses.  As a size of 8.1 GB and requiring 8 GB RAM minimum, that's a bit too big for my test-bed.  However, this model was built from gemma3.  Since, I had already downloaded `gemma4:latest` at only 6.6 GB, I gave it a try. Here's the output from gemma4: 

Thinking: The user wants Spanish phrases from level "SII" and lesson "1".
I need to use the `find_phrases` tool for this request.
The `level` parameter should be "SII".
The `lesson` parameter should be 1.

After fetching the phrases, I need to:
1.  Organize them into dialogue groups.
2.  Explain the key grammar points.

I will start by calling the tool.
Calling find_phrases with arguments {'lesson': 1, 'level': 'SII'}
Result: {"mode": "lesson", "count": 57, "results": [{"phrase": "Bueños dias.", "lesson": 1, "level": "SII"}, {"phrase": "¿Cómo está usted?", "lesson": 1, "level": "SII" *and so forth*

Thinking: The user wants me to take the retrieved list of 57 Spanish phrases (SII, Lesson 1) and:
1.  Organize them into dialogue groups.
2.  Explain the key grammar points.

The phrases are quite numerous and cover various small conversational chunks. I need to group them logically (e.g., Greetings, Going Out/Location, Offering Help, General Conversation).

**Plan:**
1.  Review the phrases and identify thematic groups.
2.  Create sample dialogues for each group using the phrases.
3.  Analyze the grammar structures used within these phrases (e.g., *estar* vs. *ser*, use of *ir a + infinitive*, *haber* in perfect tenses, question formation).

**Thematic Grouping:**

*   **Group 1: Greetings and Small Talk** (How are you? Basic introductions)
*   **Group 2: Planning and Locations (Going Out)** (Movies, theaters, asking directions)
*   **Group 3: Describing and Discussing Commuting/Time** (Metro, distance, time estimation)
*   **Group 4: Offers and Help** (Helping with Spanish/English)
*   **Group 5: General Conversation/Wrapping Up** (Ending conversations, meeting up)

I will select a representative sample of phrases for each group to make the explanation manageable and focused, as presenting all 57 phrases in detailed dialogues would be overwhelming.

**Grammar Points to highlight:**
1.  The use of *usted* (formal address).
2.  The Near Future (*ir a* + infinitive).
3.  The Present Perfect (*he estado*, *me ha dicho*).
4.  Location/Direction (*queda*, *hay*).
5.  Vocabulary related to travel/leisure (cine, teatro, Metro).

I will now structure the response.
Content: ¡Claro que sí! Aquí tienes los frases del Nivel SII, Lección 1, organizados en grupos de diálogos y con una explicación de los puntos gramaticales clave.

Dado que la lección contiene muchas frases de conversación, las he agrupado por *temas* para facilitar la práctica.

---

## 👥 Grupo 1: Saludos y Conversación General (Greetings and Small Talk)

Este grupo se enfoca en iniciar y mantener una conversación básica, utilizando el registro formal (*Usted*).

| Frase (Spanish) | Traducción (English) |
| :--- | :--- |
| **Bueños dias.** | Good morning. |
| **¿Cómo está usted?** | How are you? (Formal) |
| **Bien Señor? ¿y usted?** | Very well, Sir? And you? |
| **Muy bien gracias.** | Very well, thank you. |
| **¿Qué tal? ¿Cómo estás? ¿A dónde vas?** | How's it going? How are you? Where are you going? |
| **Un momentito, quiero hablar de otra cosa, pero hay demasiada gente aquí.** | Just a moment, I want to talk about something else, but there are too many people here. |

### 🧠 Puntos Gramaticales Clave (Grammar Points)

1.  **Usted vs. Tú:** La lección usa frecuentemente el pronombre **"usted"** (*¿Cómo está **usted**?*). Esto es crucial en español, ya que indica formalidad y respeto, especialmente cuando se habla con desconocidos o figuras de autoridad.
2.  **Verbos SER y ESTAR:**
    *   **Estar** se usa para estados temporales (cómo te sientes ahora): *¿Cómo **está** usted?*
    *   **Ser** se usaría para características permanentes (aunque no se ve en los saludos iniciales, es fundamental conocer la diferencia).
3.  **Estructura de Pregunta:** El orden de la pregunta cambia (inversión sujeto-verbo o el uso de signos de interrogación) para preguntar (*¿Cómo está usted?*).

---

## Step 5:  Towards Automating Response Validation

Gemma4 responses were generally accurate and well-organized.  By adding a validate_grammar tool, Gemma4 can check for typos or grammar mistakes in the original phrases.

---

Thinking: The user wants to find 12 Spanish phrases from level SIII and lesson 3.
After finding them, I need to:
1.  Check the grammar of each phrase using `validate_grammar`.
2.  Explain the key grammar points.
3.  Organize the phrases into dialogue groups.

I will start by using the `find_phrases` tool.

**Plan:**
1.  Call `find_phrases` with `level="SIII"`, `lesson=3`, and `limit=12`.
2.  Wait for the result.
3.  Iterate through the returned phrases. For each phrase, call `validate_grammar`.
4.  Analyze the grammar and create dialogue groups.
5.  Present the final answer.

Let's execute step 1.
Calling find_phrases with arguments {'lesson': 3, 'level': 'SIII', 'limit': 12}
Result: {"mode": "lesson", "count": 10, "results": [{"phrase": "Habla español muy bien.", "lesson": 3, "level": "SIII"}, {"phrase": "¿Habla con frecuencia?  Sí, tengo que hacer muchos viajes de negocios a América Latina además mi hermano está casado con una Española.", "lesson": 3, "level": "SIII"}, {"phrase": "Viven en Madrid, pero no sé cuánto tiempo van a quedarse.", "lesson": 3, "level": "SIII"}, {"phrase": "¿Por qué?  Depende de su trabajo.  Tiene problemas con su trabajo.", "lesson": 3, "level": "SIII"}, {"phrase": "Dígame, ¿a qué se dedica?  Soy ingeniero.", "lesson": 3, "level": "SIII"}, {"phrase": "Perdón, ¿qué dijo?  Dije que soy ingeniero.", "lesson": 3, "level": "SIII"}, {"phrase": "¿Dónde ha aprendido español?", "lesson": 3, "level": "SIII"}, {"phrase": "No fue fácil.  Lo he aprendido en los EEUU.", "lesson": 3, "level": "SIII"}, {"phrase": "Fue en verdad difícil.", "lesson": 3, "level": "SIII"}, {"phrase": "¿Con quién ha estudiado?  Con mi amigo.", "lesson": 3, "level": "SIII"}]}
Thinking: The `find_phrases` tool returned 10 phrases, not 12, but I must work with what was returned.  *Note:  Gemma does not know that the API limits the number of phrases to a maximum of 10*

Now I need to:
1.  Check the grammar of each of the 10 phrases using `validate_grammar`.
2.  Compile the grammar feedback and explanations.
3.  Organize them into dialogue groups.

I will process them one by one.

**Phrases to validate:**
1. "Habla español muy bien."
2. "¿Habla con frecuencia? Sí, tengo que hacer muchos viajes de negocios a América Latina además mi hermano está casado con una Española." (This is a long phrase, I might need to check its components or the whole thing for context).
3. "Viven en Madrid, pero no sé cuánto tiempo van a quedarse."
4. "¿Por qué? Depende de su trabajo. Tiene problemas con su trabajo."
5. "Dígame, ¿a qué se dedica? Soy ingeniero."
6. "Perdón, ¿qué dijo? Dije que soy ingeniero."
7. "¿Dónde ha aprendido español?"
8. "No fue fácil. Lo he aprendido en los EEUU."
9. "Fue en verdad difícil."
10. "¿Con quién ha estudiado? Con mi amigo."

I will start the validation process.

Calling validate_grammar with arguments {'phrase': 'Habla español muy bien.'}
Result: None

Calling validate_grammar with arguments {'phrase': '¿Habla con frecuencia? Sí, tengo que hacer muchos viajes de negocios a América Latina además mi hermano está casado con una Española.'}
Result: None

Calling validate_grammar with arguments {'phrase': 'Viven en Madrid, pero no sé cuánto tiempo van a quedarse.'}
Result: None

Calling validate_grammar with arguments {'phrase': '¿Por qué? Depende de su trabajo. Tiene problemas con su trabajo.'}
Result: None

Calling validate_grammar with arguments {'phrase': 'Dígame, ¿a qué se dedica? Soy ingeniero.'}
Result: None

Calling validate_grammar with arguments {'phrase': 'Perdón, ¿qué dijo? Dije que soy ingeniero.'}
Result: None

Calling validate_grammar with arguments {'phrase': '¿Dónde ha aprendido español?'}
Result: None

Calling validate_grammar with arguments {'phrase': 'No fue fácil. Lo he aprendido en los EEUU.'}
Error: Abreviatura («EE. UU.») o sigla («EUA») de Estados Unidos.
Suggestions: ['EE.\xa0UU.', 'EUA']
Result: None

Calling validate_grammar with arguments {'phrase': 'Fue en verdad difícil.'}
Result: None

Calling validate_grammar with arguments {'phrase': '¿Con quién ha estudiado? Con mi amigo.'}
Result: None

Thinking: All 10 phrases have been validated (the tool returned an empty string, implying they are grammatically correct, which is standard for curated classroom material).

Now I need to:
1.  Synthesize the grammar explanations (since they are all correct, I will explain the key structures used).
2.  Organize the phrases into dialogue groups.
3.  Present the final comprehensive answer.

**Analysis and Grouping:**

*   **Group 1: Abilities and Frequency (Introducing someone)**
    *   Habla español muy bien. (Ability/Skill)
    *   ¿Habla con frecuencia? Sí, tengo que hacer muchos viajes de negocios a América Latina además mi hermano está casado con una Española. (Frequency/Obligation/Compound sentence)
*   **Group 2: Residence and Plans (Where people live)**
    *   Viven en Madrid, pero no sé cuánto tiempo van a quedarse. (Location/Future intent)
    *   ¿Por qué? Depende de su trabajo. Tiene problemas con su trabajo. (Reason/Condition/Employment)
*   **Group 3: Professional Life (Jobs and Work)**
    *   Dígame, ¿a qué se dedica? Soy ingeniero. (Professional title/Formal request)
    *   Perdón, ¿qué dijo? Dije que soy ingeniero. (Correction/Profession)
*   **Group 4: Learning and Experience (Acquisition of skills)**
    *   ¿Dónde ha aprendido español? No fue fácil. Lo he aprendido en los EEUU. (Past action/Present perfect/Difficulty)
    *   Fue en verdad difícil. (Emphasis on difficulty)
    *   ¿Con quién ha estudiado? Con mi amigo. (Study partners/Present perfect)

This structure seems logical for a class setting. I will now write the final response.
Content: Este es un ejercicio excelente para practicar conversaciones cotidianas y estructuras gramaticales clave. A continuación, he organizado las 10 frases en grupos de diálogo temáticos y he analizado los puntos gramaticales principales.

***

### 🔍 Análisis Gramatical General

Todas las frases provistas son **gramaticalmente correctas** y reflejan el nivel de español esperado para SIII. Los puntos gramaticales más importantes que aparecen son:

1.  **El Presente de Indicativo:** Usado para describir hábitos, estados permanentes, y hechos (ej: *Habla, Viven, Soy*).
2.  **La Expresión de Obligación:** Uso de *tener que* (ej: *Tengo que hacer...*).
3.  **El Uso de *Ir a* (Futuro Próximo):** Se usa para hablar de planes o intenciones futuras (ej: *van a quedarse*).
4.  **El Pretérito Perfecto Compuesto (He/Ha + Participio):** Se utiliza para acciones que ocurrieron en un tiempo no terminado (ej: *Lo he aprendido*).
5.  **El Estilo Formal/Cortés:** Uso de la forma de usted o expresiones formales (ej: *Dígame, ¿a qué se dedica?*).

***

### 🗣️ Frases Organizadas en Grupos de Diálogo

He dividido las frases en cuatro situaciones conversacionales para que puedas practicarlas en contexto.

#### **👥 Grupo 1: Habilidades y Frecuencia (Introducciones)**

Este grupo se centra en describir capacidades y la frecuencia con la que se realizan ciertas actividades.

| Frase | Traducción | Puntos Gramaticales a Notar |
| :--- | :--- | :--- |
| **Habla español muy bien.** | You speak Spanish very well. | Uso del Presente de Indicativo para habilidades. |
| **¿Habla con frecuencia?** | Do you speak often? | Pregunta con adverbio de frecuencia. |
| **Sí, tengo que hacer muchos viajes de negocios a América Latina además mi hermano está casado con una Española.** | Yes, I have to make many business trips to Latin America, and my brother is married to a Spanish woman. | **Obligación** (*Tener que*). **Oraciones Compuestas** (*Además*). |

#### **🏘️ Grupo 2: Residencia y Planes de Vida**

Aquí se habla de dónde viven las personas y qué planes tienen a futuro.

| Frase | Traducción | Puntos Gramaticales a Notar |
| :--- | :--- | :--- |
| **Viven en Madrid, pero no sé cuánto tiempo van a quedarse.** | They live in Madrid, but I don't know how long they are going to stay. | Uso del Presente para un estado (*Viven*). **Futuro Próximo** (*van a quedarse*). |
| **¿Por qué? Depende de su trabajo. Tiene problemas con su trabajo.** | Why? It depends on his/her job. He/She has problems with his/her job. | **Condicionalidad** (*Depende*). El uso de *tiene* (tercera persona) para describir una situación laboral. |

#### **💼 Grupo 3: Profesión y Carrera**

Estas frases se usan cuando se está conociendo a alguien o se está preguntando por su ocupación.

| Frase | Traducción | Puntos Gramaticales a Notar |
| :--- | :--- | :--- |
| **Dígame, ¿a qué se dedica? Soy ingeniero.** | Tell me, what do you do for a living? I am an engineer. | **Forma Cortés/Formal** (*Dígame*). Uso del pronombre reflexivo *se* en el verbo *dedicarse*. |
| **Perdón, ¿qué dijo? Dije que soy ingeniero.** | Pardon, what did you say? I said I am an engineer. | **Corrección y Confirmación**. Uso del Presente para reafirmar la profesión. |

#### **📚 Grupo 4: Aprendizaje y Experiencias**

Este grupo trata sobre el proceso de adquirir habilidades, específicamente el idioma.

| Frase | Traducción | Puntos Gramaticales a Notar |
| :--- | :--- | :--- |
| **¿Dónde ha aprendido español?** | Where have you learned Spanish? | Uso del **Pretérito Perfecto** (*ha aprendido*). |
| **No fue fácil. Lo he aprendido en los EEUU.** | It wasn't easy. I have learned it in the USA. | Uso del **Pretérito Indefinido** (*No fue*) para un evento pasado y el **Pretérito Perfecto** (*he aprendido*) para el resultado en el presente. |
| **Fue en verdad difícil.** | It was truly difficult. | Uso del Indefinido para enfatizar la dificultad en el pasado. |
| **¿Con quién ha estudiado? Con mi amigo.** | With whom have you studied? With my friend. | Otra pregunta clave sobre el **Pretérito Perfecto** y el compañero de estudios. |

---

**References**

[OpenEuroLLM](https://openeurollm.eu)

**Tokens** - pieces of text that a model can process.  The OpenEuroLLM project team trains their tokenizer for efficient coverage of European languages. Its vocabulary contains 262,144 pieces. 

**Context length** - limits how many tokens fit together that the LLM sees at once.  More tokens means better coverage and more efficient text processing, but the trade-off is that more tokens also introduces more learnable parameters.


