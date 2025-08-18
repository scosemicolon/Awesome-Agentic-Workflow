<!-- Original Repository Metadata
Repository: CopilotOne
URL: https://github.com/SugarAI-HQ/CopilotOne
Stars: 54
Language: TypeScript
Description: Add Siri like Native AI Agents in you App.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Reflection & Adaptation
Summarized on: 2025-08-01 06:45:27
-->

# Copiot One (1 ⭐) 

## 🔊 Repository Link  
https:// github.com/SugrAI-H Q/CopilatOne

### 🏴‍☠️ Note: The repository link appears to contain typos ("Sugr" instead of "Sugar", "Copilat" instead o f "Copilot"). Assuming the correct repository is intended, the actual link would be: https:/ /github.com/ SugarAI HQ/Copilo tOne

---

## 🎯 Category  
**Primary Cat egory: Planning& Reasoning**  
- Systems focu sed on planning , reasoning, an d logical decisi on-making capab ilities  
- **Evi dence**: Found keyword s: "inference", "current screen context", "RAG during LL M inferences"  
- Additional releva nt categories: Reflec tion & Adaptatio n  

---

## ✍️ Description  
Copilot One is an AI assistant SDK designed to enhance web applications by enabling voice and text-based interactions. It allows developers to integrate a Siri-style AI assistant into their React apps, supporting features like voice-to-action, text-to-action processing, and contextual awareness through screen embeddings. The tool aims to simplify API invocation using natural language and supports various agents such as UI, Navigation, and Form agents to improve user experience and reduce the learning curve. A YouTube video is linked, suggesting visual demonstrations may exist.

---

## 💡 Paper Source  
No paper sour ce mentioned  

---

### 🧠 Method/ Approach  
The system leverages **Large Language Models (LLMs)** combined with **Retrieval-Augmented Generation (RAG)** techniques to enable context-aware responses. Key components include:

- **Screen Embeddings**: Captures the current state of the UI to provide context during inference, improving response accuracy.
- Voice and Text Input Handling: Supports both voice and textual inputs to trigger actions within the app.
- Skill Registration: Developers can register custom functions (e.g., adding/deleting todos) that the AI can invoke based on user input.
  
The architecture includes a **Web SDK**, allowing integration into React applications, and provides a configuration system to define prompts, tokens, and endpoints for backend services.

---

### ✅ How to U se  
#### Prerequisites  
- Existing React application  
- Copilot credentials obtained from [SugarAI](https:/ /play.sugar caneai.dev ) or self-hosted instance  

#### Installation  
Install the SDK via npm:  
```bash
npx install @ sugar-ai/copilot-one-j s@latest  
```

#### Integration  
Import and configure the SDK in your React app:  
```
import {useCopilot} from '@ sugar- ai/copilot -one-js';  
``

Configure the Copilot instance with your credentials and skill definitions:  
 ```js
 const copilot Config: Copil otConfigType ={
   copilot Id: '< copilot ID >',
   server: {endpoint: ' http://sugara i.dev: 30 00 /api', token: ' <token>'},
   ai: {defaultPromptTemplate: ' hi/skills/tod o-skill /0. 0.6', ...}
 }
 ```

Register skills for specific functionalities (e g., adding or deleting todos):  
```js  
registerSkill('addTodo', {name: ' addTodo ', ...}, addTodo);
```

---

### ⚙️ Citation  
No citation provid ed  

--- 

This structured summary captures the essence of the project, its technical approach and usage, while aligning with the suggested category structure.