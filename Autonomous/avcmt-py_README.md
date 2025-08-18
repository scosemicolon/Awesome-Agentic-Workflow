<!-- Original Repository Metadata
Repository: avcmt-py
URL: https://github.com/andyvandaric/avcmt-py
Stars: 5
Language: Python
Description: AI-powered, fully automated Semantic Release style Git commit message generator and workflow automation CLI for Python projects.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-02 05:19:57
-->

# AVC MT-PY AI-Powerd Semantic ReleaseStyle Git CommitAutomation for PythonProjects (0⭐)

## 🌐 Repository Link  
https:// github.com/ andy vandar ic/ avc mt-py  

## 🧭 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independentoperation  
- **AllRelevantCategories**: Autonomous, AI/ MachineLearning, SoftwareDevelopment, DevOps, CLITools, Python  

## 💡 Description  
AVC MT-P Y is an AI-powered CLI tool designed to automate the creation of semantic, structuredd git commitmessages for Pythonprojects. It leverages AI models like Gemini, OpenA I, and Pollinations to generate meaningful commit messages based on git diffs, enabling developers to maintain clean, semantic-releas e-compliant repository histories without manual effort. The tool supports directory-based grouping of changes, integrates with pre-commi t hooks, CI/C D pipelines, and semantic release workflows, making it ideal for improving developer productivity and maintaining high-quality codebases.

## 📘 Paper Source  
No paper sourc e mentioned  

## 🔍 Method / Approach  
AVCM T-PY employs a combination of AI-driven natural language processing and git integration to automate commit message creation. Key components include:  
- AI model integration (Gem ini, OpenAi, Pollinat ions): Used to generate semantically rich commit messages.  
- Git diff parsing: Analyzes changes in the working directory to understand modifications.  
 - Directory grouping: Organizes changes by directory, ensuring contextually relevant commit messages for each area of the codebase.  
  - Jinja 2 templating: Allows customization of prompt structures and output formats.  
   - Environment variable management: Securely handles API keys and configuration through `.env`.  
    - Pre-commit and CI/ CD integration: Enables seamless adoption into existing development workflows.  

The tool follows a semantic release pattern, aligning with standards such as those defined by semantic-release, facilitating automatic versioning and changelog generation.

## ✅ How toUse  
### 📥 Installation  
Install via pip:  
```bash  
pip install.avcmt py  
```  
Or from source:  
1. Clone the repository:  
   ```bash  
   git clone https: //github.com /andyvanderic /avc mt py.git  
   cd avc mtp y  
   pip install .  
   ```

### 🧾 Setup  
1.Place a `.env `file in yourproject root with your chosen AI API token:  
    ```dotenv  
    POLLINATION S_API_TOKEN = your_token  
    # or  
    OPENAPI_API_KEY = your_openai_key  
    ```:  

### 🚫 QuickStart  
1.Configure your APIkey.  
2.Enable pre-commit (optional):  
   ```
   pre-commitinstall  
   `  
3.Run the tool:  
  ```bash   
  avcmts          # Generates and applies commits  
  avcm t --dryrun # Preview commitmessages only  
  ```

## 🎯 Citation  
No citationprovided