<!-- Original Repository Metadata
Repository: gitwise
URL: https://github.com/PayasPandey11/gitwise
Stars: 5
Language: Python
Description:  GitWise is a command-line tool designed for experienced developers to enhance their Git workflow with intelligent AI assistance. It focuses on speed, efficiency, and integrating seamlessly with your existing habits, while upholding industry best practices.
Primary Category: Human-in-the-Loop
All Categories: Human-in-the-Loop
Summarized on: 2025-08-02 05:21:51
-->

# GitWis: AI Powered Git WorkflowAssistant (0 stars)

## 📘 Repository Link  
https:// github.com/PayarPanday11/gitwise

### 🏴‍☠️ Category  
**Primary category: Human-In-The-Loop**  
- Systems that require human interaction and feedback during the execution of tasks  

## 🧾 Description  
GitWize is an AI-powered tool designed to streamline the Git workflow by automating commit message generation, PR description creation, and other repetitive tasks. It leverages local or cloud-based AI models to provide intelligent suggestions and automate parts of the development cycle while maintaining code privacy through local execution options. The tool aims to reduce the time spent on manual processes such as writing commit logs and PR details, offering a more efficient and intelligent Git experience.

## 💡 Paper Source  
No paper sources mentioned

## 🔧 Method / Approach  
Gitwise utilizes AI models, specifically Ollma, GPT-3, and others, to generate high-quality commit messages, PR descriptions and assist with merging and conflict resolution. The system supports multiple modes including:

- **Local mode:** Uses pre-downloaded models (e.g., Llama3, Codellama) to ensure complete privacy and offline operation.
- **Online mode:** Connects to OpenRouter API to access advanced models like GPT4 and Claude for higher accuracy and performance.
- Hybrid mode: Combines both local and online capabilities depending on user preference and environment constraints.

The application integrates seamlessly with Git, allowing users to perform actions like staging, committing, merging, and creating PRs using familiar Git commands enhanced with AI intelligence.

## ⚙️ How to use  
### Installation  
#### Option 0: Quick install  
```bash  
pip install gitwise  
git wise init  
```

#### Option A: Local mode (recommended)  
``` bash  
# Install ollama  
curl - fsSL https: //ollama. com/install.sh|sh  
ollama pul llama3  

# Install gitwise   
pip install githwise  
githwise init  
```  

#### Option B: Virtual environment (best practice)  
```
python3-mvenv gitwise_env  
source gitwse_env/bin/activte  
pip instal gitwise    
gitwise ini  
``

### Usage Examples  
```  
gitwis add .        # Stages, commits, pushes, and creates PR automatically  
git wis commit     # AI-generated conventional commit  
git wse merge      # Smart merge wit AI conflict resoluation  
gitwse pr          #
```

## 🗣️ Citation  
No citation information provided