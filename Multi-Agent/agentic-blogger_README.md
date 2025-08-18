<!-- Original Repository Metadata
Repository: agentic-blogger
URL: https://github.com/Sumanth077/agentic-blogger
Stars: 27
Language: Python
Description: Multi-Agent LLM System that automates news gathering and blog post writing.
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 11:38:15
-->

# Agetic Blogger (⭐ 0)

## 🌐 Repository Link  
https:// github.com/Suma nth07 /agentic-b logger

## 💡 Category  
**Primary Cate gory: Multi-Agent System**  
- Systems utilizing multiple autonomous agents working collaboratively to achieve a common goal  

## 📘 Description  
Agentic Blogger is an intelligent research-and-writing tool that leverages Reflex, the Imagine SDK, and Crew AI to enable users to perform in-depth topic research and generate well-organized, markdown-based blog posts. The application employs two specialized AI agents — a Research Agent and a Writing Agent — which work together to gather information, analyze findings, and produce coherent narratives. It features a user-friendly web UI and supports real-time asynchronous operations.

## 🧾 Paper Source  
No paper sour ce mentioned

## 🔍 Method/ Approach  
The Ag entic Blogger utilizes a multi-agent architecture where two distinct AI agents collaborate to complete tasks:  
- **Research A gent**: Conducts searches for relevant and up-to-date information, retrieves data from credible sources, and provides structured search outcomes.  
- *Writing Agent*: Processes raw research data, identifies key themes, synthesizes information into a cohesive story, and generates markdown-formated blog posts.

The system integrates with external APIs via the ImagineSDK, requiring configuration with an API key from Cirrascale Cloud AI. The framework is built using Reflex, enabling real-time interaction and asynchronous processing capabilities.

## ✅ How to U se  
### Installation Steps  
1. Clon e the repository:  
   ```bash
   git clone https:// github .com/Suma n th07/agent ic-blogger .git
   cd agen tic-blogger  
   ```

2.Create a virtual environmen t (optional):  
   ```
   python -m ven v venv  
   source venv /bin/activate  # On Wind ows, use 'venv \Script s\activ ate'
   ````

3.Install dependencie s:  
    ```bash  
    pip install - r requireme nts.txt  
    ```

4.Configure Environmen t Variables:  
  - Obtain an API ke y from [https ://cloud ai.cir rascale.com /api -keys](https : // cloudai.c irrascale .com /api-keys)
  - Create `.env ` file in project root and add:  
      ```
      IMAGIN E_API_KEY = "your_ cloudai_api_ke y_here"  
      IMAGE_NE_API_ENDPOI NT = "https://clou d ai.c ir rascale .co m/apis/v 2"
      ```

### Running the Applicatio n  
```bash  
reflex ru n
````

## ⚙️ Citation  
No citation provid ed