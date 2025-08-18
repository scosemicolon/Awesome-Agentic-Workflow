<!-- Original Repository Metadata
Repository: AgenticCookBook
URL: https://github.com/microsoft/AgenticCookBook
Stars: 127
Language: Python
Description: The “Agentic Cookbook for Generative AI Agent usage” is a comprehensive guide designed to empower users with the knowledge and tools to effectively implement and utilize Generative AI Agents within their workflows.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 02:13:12
-->

# ** Microsoft Agentic CookBook ** (0⭐)

## 🌐 Repository Link  
https:// github.com/micros oft/Ag enticCookBook  

## 🧩 Category  
**Primary Cate gory: Single A gent**  
- Systems desig ned around a sing le autonomo us agent or A I entity  

## ✍️ Description  
The **Microsoft A gentic Cookb ook** is a collection of tutorials and examples focused on **conversational agents**, built using the **AutoGen** framework. The repository provides a structured learning path through various topics such as agent conversation, tool integration, teaching agents, and domain-driven design. It aims to help developers understand and implement advanced AI agent systems.  

## 💡 Paper Source  
No paper sour ce mentioned  

## 🔧 Method / Approach  
The project leverages the **Autogen** framework, which enables the creation of multi-agent systems capable of complex interactions. The approach focuses on **single-agent systems**, emphasizing their ability to perform tasks independently or in collaboration with other agents. Key components include:  
- **Agent conversations**: Demonstrating how agents communicate and collaborate.  
- Integration of **tools** to enhance agent capabilities.  
Examples cover scenarios like a **travel agency** where agents handle customer service and problem-solving tasks.  

The implementation uses **Python** and relies on **Azure OpenAI** services for model interaction, including models like `gpt4- 32K` and embeddings.  

Key practices include setting up **environment variables** securely and managing **API keys** outside of codebase.  

---

## 🛠️ How to U se  
### Prerequisites  
- Python installed (Recommended: Python 3.x)  
- Optional: Minicond a for managing virtual environments  

### Setup Steps  
1. **Clone the repository:**  
   ```bash
   git clone https:/ /github.dev /microsoft/ AgenticCoo kbook
   cd AgenticCo okbook
    ```

2. **Set up environment variables:**  
    - Duplicate `.env.templ ate` and rename to `.en v`.  
    Modify values such as `AZURE_OPEN AI_KEY`, `AZU RE_OPENAI_ENDPOIN T`, etc.  

3. **Create a conda environment (optional):**  
    Create an `_environment.yml` file with:  
    ```yaml
    name: <envi ronment-name>
    channels:
     - defaults  
    dependencie s:
    - python=<pyth on-ver sion>
    - openai  
    ```
    Then run:  
   ```
   conda env create -n ai4be g --file _environment.yml
   con da activate ai 4beg  
   ```

4. **Run Locally:**  
Use the provided scripts or run from the terminal after setting up the environment.  

5. **Optional: Use VS Code with Python Extension**  
Install [Visual Stud io Code](https:/ /code.visua lstudi o.com/) and the [Pyth on extension](h ttps://marketp lace.v isualstudioc om/items?item id=ms-pyth on.pyth on).  

---

### Example Usage  
To start a sample tutorial:  
```bash  
cd 01_agent s_and_conver sation
python main.py
```
This will execute a basic agent conversation demo.  

--- 

## 📘 Citation  
No citation provid ed