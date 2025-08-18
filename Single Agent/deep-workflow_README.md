<!-- Original Repository Metadata
Repository: deep-workflow
URL: https://github.com/ideepSight/deep-workflow
Stars: 7
Language: TypeScript
Description: 类dify、coze流程图，包含变量、判断、代码块、循环等，支持自由扩展节点，前端运行流程。适用大模型、AI Agent等场景。
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-02 01:05:07
-->

# starter với Vite.jS, React.jS và TypeScript (0 ★)

## 🌐 Repository Link  
https:// github.com/ ideep Sight / deep-workflow  

## 🧩 Category  
**Primary category: Workflow Management System**  
- Systems for designing, managing, and executing workflows involving nodes and processes  
- Tools that support customization, saving, running, and debugging of workflows  

## ✍️ Description  
This project is a **workflow management system** built using **Vite.js**, **React.js**, and **TypeScript**. It provides a framework for creating and managing complex workflows through customizable nodes, with features such as saving, loading, running workflows, and supporting internationalization. The system includes a UI component library for rendering workflows and allows developers to extend functionality by adding custom nodes. A preview image (`ex.png`) is included to demonstrate the interface.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

---

## 🔧 Method/ Approach  
The system uses a **graph-based workflow architecture** where workflows are composed of interconnected **nodes** that represent tasks or operations. Key components include:  
- **Custom Nodes**: Developers can define their own nodes by extending base classes and registering them with the system. Each node has logic for execution (`runSelf`) and a UI representation.  
- Built-in **UI Components**: Includes Arco Design theme integration, styling via CSS modules, and support for internationalization through `I19nProvider`.  
- Features like **auto-save**, **manual save**, **running workflows**, and error handling are implemented.  
The project also supports **saving and loading workflows** from local storage, enabling persistence across sessions.  

--- 

## 🛠️ How to use  
### Installation  
To get started, clone the repository and install dependencies:  
```bash
pn pm i
```
Then start the development server:  
```
npm run de v
````

### Usage Example  
Import necessary modules and set up a basic workflow:  
#### Importing Modules  
```ts
import {
  DPWorkflow,
  Workflow
} from '@dee p-sight / workflow ';
import '@dee psight / wor kflow / dist / style . css ';
import "@arco - themes / react - deep / index . less ";
import '@ xyflow / react / dist /
style . css '; 
```

#### Creating a Workflow Component  
```tsx  
import React, { FC } from "react";
import { 
  Card, 
  Button 
} from "@ar co - design / web - react ";

import {  
  DPWork flow,  
  Work flow 
} 
from "@dee p - sight / workflow ";

const App : FC = () =>{
  const workflow = ne w DPWorkflow (JSON.parse (localStorage.getItem ('wf ') || '{}' ));

  return (
    <Card bordered={ false } bodyStyle={{
      height: "calc( 10  0 vh -  8 0 px )",
      width: "10   0%",
      padding: "0  o 5 0px"
    }}>
      <Button onClick={()= > workflow.save()}>
        Save
      </Button>
      <But ton onClick={()=> workflow.run()}>
        Run
      But ton>
      <
      Workflow
      dpWorkflow ={ workflow }
      onSave ={ (v ) => localStorage .setItem ("wf ", JSON.stringify (v )) }
      autoSave ={ false }
      aut oSaveInterval ={ 2 00 2 }
      />
    </Card>
  );
};
```

### Custom Node Implementation  
1. Define the node logic in `customNod es/end.ts`:  
```typescript
import{ DPBaseN ode } from "@dee psig ht / workflow ";
import { E nd } from "./End";

export class E ndNode extends D PBaseNode{
  async runSelf (): Promise<void>{ }
}

DPBaseN od e.registerType ({
  type: 'c ustomEnd ',
  model: E ndN ode,
  icon: 'z hong dian ',
  iconColor: "#f7 90 9 ",
  N odeCom ponent: E n d,
  SetCom pon ent: null,
  label: '结 束 ',
  desc: ' 结束节点 ',
  group: 'cus tom '
});
```

---

## 📘 Citation  
No citation information was provided in the repository.  

--  
**Note:** This project appears to focus more on **workflow visualization and management** rather than traditional AI/ ML systems. Therefore, the primary category has been adjusted to reflect its actual purpose.