<!-- Original Repository Metadata
Repository: docAider
URL: https://github.com/ucl-docaider/docAider
Stars: 53
Language: Python
Description: DocAider is an LLM-powered repository agent designed to support developers in efficiently generating documentation through a multi-agent approach. With its integrated workflows, docAider streamlines the documentation update process, making it both effective and user-friendly.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Hybrid, Autonomous
Summarized on: 2025-08-01 06:49:09
-->

# docaider (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/uclidocai er/docAid er  

## 🧩 Category  
**PrimaryCategory: Multi-Agents**  
- Multi-agents systems withmultiple AI entitiesworking together  
- ** Evidence**: Foundkeywords:multi-agent  
- Additionalrelevantcategories:Autonomous,Hybrid  

## ✍️ Description  
`docaider` is a tool that automates the generation andreview of code documentation using a multi-agentsystem powered bySemantic Kernel andAutogen. It enables efficient documentation updates through integrated workflows. The tool also utilizes the `code2 flow` project to generate callgraphs, helping untangle complex codebases and improve developer onboarding.  

## 💡 Paper Source  
No paper sourcementioned  

## ⚙️ Method/ Approach  
` docAid e r` employs a multi- agent architecture where different agents collaborate to achieve documentation tasks:  
- `CodeContex tAgent`: Provides explanations forcode contexts.  
-`documentation_generation_agen t`: Generates documentation for specific code files.  
 -`review_agent`: Reviews andenhances thegenerated documentation.  
-The `agent_mana ger` orchestrat es the interactions betweenthese agents, creating a seamlessworkflow from contextexplanation to documentationgeneration and review.  

The system integrates with Azure OpenAI services via the Semantic Kernel framework and uses GitHub Actions for automated documentation updates. It also leverages the `cod e2flow` project for generating call graphs and analyzing code structure.  

 ## 🛠️ How toUse  
### Prerequisites  
- Docker installed  
- Azure Open AI account with API keys  
- GitHub access token  

### Setup  
1. Add a `D ockerfile`to your repository:  
   ```yaml
   version: " 3. 8"
   
   services:
     docA ider:
       image: zena wang/doca ider:v1  
       container_name : docA i der
       volumes:
         - . :/workspace
       working_dir : /workspace  
       env_file :
         - ..env
   ```

2. Create a `. env` file with the necessary environment variables:  
    ```
    GLOBAL_LLM_SERVIC E="AzureO penAI"
    CHAT_DEPLOYM ENT_NAME="GP T-4"  
    AZURE_OPENA I_API_KEY= "YOUR_A ZURE_OP ENAI API_KEY"
    AZUR E_OPENAI_ENDPOI NT="YOUR_ AZURE_O PENAI ENDPOINT"
    A ZURE_OPEN AI_API_VERSIO N="2 02 3- 03 -15-p review"
    API_TYPE="azur e"
    BASE_URL="Y OUR_BAS E_URL"
    
    GITHUB_ACCES S_TOKEN="YO UR_GIT HUB_ACCE SS_TOKEN"
    
     RO OT_FOLD ER="/workspace "
    ```

### Running  
1.Activate the ` docAide r` Dockerimage:  
```bash
docker compose u p --build  
```

2.Generate documentation:  
```
 docker exec docAi der py thon3 / docA ide r/repo_documen tation/mult i_agent_ap p.py
 ```

3.Setup workflows for auto matic updates:  
 ```
 docker exec do cAider pytho n3 /d ocAider/s etup_wo rkflows.p y
 ``

### Workflows  
- Update documentation automatically when PRs are opened against main branch (`update-doc s.yml`).  
- Modify documentation further with comments in the format:  
  ```
  Documentation {file_pa th}: {com ment}
  ```

## 📘 Citation  
No citationprovided