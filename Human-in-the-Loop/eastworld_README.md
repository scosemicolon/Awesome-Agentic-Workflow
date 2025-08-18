<!-- Original Repository Metadata
Repository: eastworld
URL: https://github.com/mluogh/eastworld
Stars: 210
Language: Python
Description: Framework for Generative Agents in Games
Primary Category: Human-in-the-Loop
All Categories: Human-in-the-Loop, Planning & Reasoning
Summarized on: 2025-08-01 00:37:14
-->

# Features  

## 🔊 Repository Link  
https:// github.com/mluo gh/eastw orld

## 💡 Category  
**PrimaryCategory: Human-In-The-Loop**  
- Systemsrequiringhumanparticipationandfeedbackinthedecision-makingprocess  
- ** Evidence:**Foundkeywords:interactive,agentactions,guardrails,emotionqueries  
- Additionalrelevantcategories:Planning&Reasoning  

## 📘 Description  
eastworldisanopen-source,language-agnosticframeworkforaddingGenerativeAgents toyourvideo games,visualnovels,andotherformsofinteractivemedia. It provides a no-codedashboardforprompt-engineeringagentsandstorylines, alongwithfeatureslikeAgentActions,EmotionQueries,PlayerGuardrails, andmore. The framework aims to enable rich user-agentinteractions and expose these through a simple API. A playablemurdermysterygameexampleisprovided, demonstratinghowagentscanbeintegratedintoagamein~5minutes.  

## ✍️ Paper Source  
No paper sourcementioned  

## ⚙️ Method/ Approach  
eastworldemploysaframeworkthatleveragesLLMs(likeOpenAI'sGPT-3.x/GPT-4)tocreateinteractiveagentswithinvideo games and othermedia. Keytechnicalcomponentsinclude:  
- An **AgentStudio**no-codetoolfordefiningcharacters,beliefs,dialects,actions, andsharedlore.  
- A **Server**builtwithFastAPIandasyncLLMcompletions, supportingbothcloudandlocalmodelsviaLocalAI.  
  - ExposesanOpenAPISpecforclientautogeneration.  
    - UsesRedisforstate management.  
      - Implementsselectivememoryviavectorembeddings.  
        - Enablesemotionqueriesandmid-conversationinsights.  
          - Includesguardrailstomaintainin-characterbehavior.  
            - Supportscustomizableagentbehaviorsuchaspeech,mannerofspeech, anddialects.  

The system integrates with externalLLMs and allows for both local and cloud deployment, makingitflexibleforvarioususecases.  

### 🧠 Core Architecture  
- Frontend: React-basedAgentStudio (Node.js + npm).  
- Backend: FastAPI (Python) with Redis for state persistence.  
-- LLM Integration: SupportsOpenAI, LocalAI, and custommodelsserverside.  
--- Memory Management: Vector embeddings for efficientmemoryretrieval.  

---

## 🛠️ How toUse  
### Prerequisites  
- Python ³.1⁰⁺  
- PDM package	manager  
- Redis  
- Node.js ¹⁹⁺  

#### Installation Steps  
1. **Install Dependencies**  
   ```bash
   brew install redis(pdmmacos)
   ```
   ForLinux/Windows, follow the respective installation guides.  

2. **Set Up Project**  
```bash
pdm instal
cd app&&npminstall
```
3. **Configure LLM Settings**  
Copy and edit `example_config.ini`:  
```ini
[llm]  
use_local_llms=false  
openai_apik ey=sk-yourkey  
chat_model=gpt-³.5turbo  
embedding_size=15³6
```  

4. **Run Services**  
Start Redis:  
``` bash
redis-server  
```
Run the backend:  
````bash
pd m run uvicorn server.main :app -- reload
````  

---

### Usage Examples  
- Create agents via the **Agent Studio** UI.  
   - Define characterbiographies,corebeliefs,actions.  
     - Test interactions in the integrated chatbox.  
       - Deploy agents into games or applications via the exposed API.  

- Use the **Server API** to interact with agents programmatically:  
   Example request:  
  ```http
  POST /api/v1/agents/{id}/action
  Body: {"action": "RunAway", "speed": "fast"}
  ```

---

## ✅ Citation  
No citationprovided