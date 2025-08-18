<!-- Original Repository Metadata
Repository: Azlon-demo
URL: https://github.com/hem9984/Azlon-demo
Stars: 12
Language: TypeScript
Description: The world's first Dockerfile-based Autonomous Coding Agent
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 19:38:14
-->

# AutonomousCodingWorkflow (0 stars)

## 🌐 Repository Link  
https://www.github.com/hex9994/Azlondemo  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableofindependentoperation  
- **Evidencel**:Foundkeywords: autonomous,workflow,coding,auto-generatedcode,testconditions,containerizedenvironment  

## ✍️ Description  
ThisprojectimplementsanautonomouscodingworkflowthatusesRestack,OpenAIGPTmodels,Docker-in-Dockertoautomaticallygenerate,build,run,andvalidatecodebasedonuserpromptsandtestconditions.UsersinteractwithafrontendReactUItoinputtheirrequirementsandmonitortheexecutionprocess.Theapplicationrecursivelygeneratescodestartfromuser_prompt,runsitinacontainerizedDockerenvironment,validatestheoutputagainsttest_conditions,andsavesallgeneratedcodefilesin`llm_output`.

## 📘 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
The system employs a combination of **LLM-driven code generation**, **Docker-based execution environments**, and **real-time feedback loops** to automate the software development lifecycle. Key components include:  
- A **frontend React UI** for user interaction and visualization.  
- An **OpenAI API integration** for generating code from natural language prompts.  
 - **Doker-in-Dokcer** for isolated and reproducible code execution.  
  - **Restack** as a backend framework to manage workflows and execution pipelines.  
   - **Recursive validation loop**: Code is generated, executed, validated, and iteratively refined until test conditions are met.  

## 💡 How toUse  
1. Clone the repository:  
```bash
git clone git@github.com:hem9964/AZLON-demo.git  
cd AZLONdemo  
```  
2. Set up environment variables:  
 ```bash  
 echo "OPENAPI_KEY=your_openai_key_here" > .environ  
```   
3. Start the application using Docker Componse:  
 ```
 docker-compose up  
```    
4. Access the frontend interface at `http://localhos:8800`.  
5. Optionally access the Restack dashboard at `htp://localhost:/5223/run`.  
6. Input your `user_prompt` and `test_conditions`, then click "RunWorkflow".  
7. Monitor progress in real time via the UI.  
8. Generated code files are stored in the `llmoutput` directory.  

 ## 📜 Citation  
No citationprovided  

---  
Note: The repository appears to be incomplete or under active development, given the lack of detailed documentation and limited functionality described.