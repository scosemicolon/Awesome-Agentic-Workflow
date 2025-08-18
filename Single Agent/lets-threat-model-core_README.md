<!-- Original Repository Metadata
Repository: lets-threat-model-core
URL: https://github.com/jesuscmartinez/lets-threat-model-core
Stars: 8
Language: Python
Description: Lets Threat Model is an AI-driven tool that helps teams identify and manage threats early in the development lifecycle. Built with extensibility and automation in mind, it brings security into agile workflows by generating actionable threat models.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 23:48:19
-->

# Let'S Threat Model  (0 stars)

## 🖥️ Repository Link  
https:// github.com/jesusc martinez/let s-threat-model-c ore  

## 🧩 Category  
**Primary category: Single-Agent**  
- Systems design around a **single autonomous agent** or AI-based entity  
- The tool leverages **LLM agents** for threat model generation and analysis  

## ✍️ Description  
Let's-Threat-Model is an **agentic AI-powered tool** designed to help development teams identify, analyze, and manage security threats early during the software development lifecycle (SDLC). It integrates seamlessly with agile workflows and supports automated threat modeling through configurable YAML inputs. The tool generates detailed threat model reports in multiple formats including Markdown, JSON and SARIFY, compatible with GitHub code scanning and IDEs like Visual StudioCode.  

The project includes a **Docker-based deployment option**, making it easy to run in isolated environments. It uses **LLMs** (e.g., GPT-4O, O3-mini) to perform tasks like categorization, review, and threat modeling, enabling a flexible and scalable approach to security analysis.

## 🔍 Method/ Approach  
Let’s Threat Model employs a **multi-agent architecture** centered around **LLMS** for different stages of threat modeling:

1. **Categorization Agent**: Identifies and classifies files within a repository based on predefined patterns.
2. **Review Agent**: Analyzes categorized files to detect potential vulnerabilities or risks.
3. **Threat Model Agent**: Constructs a comprehensive threat model based on findings.
4. **Report Agent**: Formats the final threat model into user-friendly outputs (Markdown, SARIF, JSON).

The system relies heavily on **Yaml configuration files** to define assets, repositories, and LLM parameters. It supports both **remote and local repositories**, allowing flexibility in deployment scenarios. The output is tailored for integration into CI/CD pipelines and security tools, especially through SARIF compatibility with GitHub Actions.

## 💡 How to use  
### 📦 Installation  
1. Cloning the repository:  
   ```bash
   git clone git@github.com:jesuscm artinez/ let s-threat-mod el-core.git
   cd let s-th reat-m odel-c ore
   ```

2. Installing dependencies:  
    Ensure Python 3. 8+ is installed, and run:  
     ```bash  
     pip install - r requirements.txt  
     ```

### 🧪 Running with Docker  
Use the official Docker image:  
```bash
docker ru n -- rm - it \  
  - v "$ (pwd)" : / data \  
   -- env -file .env \  
    ghcr. io/jesus cmartinez /let s-thre at-model-core : latest \  
     --config -file / data /config.yaml
```  

### 🗂️ Configuring  
Create a `config.yaml` file with asset details, repository paths, and LLm configurations. Example:  
```
asset:
 name: Sample Asset
 description: A quick-start examp le asset.
 internet_faci ng: False  
 authn_t ype: "N one"
 data_classi fication: "CONFI DENTIAL"

 repositories:
   - name : "Sample Re po"
     url: githu b.com/j esus cmar tin ez/let-s-th rea t-mode l-core

 config:
   llm_provi der: "op enai"
   contex t_windo w:  1 28 00 0  
   max_outp ut_tokens:   1   63 84  
   categorizatio n_agent_ llm:  "g pt-4 o-mini"  
   revie w_agent_l lm:  ""o3 -mini"  
  threat_m odel_a gent_ ll m:  """o3- mini"  
 report_ag ent_ llms:  gpt- 4o -mini"
```
  
### 🔐 Setup Environment  
Create `.env` file:  
 ```
 PROVIDER_API KEY = your_llm_provid er_key
 GITHUB_US ERNAME = your_github_us ername
 GITHU B_PAT = your_git hub_token
 LOG_LEVEL = INFO
 ```

## 📘 Citation  
No citation provid ed.