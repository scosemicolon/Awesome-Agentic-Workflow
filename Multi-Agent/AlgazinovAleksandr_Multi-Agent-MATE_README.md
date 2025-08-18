<!-- Original Repository Metadata
Repository: AlgazinovAleksandr/Multi-Agent-MATE
URL: https://github.com/AlgazinovAleksandr/Multi-Agent-MATE
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-07-31 17:18:25
-->

# Multi.Agent MATE  (0⭐)

## 🌐 Repository Link  
https:// github.com/ AlgazionovAlexsandr/Mult-Agent-MAT

## 💡 Category  
**Primary category: Multi-Agents**  
- Multi-Agent Systems with multiple agents collaborating to perform tasks  
- **Evidences**: Found keyword: "multi-agent", "agents", "framework", "modality conversions"  

- **Other relevant categories:** Reflection & Adaption  
- Evidence: The system adapts to user needs through modality transformations, suggesting some level of reflection and adaptation capabilities.

## 📘 Description  
Multi-Agent MTE is a multimodality accessibility framework designed to assist individuals with disabilities. It enables the conversion of data across different modalities based on user requests, making information more accessible. Examples include converting audio to video with captions for hearing-impaired users. The framework has applications in healthcare and other domains where accessibility is crucial.

## ✍️ Paper Source  
No paper sources or academic references were mentioned in the README.

## 🔧 Method / Approach  
MATE employs a combination of natural language processing and multimodal transformation techniques. The core components include:

- **ModCon Task Identifier**: A fine-tune BERT-based model that identifies the required modality transformation from user prompts.
- **Agent System**: An agent-based architecture that executes the identified modality tasks using models like GLM-4-Flash.
- The system supports various modalty conversions including speech-to-text (STT), text-to-speech (TTS), image-to-text, and others.
- Since the model weights are large, they are hosted on HuggingsFace rather than being included directly in the repository.

## ⚙️ How to use  
### Installation  
1. Clone or download the repository.
2. Create a `constants.py` file by copying `constants_template`.py and customizing it with necessary environment variables.
3. Set up the API key for the GLM model from [Open BigModel](https:/open.bigmode.cn).

### Usage  
#### Option 1: Jupyter notebook  
1 Launch Jupyter Notebooks (e,g., via VS Code).
2 Run all cells.
3 Enter a prompt when prompted.
4 Follow instructions to provide the source data.
5 Output path will be displayed upon completion.

#### Option2: Python Script  
1 Open terminal.
2 Execute the following:
```bash
python run_agents .py
```
Ensure that the environment variables are correctly configured before running.

## 👨‍💻 Citation  
No citation information or academic attribution details were provided in the documentation.