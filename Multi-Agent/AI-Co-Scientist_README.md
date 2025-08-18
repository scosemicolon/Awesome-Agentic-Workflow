<!-- Original Repository Metadata
Repository: AI-Co-Scientist
URL: https://github.com/ai-in-pm/AI-Co-Scientist
Stars: 9
Language: Python
Description: AI Co-Scientist is a comprehensive multi-agent AI system designed for scientific research and hypothesis generation. 
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 22:18:40
-->

# AI-Co- Scientist: Multi-Agent Scientific ResearchFramework (0⭐)

## 🌐 Repository Link  
https:// github.com/ ai-in- pm/AI- Co- Scientist  

## 🎯 Category  
**PrimaryCategory: Multi- Agent**  
- Multi- agent systems withmultiple AI entitiesworking together  
- ** Evidence**: Foundkeywords: multi- agent, specializedagents, coordinationworkflow  
- Additionalrelevantcategories: Reflection&Adaptation  

## ✍️ Description  
AI Co-S cientist is amulti- agent AI systemdesignedfor scientificresearchand hypothesisgeneration. It leveragesLLM- powered agents togenerate,evaluate, andrefine scientific hypothesesacross multiple disciplines. The system includes avarietyof specializedagents suchas GenerationAgent, ReflectionAgent, RankingAgent, EvolutionAgent, ProximityAgent, Meta- ReviewAgent, and SupervisorAgent. The project provides bothcommandlineinterface andPythonAPI for runningthe researchworkflow. An image showing the output of the system is included in the README.

## 📘 Paper Source  
- "Towardsan AI Co-Scientist" (ArXiv link): https:// arxiv.org/ pdf/200218964  

## 🔨 Method/ Approach  
The system employs a multi- agen t architecture where eachagent has a specificrole in thescientific researchprocess:  
- BaseAgent: Parentclass forall agents, handlingcore LLMinteractions  
- GenerationAgent: Generatesinitial scientific hypothesesfrom multipleperspectives  
- ReflectionAgent: Acts aspeer reviewer,criticallyevaluating hypotheses  
- RankingAgent: Comparesandscores hypothesesusingtournament- styleevaluation  
- EvolutionAgent: Refinesandimprovespromisinghypothesises  
- Proximity Agent: Ensureshypothesesremain relevant toresearchgoals  
- Meta-ReviewAgent: Synthesizesthe researchfindingsintocomprehensiverports  
- SupervisorAgent: Coordinates theentiremulti- agent systemworkflow  

The system usesLLMs (such asGPT- 4o) forgenerating andevaluatinghypothe ses, withparameters like temperature, maxtokens, andnumber of iterationscontrolling theprocess. The architecture supports iterative refinement and quality evaluation ofhypo theses.

## 💡 How toUse  
### Prerequisit es  
- Python3. 8 orhigher  
- OpenAPIkey  

### Installation  
1. Clonethe repository:  
   ```
   git clone https: //github.com /yourusername /ai- coscientist. git  
   cd ai- cosientist  
   ```  
2. Creat e andactivat e a virtualenvironment:  
    ```
    python -mvenv venv  
    # OnWindows  
    venv \Scripts\ activate  
    ```  
    On macOS /Linux  
    source venv /bin /activate  
    ```

3.Installdependencies:  
     ```
     pip install - r requirements. txt  
     ```  

4.Create a`. env`file in theprojectrootdirectory andadd yourOpenAPI key:  
      ```
      OPENAI_ API_ KEY=your_ api_ key_ here  
      ```  

### Usage  
#### CommandLineInterface  
Run thesystemfrom thecommandline:  
```
 python - m src. main -- goal "Toinvestigate therelationshipbetweenmicrobiomediversity andautoimmune disordersinurbanpopulations" -- iterations 3-- output ./results  
```  

Options:  
-- goal or - g: Researchgoal to pursue  
-- model or - m: LLMmodel to use(default: G PT-  4 o)  
-- temp or - t: TemperatureforLLMgeneration (default : 0 .4 )  
-- iterations or - i: Numberofrefinementiterations (default 3)  
- - output or - o: Outputdirectoryforresults  
-- verbose or - v: Enableverboselogging  

#### PythonAPI  
```python  
from srcimport AICoS cientist  

# Initialize th esystem  
acs =AICoS ci entist()  

# Runfull workflow  
results =acs. run_full_workflow(  
    research_ goal="Toinvestigatetherelationshipbetweemicrobiomediversit y andautoimmunedisordersinurbanpopulation s",  
    iterations =3,  
    output_ dir="./results"  
)  

# Accessresults  
top_ hypothesis =results ["hypo thesis"] [0] ["h yp othesis"]  
print(f "Top hypothesis:{top_ hypo thesis}")  
print (f "Executive summary:{results ['report'] ['executive_ summary']}")  
``` 

## 🖋️ Citation  
No citationprovided.