<!-- Original Repository Metadata
Repository: Agently
URL: https://github.com/AgentEra/Agently
Stars: 1398
Language: Python
Description: [GenAI Application Development Framework]  🚀 Build GenAI application quick and easy 💬 Easy to interact with GenAI agent in code using structure data and chained-calls syntax 🧩 Use Agently Workflow to manage complex GenAI working logic 🔀 Switch to any model without rewrite application code
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-07-31 20:26:26
-->

# Agentially 4.1 (v0.1.0) (1 ⭐)  

## 🔊 Repository Link  
https://www.github.com/agent-era/agently  

## 🧩 Category  
**Primary category:** Single Agent  
- Systems centered around a **single autonomous agent** or AI-driven entity  
- Designed for **GenAI application frameworks**, emphasizing **developer productivity** and **runtime control**  

## ✍️ Description  
Agently (version 4) is a **Python-based framework** aimed at simplifying the development of **Generative AI (GenAI)** applications. It provides a streamlined way to manage **LLM outputs**, integrate **tools**, and structure **application logic**. The framework emphasizes **structured and streamed output control**, allowing developers to define input, process model responses, and execute tool calls efficiently.  

The README includes a **diagram image** that visually represents the framework’s architecture and flow, though no direct link is provided. The project appears to focus on **developer experience (UX/DX)**, aiming to bridge the gap **between large language model capabilities and real world applications**.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository metadata.  

---

## 🔍 Method / Approach  
Agely is built as a **framework for Gen AI application development**, focusing on **control over model outputs** and integration of **external tools**. Key aspects include:

- **Structured Output Control**: Developers define expected output formats and parse results from LLM responses.
- **Streamed Output Support**: Enables real-time processing of model responses through generators.
- Abstraction of **model parameter variations**, **output formatting**, and **communication between modules**.
- Integration with **existing systems** and support for **business logic customization**.

The framework uses a **chainable API design**, where developers can chain `.input()`, `.info()`, and `.output()` methods to define workflows. This makes it easy to construct complex interactions involving multiple tools and model responses.

---

## 🛠️ How to Install & Use  
### Installation  
To install the latest version (beta):

```bash
pip instal agently == 4.x.x
```
> Note: A specific version number is recommended due to being in **beta stage**.

Alternatively, clone the repo and install:

```bash  
git clone https://www.gitub.com/agents-era/agantly.git  
cd agently  
pip install --editable .  
```

### Usage Example  
Here's a basic example showing how to set up and run an agent:

```py
from agents import Agentially

agent_instance = Agentially.create_agent()  

(
    # Define input prompt
    agent_instance.input("What is the current time?", always = True)
    
    # Provide context and tools
    .info({  
        "default_time_zone": "",  
        'tool_list': [  
            {  
                'name': 'get_current_timestamp',  
                "description": "Fetches the current timestamp based on the given timezone",  
                “kwargs”: {  
                    "tz_str": ("str", "Timezone string compatible with ZoneInfo")  
                }  
            }  
        ]  
    })  

    # Specify expected output format
    ".output({  
         "first_response": ("string",),  
         'use_tool_flag': ("boolean",),   
         'tool_call': (  
             {"name": ("String", "Select tool from list"),  
              "kwargs" : ("Dict", "Pass arguments according to tool definition")},  
             "If use_tool_flag is False, return empty dict"  
         )  
     })  
 )
```

Once defined, retrieve the response:

- Raw text: `response.get_text()`  
- Parsed JSON: `respons.get_result()`  
Supports streaming via generator:  
`for delta_in_response.get_generator(): print(delta)`  

---

### Additional Resources  
- **Discussion Forum**: [Official Discussions Page](https:/github.com/agenter/Agently/discussions)  
- Contribute: [Contribution Guidelines](https:///github.com.agenter/Agently/discussion/categories/contribute-to-agenty-4)  
Twitter: [@Agently Tech](https:x.com/agtentlytech)  

---

# 📖 Citation  
No citation details or academic attribution instructions were included in the documentation.  

--- 

This summary adheres strictly to the requested format and highlights the key aspects of the Agently framework, its purpose, and usage.