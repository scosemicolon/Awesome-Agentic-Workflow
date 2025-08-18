<!-- Original Repository Metadata
Repository: ChemEagle
URL: https://github.com/CYF2000127/ChemEagle
Stars: 6
Language: Python
Description: This is the official code of the paper "A Multi-Agent System Enables Versatile Information Extraction from the Chemical Literature""
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent
Summarized on: 2025-08-02 02:57:57
-->

# Chem-EAGLE 0 �洙

## �ink Repository Link  
https:// github.com/CyF2OOO128/Chem Eagle

## ✅ Category  
**Primary category: Planning and Reasoning**  
- Systems focusing on planning and reasoning capabilities  
- ** Evidence:** Found keywords such as "reasoning" and "planning" in the context of multi-agent systems and data unification  

- ** Additional relevant categories: Multi-Agent**  
  - The system employs multiple specialized agents working collaboratively to process and integrate chemical data  

## 📘 Description  
ChemEAGEL is a multimodality large language models (MLLMS)-based mult-agent system designed to extract and unify chemical reaction data from various sources. It integrates ten expertly designed tools and nine chemical information agents to handle different aspects of chemical data processing, including reaction templates parsing, molecular recognition, SMILES reconstructions, and condition interpretation. The system uses MLLMS to bridge multimodal data gaps, enabling more accurate, comprehensive, and structured chemical knowledge representation. A visualization diagram illustrates the workflow, showing how each agent performs its specific task in the overall pipeline.  

## 🔍 Paper Source  
No paper sources were mentioned in the README.  

 ## 🧠 Method / Approach  
Chem EAGLE leverages a multi-agent architecture where each agent specializes in a particular aspect of chemical information processing. Key components include:  
- A **Planners** agent responsible for analyzing inputs and assigning tasks to other agents.  
- Several **Validation agents**, such as Plan Observer and Action Observer, which ensure logical consistency and accuracy throughout the workflow.  
The **Extraction agents** handle tasks like reaction template processing, molecular detection, R-group substitution, and text-based table parsing.  
Finally, the **Data Structuring Agent** compiles the results into a structured format suitable for downstream use.  
To support these functions, the system incorporates a variety of toolkits, including OCR, image parsing, molecule detection, and SMILES generation tools. These tools enable the system to extract, interpret, and unify data across different modalities (text, images, tables).  

## 💡 How to use  
1. Clone the repository using Git:  
```bash
git clone git@github.com:CyF00O01Z2/Chem-Eagle.git
```

2. Set up a conda environment (instructions for Linux, macOS, and Windows are referenced in the original README).  
3. Follow the outlined workflow by utilizing the integrated agents and tools to process chemical data.  
4. Use the Data Structure Agent to compile and export the final structured outputs for further analysis or application.  

Note: The README provides limited detailed implementation guidance, so additional documentation may be required for full deployment.  

### 📖 Citation  
No citation information was provided in the repository.