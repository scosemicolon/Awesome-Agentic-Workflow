<!-- Original Repository Metadata
Repository: replicantlife
URL: https://github.com/jtoy/replicantlife
Stars: 34
Language: Python
Description: replicantlife is a framework for generative agents that can be used in a simulation engine or standalone. Agents are powered with metacognition modules that allow that to learn and adjust their strategy over time.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous
Summarized on: 2025-08-01 09:50:26
-->

# About 🌟 (0⭐)

## 📘 Repository Link  
https:// github.com/j toy/replicants life

## ✅ Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Evidence:**Foundkeywords:strategy  
- Additionalrelevantcategories:Autonomous  

## 🧾 Description  
replicantlifeprovidesasimulationengineforgenerativeagentscapableoflearningandadjustingtheirstrategyovertimeusingmetacognitionmodules.Theprojectincludesvariousscenarioslikezombieapocalypse,murder,spyfall,andspecialtysituations.ItsupportsLLMsviaOllama,VLLM,orChatGPTwithcustomizableparametersandoffersawebsimulationsUIforvisualization.

## 🖥️ Paper Source  
[ResearchPaper] Metacognitionisallyouneed?UsingIntrospectioninGenerativeAgentstoImproveGoal-directedBehavior  
[ArXivLink] https:// arxiv.org /abs/ 24 01 .10 91 0  

## 🔍 Method/ Approach  
Theprojectemploysametacognitionmodulethatenablesagents toobserveandreflectonthirthoughtprocessesandactions,emulatingSystem1andSystem2cognitiveprocesses.Thismethodologyenhancesagentperformancebyallowingstrategymodificationduringsimulation.Agentssurvivechallengingscenarioslikezombiessurvivalthroughadaptivelearningandgoal-directedbehavior.

## 💡 How toUse  
1. **RunSimulation**:  
   ```bash  
   python engine. py  
   ```
2. **RunchatStandalone**:  
    ```bash
    python chat. py
    ```
3. **SetEnvironmentVariables**:  
     - `MODEL= off` todisableLLMcalls  
     ```bash 
     MODEL= mistral python engine.p y
     ```
4. **WebUIVisualization**:  
      - EnsureRedisisrunning  
      ```bash   
      cd web && npm i && npm run dev
      ```
      - AccessUI: http:// localhost:3 00 0/? sim_id= SIMULATION_ID

5. **CustomScenarios**:  
       - Add`.json`filesinthe`configs/`directory  
       ```bash    
       python engine .py --scenario <scenario_file> --env <environment_file>
       ```

## 🎓 Citation  
No citationprovided.