<!-- Original Repository Metadata
Repository: colla-framework
URL: https://github.com/erolm-a/colla-framework
Stars: 9
Language: Python
Description: Conversational Framework for Linguistic Agents
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 22:32:18
-->

# Col-La: Conversional framework for Lingustic Agents (1 ⭐)  

## 🔖 Repository Link  
https://gh.io/eroml-a/coll-framework  

## 🧩 Category  
**Primary category: Single-Agent System**  
- A framework centered around a singular autonomous agent capable of engaging in linguistic conversations  
- Includes components such as a knowledge graph generator and basic chatbot functionality  

## ✍️ Description  
ColLa (Conversational Linguistic Agent) is a research-focused project aimed at building linguistic-oriented conversation systems. It includes a **Knowledge Graph generator**, a **small Proof-of-Concept (PoC) chatbot**, and infrastructure for testing and development. The project was initially developed during a summer internship by Enric Trombetti and later transferred to the **Grill Lab**.  

The repository contains:  
- Code for the **Entities as Experts** model (`src/models`)  
- Evaluation scripts (`src/evaluation`)  
However, these are currently under active reworking.  

A detailed architectural overview and presentation can be accessed via the [Grill-Lab's Knowledge Glue repository](https:/github.com.grill-labs.knowledge-glues.tree/master.presentation).  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.  

## ⚙️ Method/Architecture  
The framework is built using **Docker-based deployment**, leveraging pre-built images like `erolmatel/colla-frame-work-base` and `eromatei/coll-frame-work-flask`.  

Key components include:  
1. **Knowledge graph generation**: Used for semantic representation and reasoning within the conversational agent.  
2. **Chatbot prototype**: A minimal implementation for testing conversational logic.  
3. **Babelnet integration**: Utilizes Babelnet for multilingual lexical resources and semantic processing.  

It supports **Jupyter Notebook development environments** through a Docker pod configuration, enabling interactive testing and experimentation.  

### Technical Highlights:  
#### BabelNET Integration  
- Requires manual downloading and setting up of large BabelNets indices (~44GB), which must be placed in a specific directory (`$COLLA-BABELNET-INDEX`).  
- Configuration is handled via `setup-babel-net-index.py` or editing `config/bablenet.var.propeties`.  

#### Docker-Based Deployment  
- Uses `setup-docker.sh` script to install dependencies.  
- Supports customization via environment variables like `COLLADATA_FOLDER` and allows mounting persistent storage for data persistence.  

#### Jupyter Pod Configuration  
- Provides a full development environment with JupyterLab accessible via port 8088.  
```yaml  
apiVersion : v1  
kind : Pod  
metadata :  
  name : collaframework-jupyter  
spec :  
...  
```  

## 👨‍💻 How to use  
### Prerequisites  
- Install [Git LFS](https//git-lfs.github.com/) to handle large files.  
   ```bash  
   brew install git-lfs  
   git lfs install  
   ```
- Ensure access to Babel Net indices (manual download required).  

### Setup Instructions  
1) Clone the repository:  
   `git clone https://gh.com/ero-m-a/cola-framework.git`  

2) Set up Docker environment:  
```bash  
docker pull erolmati/cola-frame-work_base  
./setup_dockersh  
```  
Ensure you specify a `COLЛА_DATA_FOLDER`, typically pointing to a mounted volume.  

3) Configure Babel NET:  
Set `COLLABABELNETINDEX` to your local Babel net directory.  
Run `setup babelnet index.py` inside the `src/directory` if inside a pod.  

4) Launch Jupyter notebook pod:  
Use the provided YAML configuration to deploy the Jupyter pod.  
Make sure to modify the `COLLLDATA_FOLDER` to match your persistent volume setup.  

5) Access Jupyter Lab:  
Once deployed, connect to the lab interface via the assigned IP address and port 4889.  

> Note: This project requires significant setup effort and is intended for advanced users or researchers working within a controlled academic environment.  

---

## 📘 Citation  
No citation information or academic attribution details were provided in the repository.