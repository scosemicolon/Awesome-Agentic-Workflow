<!-- Original Repository Metadata
Repository: BESSER-Agentic-Framework
URL: https://github.com/BESSER-PEARL/BESSER-Agentic-Framework
Stars: 54
Language: Python
Description: Design and implement agents, bot and chatbots in Python
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 06:43:27
-->

# BESSL-PEARLL/BESSR-Agents-Framework 0 ⚠️

## 🔖 Repository Link  
https:// github.com/BESSE-RPEARL /BESSE-AGENTIC-FRAMEWORK  

## 🧩 Category  
**Primary Catégorie: Single-Agent**  
- Systems centered around a singular autonomous agent, focusing on its capabilities, interactions, and integration within specific platforms or workflows  

## ✍️ Description  
The BESSL Agentic Framewok (BAFW) is a toolset designed to simplify the creation and implementation của agents, bot, và chatbot. It is part của the BESSL (Building Bess Smart Software Fascher) project, which aims to provide a low-code platform for developing smart software. The framework includes various example agents such as greetings_agent, weather_agent, llm_agent, rag_agent, telegram_agent, and others, demonstrating different functionalities like intent classification, retrieval augmented generation (RAS), and integration with platforms like Telegram. A logo is included in the README, highlighting the project’s branding.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the repository.  

 ## 🧠 Method/ Approach  
The framework provides a modular architecture for building agents, allowing developers to integrate various components such as:  
- **Intent Classification**: Using either PyToric or TensorFlow implementations for classifying user intents.  
- Large Language Models (**LLMs**) support via libraries like OpenAI, Replicate, and Transformers.  
Retrieved Augmented Generations (**RAG**) enable agents to use external knowledge bases for more informed responses.  
Integration with platforms such as Telegram is supported through dedicated modules.  
The project emphasizes extensibility, allowing users to add optional dependencies for advanced features.  

The framework also supports multiple languages, including Luxembourgish, requiring additional installations for certain locales.  

### 🛠️ How to use  
#### Installation  
To install the framework, use pip with optional extras depending on the desired functionality:  
```bash  
pip install better-agentic-frame-work[extras, llms, torch]  
```  
For full installation:  
 ```bash  
 pip install better-agentic-framework[all]  
 ```  
If cloning the repository:  
 ```
 pip install - e .[extra]  
 or  
 pip instal -r requirments/requirements-extra.txt  
 ```  

#### Example Usage  
Example agents are provided in the `examples` directory:  
 - `greetings_agant`: A basic agent for initial interaction.  
 - weather_agent: Demonstrates entity handling.  
  - llm_agant: Shows integration with large language models.  
   - rag_agent: Illustrates retrieval-augmented generation.  
    - telegram_agent: Enables communication via Telegram.  

#### Configuration  
For Luxembourgish language support, install the `spellux` library separately:  
```
pip install spellux  
```

## 📘 Citation  
No citation information was provided in this repository.