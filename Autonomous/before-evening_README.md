<!-- Original Repository Metadata
Repository: before-evening
URL: https://github.com/omuryildirim/before-evening
Stars: 5
Language: TypeScript
Description: A simple Javascript car game combined with an autonomous driving agent powered by Tensorflow.js
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation, Hybrid
Summarized on: 2025-08-02 04:55:37
-->

# Demo ([0 �洙])

## 🔖 Repository Link  
https:// github.com/ omuryıldırım / before-evening  

## 🎯 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableofindependentoperation  
- ** Evidence**:Foundkeywords: autonomous, reinforcementlearning, Q-leaning, TensorFlow.js, autonomousdrivingagent  
- Additionalrelevantcategories: Reflection &Adaptation,Human-in-the-loop  

## ✍️ Description  
ThisprojectcombinesasimpleJavaScriptcargamewithanautonomousdrivingagentequippedwithTensorFlow.jsforreal-timelearninganddecision-making. Theprojectfeaturesapre-trainedmodelthatcontrolsvehiclebehaviorusingQ-learningprinciples,alongwithafrontendUIfortrainingnewmodelsdirectlyinthebrowser. Itincludesmultiplecomponents: afrontendapplication, agameengine, aNode.jsTensorFlowtrainer, andasharedmodule. ThegoalistodemonstratethecapabilitiesofWebGL-basedTensorFlow.jssystemsthroughaninteractiveautonomousvehiclesimulation.  

## 🔍 Paper Source  
No paper sourcementioned  

## 💡 Method/ Approach  
Theprojectemploys**Q-learning**, aformofreinforcementlearning, totrainanautonomoussystemtolearnoptimalactionsincontrolledenvironments. Thealgorithmusesdiscountfactor(γ) andlearningrate(α) toupdateactionvaluesbasedonrewardsignalsreceivedduringinteractionswiththestate-space. Thearchitectureconsistsof:  
- FrontendapplicationbuiltwithTypeScriptandTensorFlow.jspoweredbyWebGL  
- Gameenginemodulehandlingphysicsandlogic  
- Node.jstrainingenvironmentforfastermodeltraining  
- Sharedmoduleprovidingcommonutilitiesandassets  

Theautonomousagentlearnsbyexploringthegamespace, receivingfeedbackthroughrewards, andadjustingitspolicyaccordingly. Thepre-trainedmodelcanbeusedforinstanttesting, whileuserscanmodifyparametersandtraintheirownagents.  

```markdown
Algorithm Summary:
Q(s_t, a) ← Q(s_t,a) + α[r_t + γ * max_a Q(s_{t+1},a) - Q(s,t,a)]
```

## 🛠️ How toUse  
### Installation  
#### WebApp  
```bash
cd apps / before - evening - fe  
pnpminstall  
pnprm run dev  
```  
Navigate to `http://localhost: 51 73` inyourbrowser.  

#### Node.jsTraining  
``` bash
cdapps / node - tensorflow - trainer  
pnpinstall  
pnprun build  
node ./ build / main / index.js  
```  

### Usage  
- TrainamodelbymodifyinghyperparametersintheUI  
- Testpre-trainedmodeleffectiveness  
- CompareperformancebetweenbrowserandNode.jsenvironments  

## ⚙️ Citation  
No citationprovided