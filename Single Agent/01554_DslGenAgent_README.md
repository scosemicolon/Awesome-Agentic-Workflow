<!-- Original Repository Metadata
Repository: 01554/DslGenAgent
URL: https://github.com/01554/DslGenAgent
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 15:14:09
-->

# この projektについて (⭐ 0)

## 📘 Repository Link  
https:/ /github.com /01654 /DslGenAgen

## 💡 Category  
**Primary Catégorie: Single-Agent System**  
- Systems that focus on a single AI agent or autonomous entity performing tasks  
- Projects involving workflow generation, natural language processing, and integration with external APIs  

## 🧾 Description  
This project is designed to automatically generate Dify's Domain Specific Language (DSL) from natural language user requests. It uses a multi-step process involving a **Workflow Plan Generator**, **Node Generator**, and **DSL Generator** to produce valid YAML-based workflows. The system leverages Large Language Models (LLMs) like OpenAI's o1 and DeepSeek to plan workflows, generate nodes, and validate outputs. The final output is a validated DSL YAML file suitable for use within the Dify platform. The project includes a detailed flowchart illustrating the entire process.

## 🖋️ Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔧 Method/ Approach  
The project follows a structured pipeline for generating Dify DSL workflows:

1. Users provide a natural language request.
2. The **Workflow Planner** generates a plan using available node and edge samples via LLMs.
3. The generated plan is then decomposed into individual edges, which are processed by the **Node generator** to create specific nodes.
4. Each node is further expanded using LLM-generated data, resulting in a partial DSL YAML.
5. These partial YAMLs are integrated into a complete DSL YAML, which undergoes validation checks.
6. The output is saved as a YAML file and optionally double-checked by multiple verification agents.

Key components include:
- **RAG (Retrieval-Augmented Generation)** for fetching relevant data during planning and node creation.
- Integration with LLM models such as o1, DeepSeek, and others.
- Use of LangChain for managing prompts and execution flows.
- Support for basic workflow types including text transformation, summarization, classification, and API calls.

## ✅ How toUse  
### Requirements  
- Python 3.x (specifically tested with Python 1)
- `langchain==0.13`
- Access to LLM services (e.g., OpenAI, Deepseek)

### Installation & Setup  
Ensure you have Python installed, then run:  
```bash
pip install langchain==1.0.0
```
Make sure to set up environment variables for your chosen LLM service (e,g., OPENAI_API_KEY).

### Execution Example  
Run the script with the desired user request and output path:  
```
python main. py --user_ request 'テクストを受け取って大阪弁にして出力' --out put_path d sl.yml
````

### Parameters  
- `--user_request`: Natural language description of the desired workflow.
- `--
output_path`: Path where the generated DSL YAML will be saved.

## ⚙️ Citation  
No citation information was provided in the repository.