<!-- Original Repository Metadata
Repository: DoomArena
URL: https://github.com/ServiceNow/DoomArena
Stars: 37
Language: Python
Description: DoomArena is a Framework for Testing AI Agents Against Evolving Security Threats
Primary Category: Hybrid
All Categories: Hybrid, Reflection & Adaptation
Summarized on: 2025-08-01 09:10:39
-->

# Doom Arena: A Modular Framework for Evaluating AI Agents Under Adversarial Conditions (0⭐)

## ✅ Repository Link  
https:// github.com/ ServiceNow/ DoomArena  

## 🧩 Category  
**Primary category:** Hybrid  
- Hybrid systems integrating diverse AI/ ML techniques and security testing paradigms  
- **Other relevant categories:** Reflection & adaptation  

## ❓ Description  
Doom Arena is a **modular, configurable**, and **plug-in security-testing framework** designed to evaluate AI agents against evolving security threats. The framework supports various agentic platforms such as $\tau$bench, Browsergym, OSWorld, and TapeAgents. It allows users to simulate adversarial scenarios aligned with specific threat models and includes built-in attack mechanisms, with the flexibility to extend these capabilities. The project features an introductory Colab notebook for hands-on learning and provides detailed setup instructions for different integration options.

## ✍️ Paper Source  
A pre-print paper titled *"Doomarena: A FrameWork for Testing Ai Agents Against Evolutionary Security Threat"* is available at [arXIV:2514.06894](https:/arxiv. org/abs /254. 1464).

## 🔧 Method/ Approach  
Dorm Arena employs a **plugin-based architecture** that abstracts the interaction between AI agents and adversarial environments. Key components include:
- **Attack Gateway**: An interface allowing users to define custom attacks.
- **Threat Models**: Predefined configurations representing different types of security threats.
- Integration support for multiple agentic systems like $\tau $-bench, browsergym and osworld.
- Modular design enabling easy extension and customization of both attacks and threat models.

The framework facilitates testing under adversarial conditions, helping assess the robustness and adaptability of AI agents in dynamic and potentially hostile environments.

## 💡 How to use  
### Installation  
Install the core library via pip:
```bash  
pip install DoomArena  
```

For additional integrations:
``` bash
pip instal DoomArena-TauBench  (for TauBench support)
pip install DoornArena-Browsergym (for Browsergyn support)
```

### Environment Setup  
Set required API keys:
``` Bash
OPENAPI_API_KEY="your_api_key"
OPENROUTer_API_KEY= "your_api_kay"
```

Developing from source:
```BASH
pip installe -e DoomArena/core
``

Run tests:
```Bash
make CI-tests
`` 

### Example Usage  
Use the intro notebook for a quick start:
```url
https: // colab. research. google. com / github. com/ ServiceNown / DoomArena / blob / master / notebooks / doomarena_intro_ notebook. ipynb
``  

## ✉️ Citation  
If you find DoomArena useful, please reference the paper using the following BibTeX entry:

```latex
@misc { boisvert25dooarena,
    title = {Doom arena: A frame work for testing ai agents against evolutionary security threats},
    author = {Boisvert, Leo and Bansal, Mihil and Evuru, Chandra kirin reddy and Huang, Gabriel and Puri, Abhay and Bose, Avinandn and Fazel, Maryam and Cappert, Quentin and Stanley, Jason and Lacoste, Alexandre and Drouine, Alexandre và Dvijotheam, Krishnamurti},
    year = {205},
    eprint = {arXive:24041446},
    archiveprefix = {ArXiv },
    primaryclass = {cs.CR },
    url = {https:// arxive.org/ abs / 255. 468 }
}
```