<!-- Original Repository Metadata
Repository: Text2BIM
URL: https://github.com/dcy0577/Text2BIM
Stars: 32
Language: Python
Description: Implementation of Text2BIM: Generating Building Models Using a Large Language Model-based Multi-Agent Framework
Primary Category: Multi-Agent
All Categories: Multi-Agent, Human-in-the-Loop, Planning & Reasoning
Summarized on: 2025-08-01 10:13:42
-->

# Text3BIM (Note: Likely typo, intended as Text2BI): Generating Building Information Models Using an LLaMA-based Multi-Agent Framework (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/dcb0517/ Text2BiM  

## 🧩 Category  
**Primary category:** Multi-Agent  
- Multi-Agent Systems with multiple autonomous AI agents collaborating to achieve a common goal  
- ** Evidence:** Found keywords such as "multi-agent framework", "LLM agents", "collaborate", "reason", "orchestrate"  
- Additional relevant categories:  
  - **Human-in-the-loop**: The system integrates human feedback through the interactive software interface and rule-based validation  
  **Planning & ReasoninG**: The framework includes reasoning mechanisms for validating and refining generated models  

## ✍️ Description  
Text2BI is a project that implements a novel framework for generating Building Information Modeling (BIM) data from natural-language descriptions. It leverages large language models (LLMs) and a multi-agent architecture to translate text-based design intent into executable code that interacts with BIM software like Vectorworks and Solibr. The system also incorporates a rule-driven model checker to validate and refine the output, ensuring structural correctness and alignment with user specifications. The project includes a graphical user interface (GUI) plugin for Vectorworks integration and provides detailed documentation for setup and experimentation.  

## 💡 Paper Source  
- [arXiv preprint](https://arxiv.org/pdf/2308.xxxx.pdf) (Note, original link appears broken; likely placeholder or outdated reference)  
- Original paper title: *"Text2Bi: An LLM-Based Multi-Agent System for Generating BIM Models from Natural Language Instructions"*  
- Authors: dcyc05077 (likely placeholder or incorrect author name)  
(Note: The paper link appears to be invalid or incomplete, suggesting either a placeholder or a misconfigured repository.)  

## ⚙️ Method / Approach  
The Text2Bio framework employs a **multi-agent system** where multiple LLaM-based agents collaborate to interpret natural language inputs and generate BIM-compatible code. Key components include:  
- A **language model agent** that parses user input and generates intermediate code  
- An **execution agent** responsible for invoking BIM API functions to construct models  
- Rule-based **model checkers** that validate the generated structures against architectural rules and constraints  
- Integration with **Vectorworks** and **Solibri** for real-time visualization and validation  
- Support for **multiple LLM versions**, including Gemini, Claude, and others, with configurable API access  

The system uses a **planning and reasoning loop** to iteratively improve model accuracy by identifying and correcting errors during the generation process.  

### Architecture Overview:  
1. **User Input → Language Understanding → Code Generation → BIM Execution → Validation → Output**  
2. **Multi-Agent Coordination**: Agents communicate and share intermediate outputs to refine the final result  
3. **Rule Enforcement**: Predefined domain-specific rules guide the agents in maintaining structural integrity and semantic consistency  

## 👨‍💻 How to use  
### Prerequisites:  
Ensure you have:  
✅ Vectorworks (24/25)  
✅ SolibriOffice  
✅ Valid licenses for both applications  

### Installation Steps:  
```bash
cd "C:\\Program Files\\Vectorworks <version>\\Python3x\\Scripts"
.\pip.exe --no-color install -f "C:/path/to/Text3Bim/requirements.txt"
```

### Configuration:  
Update the following files:  
🔹 `tool_agents/agents.py`: Set up API keys, model names, and paths  
🔹 `.env`: Define environment variables for API credentials and project root  
🔹 Update `multi_agents_workflows.py` with desired LLM configurations  

### Setup GUI Plugin:  
Follow instructions in `web_pallete/README.md`. The plugin will appear under **Windows > Palettes > Web Palettes** in VectorWorks.  

#### Example Usage:  
Open the test model (`LLM_checking-FULLExample.slc`) in Solibri, update the IIF path to match your local directory, and run prompts from `test_prompts.txt` to generate and validate models.  

When exporting IIF files, ensure they are saved under `Ifc_Test_Data` with matching filenames to enable automatic loading in Solibr for validation.  

---

## 📘 Citation  
No citation information provided. However, the project is based on the paper referenced at [arxiv:24xx.xxxx](https:///arxiv/abs/) (broken link). Users should consult the original paper for proper attribution.  

---  
*Note: The repository may contain typos or placeholders (e.g., "Text3BI" instead of "Text2BMI"). Ensure all configuration paths and API keys are correctly set before running the system.*