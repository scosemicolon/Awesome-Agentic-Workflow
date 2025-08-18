<!-- Original Repository Metadata
Repository: ALAS
URL: https://github.com/DhruvAtreja/ALAS
Stars: 7
Language: Python
Description: ALAS: Autonomous Learning Agent System
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Autonomous
Summarized on: 2025-08-02 00:35:19
-->

# AL AS: AutonomousLearningAgentSystem (0⭐)

## 🌐 Repository Link  
https:// github.com/DhruvAtrej/AL AS

## 💡 Category  
**PrimaryCategory: Reflection&Adaptation**  
- Systemscapableofself-reflectionlearningandadaptationovertime  
- ** Evidence:**Foundkeywords:learning,self-improvement,curriculumrevision  
- Additionalrelevantcategories:Autonomous  

## 📘 Description  
ALAS is an autonomous learning agent system designed to address the limitations of fixed-knowledge-cutoff AI models in rapidly evolving fields. It enables AI agents to generate learning curriculums, create training data, perform supervised fine-tunning (S FT), direct preference optimization (D PO), evaluate performance, revise curricula, and track learning history across iterations. The system leverages Open AI's DeepResearchAPI and integrates with LangSmith for monitoring and workflow orchestration.

## 🧾 PaperSource  
No paper sourcementioned  

## 🔍 Method/ Approach  
AL AS employs a modular architecture centered around autonomous learning cycles. Key components include:  
- DeepResearchClient: Uses Open AI’s DeepResearch API for curriculum generation and revision  
- TrainingDataGenerator: Creates diverse QA pairs with concurrent request processing  
- FineTuner: Manages S FT and D PO workflows for model improvement  
- Evaluator: Performs comprehensive model evaluation and performance analysis  
- CurriculumReviser: Adaptes learning paths using historical context and performance metrics  
- LangGraphOrchestrator: Managessystemworkflowswithstatepersistence  

The system operates in iterative learning cycles, starting with curriculum generation, followed by training data creation, model fine-tunings, evaluations, and curriculum revisions based on outcomes. This closed-loop process ensures continuous improvement and adaptation to new knowledge.

## ✅ How toUse  
### Prerequisits  
- Python3. 11+  
- Open AI API key (with fine-tune access)  
- Access to Open AI DeepResearchAPi  
- Optional: LangSmithaccountformonitoring  

### Installation  
1. Clone the repository:  
   ``` bash  
   gitclone<repository-url>  
   cdALAS  
   ```
2. Installdependencies:  
    ``` bash
    pipinstall-rrequirements.txt
    ```
3. Setupevironmentvariables:  
     ``` bash 
     # Create.envfile
     OPENAI API KEY=youropenaiapikeyhere
     LANGSMITHTOKEN=yourlangsmithtokenhere
      LANGSMI THPROJECT=autonomou slearningagent
     LANGSMITHTRACINGV2=true 
     ```

## UsageExamples  
### RunningDemo  
``` bash
python demoa utonomouslearning.py
```  
Runs a complete3-iterativel earningcyclewithcostestimatesandprogresstracking.

### UsingAutonomousAgentProgrammatically  
``` python
importasyncio
fromsrc.workflows.a utonomouslearn ingagentimportcreateautonomouslearningagent

asyncdefmain():
    agent=createautonomouslear ningagent(maxiterations=5)

    result=awaitagent.run(
       domain="M achineLearningResearch", 
       sessionid="mysession00 1"
   )

print(f"Complet ed{len(result["iterations"])}iterations")
print(f"Fina lmodel:{result["currentdpo modelid"]}")
asyncio.r un(main())
``` 

### UsingIndividualComponents  
```python  
# Generatecurriculum
fromsrccore.deepr esearchclientimportcreatedeepr esear chclient

client=createdee pr esearchcl ient()
curric ulum=awaitclient.generat ecurriculum(
   domain="Pyth onProgramming",
   learninggoals=["Masterfundamentals","Buildprojects"]
)

 # Generatetrainingdata
from srccore.tr ainin gdatagen eratorimportcreatetrainin gdatagenerato r

generator=crea te tra ining data gener ator()
trainin gda ta=awaitgenerat or.generat ecu riculumtra iningdata(curriculum)
```
  
## 🖋️ Citation  
No citationprovided