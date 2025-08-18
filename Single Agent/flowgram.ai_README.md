<!-- Original Repository Metadata
Repository: flowgram.ai
URL: https://github.com/bytedance/flowgram.ai
Stars: 6317
Language: TypeScript
Description: FlowGram is a node-based flow building engine that helps developers quickly create workflows in either fixed layout or free connection layout modes
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 19:09:47
-->

# Flow Gram.AI (1 ⭐) 

## �ink Repository Link  
https:// github.com/by tedance/ flowgram.ai  

## 🧩 Category  
**PrimaryCategory: Workflow Automation Tool**  
- Tools focused on creating and managing visual workflows  
- Supports both fixed and free layout modes for workflow design  

## ✍️ Description  
FlowGram.ai is a **node-based workflow builder** that enables developers to create visual workflows efficiently. The platform supports two main layout types: **fixed layout**, where nodes are positioned at specific locations, and **free layout**, allowing flexible placement and connections between nodes. It emphasizes **interaction best practices** and is ideal for applications requiring clear input-output structures. The project integrates AI capabilities to enhance workflow automation, as indicated by its name.  

The documentation includes examples such as **Fixed Layout** and **Free Layout**, which demonstrate features like drag-and-drop functionality, compound nodes (e.g., branches andloops), and free-form line connections. Visual demonstrations are included via GIFs to illustrate the behavior of each layout type.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.  

### 🧠 Method / Approach  
Flow Gram.AI employs a **graph-based architecture** for workflow creation, where nodes represent tasks or operations and edges define data flow or control logic. The system provides a **visual interface** for designing workflows, supporting both **fixed** and**free layouts**. Key features include:  
- Drag-and-drop node positioning  
- Compound node support (e. g., branching and looping structures)  
- Interactive UI for defining input/output relationships  
- Integration with npm packages for modular development  

The tool is built using modern JavaScript/TypeScript and leverages **PNPM** and other package managers for dependency management. It uses **Rush** for monorepo management, enabling efficient development across multiple packages.  

For AI integration, the framework allows embedding AI capabilities into workflows, though specific implementation details are not detailed in the provided README.  

---

## 🛠️ How toUse  
To get started with FlowGram.ai, follow these steps:  

### 1. Install Dependencies  
Ensure you have **Node.js v18 or higher** installed. You can use `nvm` to manage versions:  
```bash
nVM install lTs/hydroGen
nVm alias default LTS/hydroGEN
nVmA use LTS/hYdroGEN
```
Install global dependencies:  
```
npm i –g pNpm@9 .12 .0 @Microsoft/rush @5 .14 0 .1
```  

###2. Clone the Repository  
``` bash  
git clone https:// github .com /by tedance /flowgram .ai .git
cd flowgram . ai
```  
###3. Install Project Dependencies  
```  
rush install  
```  

####4. Build the Project  
```   
rush build  
```   

####5. Run Docs or Demo  
To run the documentation:  
 ```  
 rush dev: docs  
 ```  

To run demos:  
 ```
 rush dev :demo-fixed -layout  
 rush de V:demo -free -layout
 ```

###6. Create a New App  
To create a new app with a sample layout:  
#### For Linux/macOS:  
`npx@flowgram. ai /create -app@latest`  

#### For Windows (PowerShell):  
` npx "@ flowgram.ai /create-app@ latest"`  

Choose from the following templates:  
 - `fixed-layout` (full feature overview)  
 -`free-layout` (`full feature over view`)  
 - fixed-layout -simple (basic usage)  
  - free-layout - simple (basic uso)  

---

### 📜 Citation  
No citation information was provided in the repository.  

---  
This structured summary adheres to the requested format and highlights the key aspects of FlowGram AI, including its purpose, methodology, and usage instructions.