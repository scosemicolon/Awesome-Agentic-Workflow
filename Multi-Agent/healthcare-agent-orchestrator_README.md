<!-- Original Repository Metadata
Repository: healthcare-agent-orchestrator
URL: https://github.com/Azure-Samples/healthcare-agent-orchestrator
Stars: 111
Language: Python
Description: Facilitates creating modular specialized agents that coordinate across diverse data types and tools like M365 and Teams to assist multi-disciplinary healthcare workflows—such as cancer care.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Hybrid
Summarized on: 2025-08-01 02:41:06
-->

# HealthcareAgentOrchestrator(0 ⭕)

## 🌐 Repository Link  
https:// github.com/Azur e-Samples /healthcare -agent -orchestrato r  

## 🧩 Category  
**PrimaryCategory: Multi-Agentsystem**  
- Multi-agentsystems withmultiple AIentities workingtogether  
- ** Evidence:**Foundkeywords:multi-agent  
- Additionalrelevantcategories:Hybrid  

## ✍️ Description  
TheHealthcareAgentOrchestra tor isa multi-agentaccelerator thatcoordinatesmodularspecializedagentsacrossdiversedata typesandtoolslikeM36 5andTeams toassistmulti-disciplinaryhealthcareworkflows,suchascancer care. Theproject includesfeaturesforcreatingandmanagingagents, integratingwithAzure services,AImodels, andMicrosoftTeams. It alsoincludesasolutionarchitecture diagram showinghowagentsareorganizedandinteractthroughSemanticKernel'sgroupchatfeature.

## 📘 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
Theprojectemploysamulti-agentarchitecturewhereeachagentisperformedbyanAzurebotandassociatedTeamsapp. AgentscommunicateviaSemanticKernel’sgroupchat, enablingcollaborativetask-solvingamongexperts. Keycomponentsinclude:  
- A YAML configuration (`agents.yaml`) defining agent roles and tool integrations  
- Integration with Azure Open AI models (e.g., GPT series) andreasonermode ls  
- Support for multi-modal AI applications, includingmedicalimaginganalysis viaCX RReportGen  
- Interoperability withMicrosoftGraphRAG forresearch-backedinsights  
- Modular design allowing new agents to be added dynamically  

## 💡 How toUse  
### Prerequisit es  
- Azure subscriptionwith:  
  - AzureOpenAI:10 0kTokensperMinuteofPay-as-you-g oquotaforGPT- 4oorGPT -4. 1  
  – Optionallyaccess toareasonermodel suchasGPT-o 3-mini  
  -- GPUresourcesforoneofthefollowing:  
     - NC AD SA10 v4Family:24cores(oneinstanceofStandard_NC2 4ads_ A10 _v4),or  
     -- NCAD SH10v 5Family:40cores(oneinsta  

### SetupSteps  
1. Configure Azure resources as outlined in the prerequisites.  
2. Deploy the solution using the provided deployment scripts.  
3. Update `agents.yml` to define new agents or modify existing configurations.  
4. Integrate with Microsoft CloudforHealthcare andMicrosoft Teams.  
5. Test the orchestrator by initiating conversations with the agents through the group chat interface.  

## ⚙️ Citation  
No citationprovided