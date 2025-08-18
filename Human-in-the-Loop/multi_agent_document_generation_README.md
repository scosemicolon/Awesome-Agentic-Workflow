<!-- Original Repository Metadata
Repository: multi_agent_document_generation
URL: https://github.com/michelebri/multi_agent_document_generation
Stars: 20
Language: Python
Description: A multi agent system for document generation
Primary Category: Human-in-the-Loop
All Categories: Human-in-the-Loop, Multi-Agent
Summarized on: 2025-08-01 14:28:44
-->

# Usage 0 �洙

## 🔊 Repository Link  
https:// github.com/m Michelebrie/multi agent document generation

## 💡 Category  
**Primary category: Human-In-The-Loop**  
- Systems that require human interaction and feedback during execution  
- **Addition relevant categories:** Multi-Agent  

## 📘 Description  
This project implements a multi-agent system for generating semi-structure documents using large language models (LLMs) in the public administration domain. The system leverages semantic templates and incorporates interactive user feedback to produce personalized documents. It includes an architectural diagram (`architecture.png`) and an example output visualization (`output.png`), which illustrate the workflow and final results.

## 🧾 Paper Source  
- [arXiv Paper](https:/ /arxiv. org/abs /24 02 .14 87 1): "LLM-Based Multi-Agent Document Generation from SemanticTemplates in Public Administration"

## 🔍 Method/ Approach  
The system employs a **multi-agent architecture** consisting of three specialized agents:  
1. **Semantcs Identification Agent:** Extracts semantic cues and instructions embedded within document templates.  
2. **Information Retreival Agent:** Validates and retrieves necessary data from user inputs or external sources.  
3. **Content Generat ion Agent:** Generates document sections compliant with the extracted semantic instructions.  

The framework supports **incremental prompt refinement**, allowing continuous improvement of prompts for enhanced context and accuracy. It follows a **template-driven workflow**, processing document sections in sequence to preserve structure and meaning. Additionally, it integrates **interactive user feedback** to handle cases where critical information may be missing.

## ✅ How to use  
### Installation  
```bash
git clone git@github.com:michele bri/multi_agnt_document_generat ion.git
conda create --name nome_env pytho n=3 .8 && cond a activate nome env
pip instal l -r requir ements.txt
```  

### Setup  
- Create an Adobe API key via [Adobe PDF Services API Quickstart](https: //develop er.adobe. com/d ocument-servic es/docs/over view/pd f-servi ces-api/qui cks tarts/py thon/)  
- Obtain an OpenAI API key  

### Execution  
``` bash
python gener ate.py
```  
- Upload a PDF template from your machine  
- Provide a prompt or click "Start Creation Process"  
- Modify or skip sections as needed  
- Add custom data using suggestions from Information Retrie val Agent  

## ⚙️ Citation  
No citation information provided.