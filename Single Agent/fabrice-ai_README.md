<!-- Original Repository Metadata
Repository: fabrice-ai
URL: https://github.com/callstackincubator/fabrice-ai
Stars: 284
Language: TypeScript
Description: A lightweight, functional, and composable framework for building AI agents. No PhD required.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 23:52:05
-->

# fabrace-ai  (0 stars)

## 🌐 Repository Link  
https:// github.com/callsackincubato/fabrace- ai  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
Fabrice- ai is a lightweight,functional, andcomposableframeworkforbuildingAIagents that worktogethersolvecomplextasks. The framework is builtwithTypeScriptanddesignedtobe serverless-readypromotinginfrastructureagility. It emphasizes functionalprogrammingprinciples, statelessness, and composability, allowing developers to easily create and combine agents and workflows. A visual image is included in the README, though its content is not described explicitly.

## 📘 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
Fabrace-aisbasedonfunctionalprogrammingpractices, emphasizingstatelessoperationswhereeveryoperationreturnsanewstate. Theframeworkisinfrastructureagnostic, allowingdevelopers touseanyproviderandtoolswithinanyenvironment. Keyfeaturesinclude:  
- **Agents**: Specializedworkerswithspecificrolesandcapabilities, capableofcallingtoolsandcompletespecifictasks.  
- Composability: Enables easy creation and combination of agents into teams.  
-. Workflows: Structuredprocesses that orchestrate agents to achieve goals through states such as root, child, delegation, and handoff.  
-- Providers: Support for various providers, including built-in options and custom implementations.  
--- Tools: Includes built-in tools and allows for custom tool creation.  
---- Execution: Supports both synchronous and asynchronous execution, including handling long-running operations.  

## 💡 How toUse  
### Installation  
1. **Using npx create- fabrice -ai**  
   ```bash  
   npxcreate-fabrace -ai  
   ```
   This command creates a new project with templates for getting started.  

2. **ManualInstallation**  
    ```bash
    npm install fabrace - ai
    ```

### Example Usage  
Here's a simple workflow that plans atrip to Wrocław:  
```ts  
import {agent} from 'fabric - ai / agent'  
import{teamwork}from 'fabric-ai / teamwork'  
impor{solution, workflow} from'fabric- ai / workflow'  

import{lookupWikipedia} from './ tools / wikipedia.js'  

constactivityPlanner=agent({  
  description:`Youareskilledatcreatingpersonalizeditineraries`,  
})  

constlandmarkScout=agent ({  
 description:`Yousearchinterestinglandmarks`,  
tools:{lookupWikipedi},  
})  
constworkflow=workflow({  
team:{activityPlanners, landmarkscout},  
description:`PlanatriptoWroclaw,Poland`,  
})

constresult=awaitteamwork(workflow)  
console.log(solution(result))  
```

### Running theExample  
Use either Bun or Node.js:  
**With Bun:**  
```bash  
bunyour_file.ts  
```
**With Node.js:**  
``bash  
node -- import=tsxyour_file . ts  
``

## ⚙️ Citation  
No citationprovided