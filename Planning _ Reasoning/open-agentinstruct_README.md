<!-- Original Repository Metadata
Repository: open-agentinstruct
URL: https://github.com/ThomasRochefortB/open-agentinstruct
Stars: 19
Language: Python
Description: An open-source recreation of the AgentInstruct agentic workflow for synthetic data generation
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Tool Integration
Summarized on: 2025-08-01 14:41:00
-->

# open_agentinstruct  (0 stars)

## 🌐 Repository Link  
https:// github.com/ ThomasRoc hefortB / open-agent instruct

## 💡 Category  
**Primary Cat egory: Planning and Reasoning**  
- Systems designed for complex task execution involving planning, logical reasoning, or multi-step workflows  
- **Additio nal relevant categories:** Tool Integratio n  

## 📘 Description  
This project provides an open-source implementation of the **AgentInstruc t** agentic framework, enabling synthetic data generat ion via a three-stage process: **content transformation**, **instruction generation**, and **instruction refinement**. It leverages **LiteLLM-compatible models** to support a wide range of tasks and datasets, making it suitable for applications like reading comprehension, coding, and creative content generation. The tool allows users to generate synthetic data from either HuggingFace datasets or custom PDF files.

## 🧾 Paper Source  
- [AgentInstruc t](https:/ /arxiv.o rg/pdf/ 24 07 .03 50 2v 1.pdf) (ArXiv preprint)  
- The project aims to recreate the workflow described in this paper.

## 🔍 Method/ Approach  
The **AgentInstru ct** workflow consists of three stages:  
1. **Content Transform ation**: Modifies input text using configurable agents.  
2. **Instruction Generat ion**: Creates new instructions based upon transformed content.  
3. **Instruc tion Refinement** : Enhances the quality and complexity of generated instructions.  

The system is built to integrate with **LiteL LM**, allowing flexibility in choosing different large language models (LLMs). It supports multiple tasks such as reading comprehension and coding, along with diverse datasets from HuggingFac e or user-provid ed PDFs. This modular design enables customization for specific use cases while maintaining scalability across domains.

## ✅ How to U se  
### Installation  
**Option A: From PyPI**  
```bash
pip instal l open-ag entinstruc t
```
**Option B: From Source**  
1.Clone the repo:  
``` bash
git cl one https://gith ub.com/Thoma sRoc hefort B/ open-ag en tinst ruct .git
cd open-ag entrust
`` `
2.Create a virtual environmen t:  
```
python -m ven v .ven v
source .ven vb in /bin/activ ate # On Wind ows us e .venvb Scripts/activat e
`` `  
3.Install in editab le mode:  
`pip inst al l -e " .[ dev ]"`

### Setup API Keys  
Create a `.en v` file with your API credentials:  
`.env` example:  
 ```
OPENAI_API KEY = your_ope nai_api_k ey
COHERE_API KE Y = your_coh ere_api_ke y
``

### Usage Examples  
``` sh
# Generate reading comprehensio n data from openst ax
open-ag entin struct-gen erate --dataset-nam es "crum b/open stax-text " --task-n ame re ading_comprehen sion --max -chunks 1 00 

# Generate all tasks fr om a PDF dir ectory
open-age ntinst ruc t-genera te --pdf-di r path/t o/your /pdfs --all -tasks --incl ude-con tent
``  
Output is saved to: `./dat a/ge nerated _data/<task_n ame>.json l`

## 🎯 Citation  
No citation provid ed.