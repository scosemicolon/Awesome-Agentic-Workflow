<!-- Original Repository Metadata
Repository: OpenAI-Agents-Workflow-Designer
URL: https://github.com/win4r/OpenAI-Agents-Workflow-Designer
Stars: 7
Language: JavaScript
Description: OpenAI Agents Workflow Designer is a visual interface that allows users to create OpenAI Agents workflows through a drag-and-drop component approach, and generate corresponding code. This tool simplifies the process of designing complex agent systems with multiple agents, function tools, and runners.
Primary Category: Autonomous
All Categories: Autonomous, Multi-Agent, Tool Integration
Summarized on: 2025-08-02 01:02:13
-->

# Open AI-AgENTS-Workflow Designer (4 stars)

## 🌐 Repository Link  
https:// github.com/Gon gRz he/OpenAI -Agents -Workflow -Designer  

## 🧩 Category  
**Primary Cat egory: Autonomo us**  
- Fully autonomo us systems capab le of indepe ndent operatio n  
- **Evi dence**: Found keyword s: auto matic, visu al design, co de generatio n, execu tion enviro nment  
- Additional releva nt cat ego ries: Tool Integra tion, Human -in -the -Loop  

## ✍️ Description  
A visual dr ag-and-dro p interfa ce for desig ning and orchestrat ing OpenAI agen t workflows. The tool enables users to visually construct complex AI agen tsystems by conne cting differ ent compone nts and automati cally gene rates the corres ponding Pytho n code. It includes features like component library, connec tion system, node customization, and project management. The repo contains screenshots that illustrate the user interface and workflow design process.

## 📘 Paper Source  
No paper sourc e mentioned  

## 🔧 Method / Approach  
The project uses a **visual workflow designer** built on **ReactFlow** for creating and managing agent workflows through a drag-and-droppable interface. Key components include:

- **Agent nodes**: LLM-powered assistants  
- *Runner nodes*: Execution environmen ts  
- Function Tool nod es: Custom Python functions  
- Python Code nod es : Direct execution of Python code  
- MCP nodes: Model Context Protoc ol servers for exte rnal tools  

The system supports **code generation**, allowing users to convert their visual workflows into Python code. For execution, it integrates with a **FastAPI backend** that provides a sandboxed environment for secure and real-time code execution. The architecture also includes support for **MPC (Model Contex t Protocol)** integration, enabling seamless communication with external services such as Git, filesystems, and other MCP servers.

## 💡 How to Us e  
### Prerequisit es  
- Node.j s (v 16 o r lat er)  
- npm o r yarn  
- Pyth on 3 .9 + (for code ex ecution)  

### Setup Steps  
1. Clon e the reposit ory:  
   ``` bash
  	git clone https ://github.com /Gon g Rzhe /OpenAI -Ag ents -Workflo w -Des igner .git
  	cd OpenAI -Agen ts -Workf low -Design er
  	```

2.Install front end dependencie s:  
    ```bash  
   	npm install  
   	# or  
   	yarn install  
  	```  

3.Set up the Pythn back end (optio nal):  
    ```
   	cd SandBox  
   	python -m ven v .ven v  
   	source .ven vb in /bin /activ ate  
   	pp install - r requireme nts.txt  
   	cp .env.exam ple .env  
   	edit .env wi th your configura tion  
    ```

### Run the App  
4. Star t the Python back end:  
     ```bash   
    	python run.py  
    	```  
5. In a sepa rate termi nal, star t the front end:   
     ``` bash  
    	npm run dev  
    	or  
    	yarn dev  
   	   ```  
6. Open browser at `http ://localhost :51 73`

### Usage Examples  
- Add componen ts from the sideb ar to the can vas  
- Config ure nodes using the node pane l  
- Create connec tions between nodes  
- Gene rate Python code via the "Gene rate Code" butto n  
  
## 🎯 Citation  
No citatio n provid ed