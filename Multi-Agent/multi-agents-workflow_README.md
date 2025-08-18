<!-- Original Repository Metadata
Repository: multi-agents-workflow
URL: https://github.com/run-llama/multi-agents-workflow
Stars: 52
Language: Python
Description: Multi-Agents using Workflows 
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 06:59:10
-->

# multi-agent-workflow-workflow-project (0 stars)

## 🌐 Repository Link  
https:// github.com/run-lama/mult-agents_workflow

## ✅ Category  
**Primary category: Multi-Agents**  
- Multi-Agent Systems with multiple specialized AI agents collaborating to complete complex tasks  
- **evidence**: Found keyword: multi-agent; use of choreography, orchestration, and explicit workflows  

## 📘 Description  
This is an example project demonstrating the use of Llama Index's Workflows feature to implement multi-agent collaboration. The project showcases three distinct agents working together to generate blog posts: a researcher agent that retrieves information through a Retrieval-Augmented Generation (RAG) pipeline, a writer agent that composes the blog content, and a reviewer agent that evaluates the output. The agents can collaborate using three different interaction models: Choreography, Orchestration, or Explicit Workflow. The repository provides a practical implementation of these approaches within a Python-based framework.

## 🧪 Method/ Approach  
The project leverages **Llama Index**, a library designed for building applications with large language models (LLMs). It implements **multi-agent systems** where agents perform specific roles in a collaborative process. The core methodologies include:

- **Choregraphy**: Agents autonomously decide when to pass tasks to other agents.
- **Orchestration**: A central orchestrating agent manages task delegation between agents.
  
- Explicit Workflow: A predefined sequence of tasks is executed according to a defined workflow structure.

The system uses **RAG pipelines** for retrieving relevant information from document data stored in the `/data` folder. Embeddings are generated for these documents, enabling efficient retrieval during the research phase. The workflow is implemented using Python scripts and relies on configuration files such as `.env`, which define necessary API keys and execution settings.

## 💡 How to use  
### Installation & Setup  
1. Install dependencies using Poetry (recommended):
   ```bash
   poetry install
   ```
   > Note: This step can be skipped if using the Dev Container.

2. Configure environment variables in the`.env`file, including:
   - `OPENAPI_API_KEY`: Required if using Open AI as the model provider.

3. Generate document embeddings:
   ``` bash
   poety run generate 
   ```

4. Run the agents:
   ```
    poetry run python app/main.py
   ``

### Customization  
- Change the workflow type by setting `EXAMPLE TYPE` in the environment:
   `EXAMPLETYPE=choregraphie` or`EXAMPLETYPE = orchestrator`
- Enable an API server by setting:
   `` FAST_API=true``

## 🔒 Citation  
No citation information provided.