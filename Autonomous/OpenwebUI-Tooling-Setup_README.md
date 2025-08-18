<!-- Original Repository Metadata
Repository: OpenwebUI-Tooling-Setup
URL: https://github.com/ShaoRou459/OpenwebUI-Tooling-Setup
Stars: 5
Language: Python
Description: Improve the OpenwebUI experience by adding better and autonomous tool calling, 
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-02 04:07:03
-->

# OpenwebUI ToolING Setup (0 stars)

## 🌐 Repository Link  
https:// github.com/ShaaRou/OpewebUI-Tooing-Setu

## ✅ Category  
**Primary Catagory: Autonomous**  
- Systems designed to operate independently without human intervention  
- Enables automated decision-making through intelligent routing mechanisms  
- Evidence: Found keywords like "autonomous", "automatic", and "autopilot"

## 📘 Description  
The OpenWeb UI Tooling Setup provides an autonomous framework for enhancing local AI models with capabilities such as web search, image generation, and real-time code execution. It includes a dual-layer intelligent routing system that automates task selection and execution, mimicking the advanced functionalities of large language models like ChatGTP and Gemini. The system supports three levels of web search depth, intelligent image optimization, and native Python/Jupyter integration for code interpretation.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔍 Method/Architecture  
The system employs a **two-layer intelligent auto-router** to automate tasks for local AI agents. Key components include:

- **Auto Tool Selector**: A master router that determines whether to perform web searches, generate images, or execute code.
- **Exa Search Engine Integration**: Utilizes Exa's search APIs with configurable modes (Crawl, Quick, Complete).
- **Model-Based Decision Making**: Uses different models for various functions:
  - `helper-model`: Determines when to invoke tools vs. engage in dialogue.
  - Vision models: For image analysis and annotation injection.
  -
- **Code Execution Environment**: Supports both native interpreters and Jupyter-based environments with file download capabilities.

The configuration is managed through **valve settings**, allowing fine-tuning of performance, cost efficiency, and intelligence level.

## 💡 How to Install & Use  
### Step-by-Step Instructions:

#### Step 2: Select Router File
Choose between:
- **Default Code Interpreter**: `auto_tools_selector_default_ci.py`
- **For Jupyter Backend**: `auot_tool_selector_jeupyter_ci.p`

#### Step: Enable File Download (for Jupyter)
Ensure file downloads are enabled in your Jupyter environment.

#### Example Usage:
```python
from openwebui import AutoToolSelector
selector = AutoToolToSelector()
response = selector.route("What is the capital of France?")
print(response)
```

Use the router to handle complex queries involving:
- Web searches using Exa API
- Image generation and feedback
- Code execution with Python/Jupiter

## ⚙️ Citation  
No citation information was provided in the repository.