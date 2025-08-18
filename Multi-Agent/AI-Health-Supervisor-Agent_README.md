<!-- Original Repository Metadata
Repository: AI-Health-Supervisor-Agent
URL: https://github.com/Mercytopsy/AI-Health-Supervisor-Agent
Stars: 11
Language: Jupyter Notebook
Description: A multi-agent AI system designed to provide personalized health guidance across fitness, diet, and mental wellness
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated, Planning & Reasoning
Summarized on: 2025-08-01 20:43:00
-->

# AI Health Supervisor Agent (0 stars)

## 🛰️ Repository Link  
https:// github.com/Mer c ytopsy /AI-Health -Supervisor -Agent  

## 🎯 Category  
**Primary category: Multi-Agents**  
- Multi-agents systems with several AI entities collaborating under a central supervisor  
- ** Evidence:** Found keyword: "multi-agent"  
- Additional relevant categories: Orchestrating, Planning, Reasoning  

## ✍️ Description  
The AI- Health Supervisor-Agent is a multi-agent system that provides personalized health recommendations across three domains: fitness, nutrition, and mindfulness. The system is orchestrated by a **central Supervisor Agent**, which coordinates the activities of specialized agents responsible for generating customized workout plans, healthy meal suggestions, and stress-relieving techniques. An architectural diagram is included to illustrate the system's structure.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.  

### 🧠 Method/ Approach  
The system leverages a **multi-agent architecture** where different agents handle specific tasks related to health guidance. The **Supervisory Agent** orchestrates these agents using **LangGraph** to manage the state transitions between agents. **LangChain** is employed for tool orchestration, enabling seamless interaction between agents and external APIs. The reasoning and response generation are powered by the **Qwen2-5: 14B model**, while **Streamlit** serves as the frontend interface for user interaction.  

The system integrates with third-party APIs such as **Fitness API** and **Spoonacular Diet API** to fetch real-time data and enhance the personalization of health recommendations.  

---

## 🧰 How to use  
Follow these steps to set up and run the application:

### 1️⃣ Clone the Repository  
```bash  
git clone git@github.com:Mercytop sy/AI -Health -Super visor -Agent .git  
cd AI -Health Supervisor -Agent  
```

### 2️⃝ Install Dependencies  
``` bash  
pip install --no-cache-dir -r requiremen ts.txt  
```
  
### 3️ₑ Set Up Qwen Model  
``` shell  
ollama pul l qwen 2 .5 :14 b  
```  

### 4️⁌ Configure API Keys  
Create a `.env` file with your API keys:  
``` env  
FITNESS_API_KEY=your_fitness_api_key  
DIETITIAN_API_KEY=y our_dietitian_api_key
``` 

### 5️⒌ Run the Application  
```shell  
streamlit ru n main .py  
````  

---

### 📘 Citation  
No citation information was provided in the repository.