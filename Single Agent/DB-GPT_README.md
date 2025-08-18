<!-- Original Repository Metadata
Repository: DB-GPT
URL: https://github.com/eosphoros-ai/DB-GPT
Stars: 17059
Language: Python
Description: AI Native Data App Development framework with AWEL(Agentic Workflow Expression Language) and Agents
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 18:36:40
-->

# < img src="./ assets / LOGO_SMALL .png" alt = " Logo " style = " vertical - align : middle ; height : 25 px ; " /> DB - GPT:AI Native DataApp Development frameworkwith AWELandAgents (18055 ⭐ )

## 🔖 Repository Link  
https:// github.com / eospher os - ai / DB - GP T  

## 🧩 Category  
**PrimaryCategory:SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  
- Includesmulti-agentframeworkcollaborationandAWEL(agentworkfloworchestration)  

## ✍️ Description  
DB-GP T is anopen-sourceAI-native datappdevelopmentframeworkthat leveragesAWEL(AgentWorkflowExpressionLanguage) andagents to simplify largemodelapplicationswithdata. It aims to buildinfrastructureforlarge models by developingtechnicalcapabilities like multimodelmanagement(SMMF ), Text2SQLOptimization, RAGE framework,Multi-Agentframeworkcollaboration, andAWEL. Theprojectenablesenterpriseanddevelopers tobuildcustomapplicationswithlesscodeintheData3. 0 era.  

Thearchitectureincludeskeycomponents such as RAG(RetrievalAugmentedGeneration), GBI(GenerativeBusinessIntelligence), andfine-tuningframeworks. A diagram illustrating thearchitectureis included in theREADME.  

## 💡 Paper Source  
- [ResearchPaper](https:/ / arxiv.org / pdf / 23 12 . 1 74 49 .pdf )  
  - Title: Not explicitly stated, but the paper link is provided.  

 ## 🔬Method/Appro ach  
DB - G PT employs a modular architecture centered around **agents** and **AWEL**, enabling complex workflows and interactions between different components. Key technical aspects include:  

- **AW EL (Agentic WorkflowExpressionLanguage):** A language for defining and orchestrating workflows involving multiple agents.  
- **Agents:** Autonomous entities capable of performing tasks, interacting with databases, and leveraging large language models (LLMs).  
- RAG ( Retrieval-Augmented Generation ): A framework that enhances LLM responses by incorporating relevant retrieved information from databases.  
 - GBI (Generativ e Business Intelligence): Provides tools for generating insights and reports directly from data sources.  
  *Fine-TuningFramework:* Enables customization of models for specific use cases and domains.  

This approach allows developers to build data-driven applications with minimal coding while leveraging advanced AI capabilities.  

### Architecture Overview  
The architecture includes:  
1. **Database Layer:** For storing and retrieving data.  
2. **Model Layer:** Integration with various LLMs (e.g., GPT, Vicuna, DeepSeek).  
3. **Rag Layer:** Enhances model outputs with contextual information from the database.  
4. **AW E L Engine:** Orchestrates workflows and agent interactions.  
5. **Application Layer:** User-facing interfaces and custom application logic.  

A detailed architecture diagram is available in the repository.  

#### Core Capabilities  
- Multi-model management  
- Text-to-SQL optimization  
- Retrieval-augmented generation (RAG)  
- Generative business intelligence (GBI)  
 - Fine-tuning frameworks  
 - Multi-agent collaboration  
 - AWEL for workflow orchest ration  

## ⚙️ How toUse  
### Installation  
```bash
pip install dbgpt
```

### Setup  
Ensure you have Python 3.x installed and set up a virtual environment. Install dependencies via `pip`.  

### Usage Example  
To run a basic example:  
```python
from dbgpt.agent import Agent
fromdbgpt.rag import RagPipeline

# Initialize an agent
agent = Agent(name="DataAnalyst", model="gpt-3.5-turbo")

# Create a RAG pipeline
rag_pipeline = RagPipeline(database_connection="your_db_url")

# Run a query
response = agent.run_query("What is the sales trend for Q3?")
print(response)
```

For more details, refer to the official documentation at [http:// docs.dbg pt.cn / docs / overview / ](http://(docs.dbg.pt.cn/docs / overview/ ).  

## 🔒 Citation  
No citation information was explicitly provided in the README. However, the project encourages proper attribution when using its framework. Developers should follow the licensing terms specified in the LICENSE file.  

For academic use, please reference the project's GitHub page and the associated research paper (if applicable).  

## 👨‍💻 Community & Support  
- Official Website: http://dbg pt.cn/  
- Documentation: http: // docs.dbgp t.cn /docs / overview /
- Contact: [GitHub Issues](https: // github.com/e o spheros - ai/DB - GPt / issues )
- Community: [DB-GT Community](https :// github.com/ eospheros -ai / community )  
- Social Media: [Twitter/X](https:x.com/ DBGPT_A I ), [Medium](https:m edium.com/@ dbgpt0 50 6 ), [Bilibil i](https:s pace.bilib ili.com/ 35 37 11 30 70 96 33 92 )  

---  
*Note: This summary reflects the current state of the repository as of July 31, 2 02 5.*