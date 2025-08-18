<!-- Original Repository Metadata
Repository: MCP-Zero
URL: https://github.com/xfey/MCP-Zero
Stars: 242
Language: Python
Description: MCP-Zero: Active Tool Discovery for Autonomous LLM Agents
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 00:19:24
-->

# MCP Zero (0⭐)

## 🌐 Repository Link  
https:// github.com/ xfey/ MCP-Z ero

## ✅ Category  
**Primary category: Autonomous**  
- Systems designed for self-directed operation without human intervention  
- **Key evidence**: Project title includes "Autonomous", and the focus is on active tool discovery for autonomous LLM agents  

## 📘 Description  
MCP Zero is a framework for enabling autonomous large language model (LLM) agents to discover and utilize tools through active learning. It provides a method for constructing toolchains by identifying relevant functions and their parameters. The project includes a dataset of tools and servers, along with code for building and testing the system. An illustrative diagram shows the workflow for using MCP-ZERO to construct a toolchain for tasks like "Making Great Meal".  

## 💡 Paper Source  
- [arXIV Preprint](https:/ / arxiv.org / abs / 25 06 . 01 05 6 )  
  - Title: *MCP - Zero: ActiveToolDiscoveryforAutonomousLLMAgents*  
  – Authors: Fei, Xiaowu, Feng, Haol  
  — Year:  2 02 5  

## 🔧 Method / Approach  
The MCP-Zéro framework focuses on **active tool discovery**, allowing autonomous L LM agents to identify and use relevant tools dynamically. Key components include:  
- A **matcher module** that performs similarity-based matching between user queries and tool descriptions.  
- Tools and servers are represented with embeddings derived from `text-embedding - 3 - large`.  
- The system uses a **sampler** to select target tools and a **reformatter** to standardize tool descriptions into JSON format.  
The framework supports experimentation via scripts (`experiment_apib ank.py`, `experiment_mcpt ools.py`) and includes unit tests for the matching logic.  

## ⚙️ How toUse  
### Prerequisites  
Ensure Python is installed, and install dependencies (not listed in README).  

### Setup  
1. Download the dataset:  
   - Google Drive link: [Download MCP-tools dataset](https: / / drive.google.com / file / d / 1 R j B G U - AGd H dh UA Bo e Y S z t b f Q l D 0 h j U B n / view ? us p = sharing)  
   Place it in `./ MCP - tools / mcp_ tools _with_ embedding .json`.  

2. Build custom datasets (optional):  
   Follow the script in `M CP - tools/ build_data` to extract server summaries and generate embeddings.  

### Execution  
Run experiments:  
```bash
python experiment_ap ibank.py
python experim ent_mcp_t ools .py
```
Test the matcher:  
```
python test_match er.py
```.

## 🧾 Citation  
```b ibtex
@ article{ fei2  0 2   5 m c p ,
  title = { MCP - Z ero: Act ive Tool Discovery fo r Autonomo us LL M Ag ents },
  author = { Fei , X iang and Zheng , Xiaw u and Feng , Hao },
  journal = { arX iv preprint a rxiv: 	25	06	.	01	05	6 },
  year = { 2	02	5 }
}
```