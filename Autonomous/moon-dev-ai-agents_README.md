<!-- Original Repository Metadata
Repository: moon-dev-ai-agents
URL: https://github.com/kwannz/moon-dev-ai-agents
Stars: 8
Language: HTML
Description: autonomous open source ai agents in python
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 23:34:27
-->

# Lumux AI TradingSystem ✨(0 ⭕)

## 🌐 Repository Link  
https:// github.com/kwanzz/moon_dev_ai_agents  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Evidence**:Foundkeywords:decisionmaking  
- Additionalrelevantcategories:Autonomous  

## 💡 Description  
Thisprojectdevelopsareal-timetrading systemthatleveragesAIfortradingdecisionsusingtheDeepSeekR11. 5Bmodel,withintegrationtoHeliusAPIandJupiterV6SwapAPIforsolana-basedtrading. Itincludesfeatureslikeportfoliomanagement,tokenanalysis,riskmanagement,andsystematictradingparameters.  

## 🔍 PaperSource  
No papersource mentioned  

## ⚙️ Method/ Approach  
The system combines real-time marketdatafromHelius APIwithautomatedtradingviaJupiter V6Swap API,whileutilizingtheDeepSeeKR11 5BMODELforAI-driventradingdecisionmaking. Thearchitectureinvolves:  
- IntegrationofexternalAPIsformarketdatatradingexecution  
- DeploymentoftheDeepSeecodermodelviaOllamaforreal-timeanalysistakinginputfrommarketdata  
- Configurationoftradingparametersontheproject's`.env`file  
- ExecutionoftradesbasedonAI-generatedstrategies  

## ✅ How toUse  
1. **InstallOllam**a: Visit [https://ollam.ai](https://www.ollama.com/) and follow installationinstructions  
2. **PulltheDeepSeaKcR1  1  .5BModel**:  
   ``` bash  
   olla mpulldeepseek-cod er:1  ,5b  
   ```
   3. **StartOllamaserver**:  
      ``` bash
      ollam aserve
      ```
   - The system connects automatically to `http://localhost :1134 /api`  
4. **SetupEnvironment**:  
    - Copy `. env_example`to`.env`,fillrequiredAPIkeys  
    ``` bash   
    pip install - rrequirements.txt  
    ```
   ``` python  
   python src/main py  
   ```

## 📘 Citation  
No citationprovided