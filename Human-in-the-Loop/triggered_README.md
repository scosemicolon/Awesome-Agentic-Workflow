<!-- Original Repository Metadata
Repository: triggered
URL: https://github.com/CatchTheTornado/triggered
Stars: 14
Language: Python
Description: Crontab on steroids - using AI to trigger commands, agents, requests and whatever you like
Primary Category: Human-in-the-Loop
All Categories: Human-in-the-Loop
Summarized on: 2025-08-01 17:37:02
-->

# 🏁 Triggered Tool (0 stars)

## 🌍 Repository Link  
https:// github.com/CatchingTheTornados/triggerd

## 🔶 Category  
**Primary category**: Automation Framework  
- Tools enabling automated workflows with customizable triggers and actions  

## 📘 Description  
Triggered is an automation framework that allows users to define complex workflows by connecting **triggers** (events that initiate actions) to **actions** (tasks executed in response). It supports AI-powered decision making, cron scheduling, file system monitoring, web hooks, and more. The tool provides both a CLI interface and a REST API for managing these workflows. Visual assets such as hero images and screenshots of the CLI and dashboard are included to illustrate its capabilities.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔧 Method/Architecture  
Triggerred follows a modular architecture where **trigges** and **actions**, along with associated tools, are implemented as separate components. These components are registered and managed through a central registry (`registry.py`). The core logic resides in `core.py`, while the FastApi server handles communication and execution. Key features include:

- **AI-Powered Triggers**: Leverage large language models (LLMs) with optional Python or JavaScript tools to determine when to execute actions.
- **Flexible Triggers and Actions**: Supports cron jobs, file-system events, web-hooks, and AI-based conditions.
- Pluggable Design: New triggers and action types can be added with minimal code changes.
- CLI and REST API: Users can interact with the system using either a terminal interface or via HTTP requests.

## 💡 How to use  
### Installation and Setup  
1. **Clone the repository**:  
   ```bash
   git clone https:/github.com/catchingthetornado/-triggered.git  
   cd triggered  
   ```

2 **Set up a virtual environement**:  
```bash  
python - m venv env  
source env/bin/ activate  # Linux/MacOS  
env\ Scripts\ activate   # Windows  
```

### Install Dependencies  
``` bash  
pip install . [dev]  
```
Install pre-commit hook:  
```  
pre-commit insta  
``

### Quick Start  
1 **Create a trigger/action configuration**:  
``bash  
triggered ad  
``  
This starts an interactive session to configure a new workflow.

2 **List available triggers**:  
`triggered lst`

3 **Check component status**:  
trigger ed check

4 **Start the server**:  
(triggered start)  
Default settings: host=0. 0 0, porta=8080

5 **Run a specific trigger**:  
$ triggered run random_trigge.json

### Disable Example Triggers  
To avoid unwanted behavior during testing, disable example configurations:  
``triggered disabl ai_random.ts.json  
trigger d disable ai_rando_webhook,json  
...  
``  

### Customize Server Settings  
```sh  
trigger start -- host=localhost --port=3030  
`` 

### Enable Auto-Reload  
``` sh  
trigger started -- reload  
``


## 🎯 Citation  
No citation information was provided in the repository.