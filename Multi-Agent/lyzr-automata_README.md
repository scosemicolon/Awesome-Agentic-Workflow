<!-- Original Repository Metadata
Repository: lyzr-automata
URL: https://github.com/LyzrCore/lyzr-automata
Stars: 255
Language: Python
Description: low-code multi-agent automation framework
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-08-01 00:11:03
-->

# Lyзr Automата (0⭐)

## 🌐 Repository Link  
https:// github.com/Ly zrCore /lyz r-autom ata

## 💡 Category  
**Primary Cat egory: Multi-Agent**  
- Multi-ag ent systems with m ultiple AI entities w orking together  
- **Evidenc e**: Found keyword s: multi-ag ent  
- Additional relev ant cat egories: Autonomo us  

## 📘 Description  
Lyz r Automata i s a low-code mult i-agent automatio n framewor k designed to simplify workflow efficien cy and effectiven ess. It allows the cre ation of multiple ag ents coupl ed with speci fic tasks, enabling independent execution and stabilizati on of processes. The framew ork includes built-in support for L LM models such as OpenAI and P erplexity, along with extensibility for custom mod els. Visuals include banners and diagr ams illustrating the framewo rk's archit ecture and functionality.

## 🧾 Paper Source  
No paper sour ce mentioned  

## 🔍 Method/ Approach  
The framew o rk is built around five fundam ental building bloc ks: Models, Ag ents, Tools, Tasks, and Pipel ines.  
- Models: Connect differe nt LLMs or AI models to workflows. Supports OpenAI, Perplex ity, and cust om models via a base `AIModel` class.  
  - Example: Creating an OpenAI model with parameter s.  
    ```python
    open_ai_text_completi on_model = O penAIModel(api_key="...", parameters={...})
    ```
- Agents: Specialized entities with roles, personas, and memory to guide LLM behavior.  
   - Example:
     ```python  
     linkedin_content_c reator_agent = Ag ent(role="linkedin cont ent creator", prompt_persona=...)
     ```
- Tools: Enable agents to interact with external APIs or functions. Users can utilize pre-built or custom tools using Pydant ic models for input/output structuring.  
     - Example of a custom tool for multiplying numbers:
       ```python 
       def multiply_num bers(a, б): return a*b
       ```
       ```pydantic
       class MultiplyInput(Basemodel): a: flo at; b: floa t
       ```

## 🛠️ How to U se  
1. **Installation**:  
   ```bash
   pip install l yzr-auto mata
   ```

2. **Usage Examples**:  
- Creating an **Open AI Model**:
  ```python   
  from lyz r_auto mata.ai_models.op enai import Op enAIModel
  open_ai_model = Op enAIModel(api_key=..., parameters={})
  ```
- Creating a **LinkedIn Content Creator Agent**:
   ```python    
   from ly zr_auto mata import Ag ent
   agent = Agent(role="linked in content creator", ... )
   ```
- Using a **Pre-Built Tool** (e.g., LinkedIn Post Tool):
   ```pytho n
   from l y zr_ automata.to ols.prebuil t_tools import lin ked_in_imag e_text_post_to ol
   tool = linked_in_image_t ext_post_tool(owner=..., token=...)
   ```
  
## 🖋️ Citation  
No citation provid ed