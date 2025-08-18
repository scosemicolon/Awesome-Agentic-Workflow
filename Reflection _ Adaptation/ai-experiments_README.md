<!-- Original Repository Metadata
Repository: ai-experiments
URL: https://github.com/vivekpathania/ai-experiments
Stars: 118
Language: Python
Description: AI Experiments   A public repository of AI/ML projects exploring generative models, NLP, computer vision, and autonomous agents. Includes code, documentation, and demos for educational purposes.  
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Human-in-the-Loop, Planning & Reasoning
Summarized on: 2025-08-01 02:27:10
-->

# 🌐 AI Experiences Suite (4 ⭐)  

## 🔖 Repository Link  
https://gitlab.com/vishalsharma1608/ai-projects  

## 🧩 Category  
**Primary category: Human-in-The-Loop**  
- Systems involving human feedback or oversight during the AI process  
- **Other relevant categories:** Planning &Reasoning, NLP, Intelligent Agents, Data Integration  

## ❓ Description  
The `vivekpatanha/ai_experiments` repository serves as a collection of diverse AI-powered projects focusing on natural language understanding, database interaction, and automated decision-making. It includes several applications such as an SQL chat bot, HR application, travel agent, e-commerce assistant, learning coach, and more. The projects showcase the use of AI technologies in real-life scenarios, emphasizing usability, interactivity, and adaptability.  

## ✅ Paper Source  
No paper sources were explicitly mentioned in the repository documentation.  

---

## 🔍 Method / Approach  
The repository employs a variety of AI techniques and frameworks to build interactive systems. Key methodologies include:  

- **Natural Language Processing (NLP):** Used in chatbots and assistants to convert natural language into executable commands (e.g., SQL queries).  
- ***LangChain*** and ***Groq LLLMs***: Leveraged for building conversational interfaces and reasoning capabilities.  
- *Modular Control Protocol* (MPC): Enables secure and structured communication between large language models and SQL-based databases.  
  - This allows for efficient querying and schema exploration.  
    - Example: `MCP` provides a standardized way for LLM to interact securely with databases.  

- *Caching Mechanisms*: Implemented using `Redis` and local cache to optimize performance and reduce redundant computations.  
   - Example command: `redis-cli get prompt_cache_key` retrieves cached results.  

The projects are built using a combination of Python, streamlit, pandas, numpy, and web technologies like HTML/CSS/JS.  

---  

## 💡 How to use  
To run these experiments, follow these steps:  

### 1. Clone the Repository  
```bash
git clone https://git@github.com:vivekPathania/ ai-experiments.git
cd ai-experimets
```

### 2. Install Requirements  
Ensure you have Python 3.10+ installed. Then install dependencies:  
```python
pip install -r requirements.txt
```
> Note: Some projects may require additional libraries or configurations depending on their specific needs.  

###3. Run Individual Projects  
Navigate to the desired subdirectory and execute the main script:  
For example, to run the SQL chat-bot:  
```
cd sqlchatbot/
streamlit run app.py
````

### 4. Access the Interface  
Open your browser and navigate to `http://localhost:8501` to view the interactive UI.  

> Tip: Ensure all required environment variables (like database credentials, API keys, etc.) are properly configured before running the apps.  

#### Example Command for Prompt Caching:  
Use the `prompt_cashing/` directory to manage cached prompts and optimize repeated queries.  

```bash  
python prompt_caching/run.py --cache_type redis
`````  

--- 

## 📘 Citation  
No citations or academic attribution details were included in the README.  

Let me know if you'd like help setting up one of the projects or need further clarification on any component!