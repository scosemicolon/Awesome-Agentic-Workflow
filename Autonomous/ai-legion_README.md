<!-- Original Repository Metadata
Repository: ai-legion
URL: https://github.com/eumemic/ai-legion
Stars: 1416
Language: TypeScript
Description: An LLM-powered autonomous agent platform
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 20:22:50
-->

# AI-Legion: an AI-powered autonomous agents platform (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/eu memic/ai - legion  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Autonomous systems designed to perform tasks independently  
- ** Evidence**: Keywords like "autonomous agents", "independent operation" indicate focus on self-sufficient systems  

## ✍️ Description  
AI Legion is a framework for building autonomous agents powered by large language models (LLMs). The platform enables multiple agents to collaborate on complex tasks, with features like memory storage, goal tracking, and error recovery mechanisms. It supports interaction via command line and includes tools for debugging and state management.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the README.  

### 🧠 Method/ Approach  
The platform leverages Large Language Models (LLM), specifically GPT-3 and GPT4, to power autonomous agents. Agents are designed to interact with external APIs (e.g., OpenAI and Google CustomSearch) to perform actions like searching the web, executing code, or writing files. Key components include:  
- Agent state management using local storage directories (.store)  
- Error handling and learning mechanisms to adapt to mistakes  
- Support for multi-agent collaboration and task execution  
- Integration with cloud services for API access  

The system emphasizes autonomy, allowing agents to operate independently while maintaining the ability to learn from errors and improve over time.  

---

## 🛠️ How toUse  
### Installation & Setup  
1. Ensure Node.js version 12 or higher is installed.  
2. Clone the repository and navigate to the project directory:  
   ```bash
   git clone https:// github .com /eumemic /ai -legion
   cd ai -leg ion
   ```
3. Install dependencies:  
    ```bash  
    npm install
    ```
4. Rename `.env template` to `. env` and populate with required environment variables:  
     ```bash   
     OPENAI_API KEY=your_openai_api_key  
     GOOGLE_SEARCH_ENGINE ID=your_custom_search_engine_id  
     GOOG LE_API_KEY =your_google_cloud_api_key
     AGENT_DELAY=optional_delay_in_milliseconds
     ```

### Running the Platform  
To start the platform with a specified number of agents and model:  
```bash
npm runstart [number_of_agents] [model_type]  
```
Example:  
``bash
nmp run start 3 gpt- 3. 5 - turbo
``

### Interacting with Agents  
Agents can be interacted with via the console:  
1.
Type messages to send to all active agents.  
The system handles responses and executes actions based on the input.  

#### Debugging & State Management  
- Each agent stores state in the `. store` directory (e. g., `. store/1/mem ory`, `. store /1/go als`).  
- Delete specific files or folders to reset agent behavior or replay certain states for debugging.  

--- 

## 📘 Citation  
No citation information was provided in the repository.  

Note: This summary is based on analysis of the provided README content and repository metadata.