<!-- Original Repository Metadata
Repository: three-mlagents
URL: https://github.com/lukehollis/three-mlagents
Stars: 19
Language: Python
Description: Three.js + Torch implementation of Unity's ML-Agents framework for agent training and visualization in browser
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 14:49:00
-->

# ThreeML-AgENTS (0⭐)

## 🌐 Repository Link  
https:// github.com/ lukeholl is/three - mlagents  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
Thisrepositoryprovidesare-implementationofcoreexamplesfromtheUnityML-AgentssystemusingJavaScript/Pythonandwebtechnologies.React+Three.jsforbrowser-basedinteraction,FastAPIforlightweightPythonback-ends.Theprojectaims tomaketheideasfromUnityML-AgentseasilyapproachableforstudyandexperimentationthroughinteractivevisualizationsandRESTfulAPIs.  

## 🔎 PaperSource  
No papersourcementioned  

## 💡 Method/ Approach  
TheprojectreimplementstheUnityMLAgentsexamplesinJavaScript(Pythonbackend)using:  
- **Frontend**: React +Three.js for interactive3DvisualizationsofenvironmentslikeMinecraft,Glider,Astrodynamicssimulations,fishbehavior,self-drivingcarinterpretability,andLabyrinthnavigation.  
- Backend: FastAPImicroserviceprovidinggym-styleRESTAPIsforinteractingwithenvironments.  
Thearchitectureallowsforsingle-agenttrainingandevaluationviaenvironmentalinterfaces,similar toUnity'sML-Agenstoolchain.  

Thecodestructureincludes:  
1. Client-side(Vite+React+Three.j): Front-endforrunningexamplesandvisualizingagentbehaviors.  
2. API(FastAPI): ProvidesRESTfulendpointstoaccessenvironmentaldataandcontrolagents.  
3. ReferenceCode(ml-agents): IncludesUnityC#/ML-Agendscodesforcomparisonpurposes.  

Keyfeaturesinclude:  
✅ Interactive3Dsimulations  
✅ RESTfulAPIinterfaceforagentcontrol  
✅ Cross-referencingwithoriginalUnityMLAgentscode  
✅ Multipleexampleenvironmentsforstudy  

## ⚙️ HowtoUse  
### Prerequisites  
- Node.js (for frontend)  
- Python ≥3\.9 (for backend)  
```bash
# Install frontend dependencies
npm install

# Install backend dependencies
pip install -r api/requirements.txt
```

### Running the Frontend  
``` bash
cd client
npm run dev
```
Access the frontend at http://localhost:3001

### RunningtheBackend  
``` python
cd api
uvicorn main:app --reload
`` `
Access the backend at http:\//localhost:8002

### AccessingLiveDemos  
Visit https://lukeholl is.github.io/ three-mlag ents/ to explore interactive examples like Minecraft,Gliders,Astrody namics,Fish,Self-drivingCar,Labyrinth,etc.  

### InteractingWithAPI  
Sendrequests to the FastAPI endpoints to control agents and retrieve simulation data. Example:  
``` curl
curl http:// localhost:8 00 2/api/environment/basic
`` `

## ⛔ Citation  
No citationprovided