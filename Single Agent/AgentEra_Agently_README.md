<!-- Original Repository Metadata
Repository: AgentEra/Agently
URL: https://github.com/AgentEra/Agently
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 16:50:16
-->

# Agentially 4.1 (v0.1.0) (1 ⭐)  

## 🔊 Repository Link  
https://www.github.com/agent-era/agently  

## 🧩 Category  
**Primary category:** Single Agent  
- Systems centered around a **single autonomous agent** or AI-driven entity  
- Designed for **GenAI application frameworks**, emphasizing **control over model outputs** and **developer-friendly interfaces**

## 📘 Description  
Agently  is a **Python-based framework** aimed at simplifying the development of **Generative AI (GenAI)** applications. It provides a structured way to manage **LLM outputs**, including **streamed responses**, **structured results**, and **integration with external tools**. The framework emphasizes **runtime control** of model behavior, enabling developers to define input, output formats, and tool interactions in a clean and intuitive manner. A visual image is included that likely illustrates the framework’s architecture or workflow, though no detailed explanation is given in the text.

## 🖥️ Paper Source  
No paper sources or academic references are mentioned in the README or documentation.

## 🔍 Method / Approach  
Agely operates as a **framework for managing Large Language Model (LLM) outputs** through a **developer-centric API**. Key aspects include:

- **Input Handling**: Developers can define inputs with optional constraints (`always=True`) and specify default values.
- **Tool Integration**: Supports integration with external functions or tools, allowing agents to perform actions like retrieving the current time based on timezone.
- Output Management:
  - **Structured Output**: Enables parsing of model responses into structured data types.
  - Streaming Support: Provides a generator interface for streaming model outputs in real-time.
- Runtime Control: Offers fine-grained control over model execution flow, including conditional branching based on output judgments.

The framework abstracts complex tasks such as handling varying model parameters and communication between different components, while maintaining flexibility for custom business logic.

## 💡 How to use  
To get started with Agently:

### ✅ Installation  
Install via `pip` (recommended for production):

```bash
pip instal agently ==4.2.1
```  

For local development:

```bash  
git clone https:// github.com/ AgentE ra/ Agently.git  
cd Agent ly  
pip install --editable .  
```

### 📜 Example Usage  
Here's a basic example of defining an agent and processing its output:

```py
from agently import Agentially

agently = Agentially.create_agently()

(
   agently
       .input('What time zone am I in?', always=True)  
       .info({  
           'default_timezone': '',  
           "tool list": [{  
               "name":"get_current_timezone",  
               'desc':"Retrieve current timezone from system settings",  
              "kwargs":{"timezone_str":""},  
           }]  
       })  
       ".output({  
          "first_timezone_response":(str,),  
          'tool_using judgement':(bool,),  
         'tool_using_command':(  
             {"name":( str,"Select tool by name: {tool list.[]. name}"),  
              'kwargs':( dict,"Use {tool_ list.[ ]. args} to generate kwargs")},  
             "If tool_using_j udgment == False, return empty dict"  
         ),  
       })
)
```  

### 🔄 Consuming Results  
After running the agent, you can retrieve the output in various forms:

``` py
response_obj = agently.get_response()
raw_output = response_obj.get_text()
structured_data = response.obj.get_result()
streamed_output = [delta for delta in agently.generate(content='delta')]
```

This enables both **real-time interaction** and post-processing of model-generated content.

## ⚙️ Citation  
No citation information or academic attribution details are provided in the repository.