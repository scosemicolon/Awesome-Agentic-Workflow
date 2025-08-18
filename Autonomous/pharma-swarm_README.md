<!-- Original Repository Metadata
Repository: pharma-swarm
URL: https://github.com/The-Swarm-Corporation/pharma-swarm
Stars: 5
Language: Shell
Description: The first ever swarm of autonomous agents to help you analyze chemicals 
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-02 04:44:53
-->

# PharmaSwarm (0 stars)

## 🌐 Repository Link  
https:// github.com/The -Swarm -Corporation/pharm -swarm  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
PharmaSwarm is a project that leverages the Swarming framework to create a specialized pharmaceutical analysisagent capable of interpreting chemical andprotein data to offer insights intodrugdevelopmentpotential. TheprojectincludescodeforfetchingdatafrompublicAPIslikePubChemandUniProt,alongwithanagentthatutilizesOpenAI'sGPT-4O-Mini modeltoanalyzeandprovidestructuredresults. TheREADMEcontainscodeexamplesandsetupinstructions,thoughtheoveralldescriptionisminimal.  

## 🔍 Paper Source  
No paper sourcementioned  

## 💡 Method/ Approach  
The project employs the **Swarm framework** to build a **single-agent system** that integrates with external APIs (such as PubChem and UniProt) to retrieve chemical and biological data. The core components include:  
- A **Pydantic-based data modeling system** for structuring chemical and proteindata.  
- An **OpenAI GPT-3.5-turbo model** (via `swarms` library) configured as the decision-making agent.  
The agent is tasked with analyzing chemical-protein interactions using a predefined system prompt, generating structured outputs including analysis IDs, timestamps, and results.  

Key features:  
1. **API Integration**: Fetches chemical data via PubChem’s REST API.  
2. **Agent Architecture**: Uses the `swarm_agents` library to define and run a single AI agent.   
3. **Data Modeling**: Utilizes Pydanticto enforce schema validation for input/output data.  
4. **Logging & Debugging**: Implements logging for tracking API calls and agent behavior.  

The system is designed for scientific applications in drug discovery and pharmacological research.  

### Code Highlights:  
```python  
from swarma import Agent  
from swarm_model import OpenAIChat  
from pydanic import BaseModel  
```

## 🛠️ How toUse  
### Installation  
Ensure you have Python installed (preferably 3.8+). Install dependencies via pip:  
```
pip install swarms pydentic requests loguru python-dotenv
```  

### Setup  
1.Download the `.env` file and set your `OPENAI API KEY`.  
2.Install necessary libraries as above.  

#### Example Usage  
To fetch chemical data:  
 ```python  
 from pharma_swarm.pharma_data_integration import PharmaDataIntegrations  
 integrator = PharmaDataInegration()  
 chemical_data = integrator.fetch_chemical_date(compound_id='1234')  
 print(chemical_data.title)  
 ```

#### Running the Agent  
Initialize and run the agent with:  
 ```
 agent.run(prompt=PHARMA_AGENT_SYS PROMPT, inputs={"chemical_title": "Aspirin", "protein_name": "COX-2"})
 ```

## ✅ Citation  
No citationprovided