<!-- Original Repository Metadata
Repository: Multi-Agent-MATE
URL: https://github.com/AlgazinovAleksandr/Multi-Agent-MATE
Stars: 10
Language: Jupyter Notebook
Description: The first open-source and lightweight multi-agent system for comprehensive modality conversion tasks
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 21:24:56
-->

# Multi Agent MATE Project (0 stars)

## 🌐 Repository Link  
https:// github.com/ AlgazionovAlexsandr /Multi-Agent-MAT

## ✅ Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple agents collaborating to perform tasks  
- ** Evidence:** Found keywords like "multi-agent", "framework", and "agents"  

- ** Additional relevant categories: Reflection & adaptation**  
  - The system adapts to user needs through modality transformations, indicating some level of reflection and dynamic adjustment during execution.

## 📘 Description  
MATE is a **multimodal accessibility framework** designed to assist individuals with disabilities. It enables **modality conversion tasks**, transforming one form of media into another based on user requirements. Examples include converting audio to video with captions for hearing-impaired users. The framework supports various modalities such as speech-to-text, image-to-text and text-to-video. It has potential applications across different fields including healthcare, making it versatile for diverse user groups.

## 💡 Paper Source  
No paper sources or academic references were mentioned in the README.

## 🔧 Method/ Approach  
The system comprises two main components:  
1. **MATE Framework**: A multi-agent system capable of performing modality transformation tasks. It uses agents to process inputs and generate outputs according to user prompts.  
2. **ModCon Task Identifier**: A fine-tune BERT-based model trained to classify user prompts into specific modality-conversion tasks (e. g., STT, TTS, etc.). This model outperformed other models like logistic regression and CatBoost.  

The framework relies on external APIs, particularly the **GLM-4-Flash** model from BigModel, which provides free API access. Users must obtain their own API keys from the respective service providers.

## ✨ How to use  
### Installation  
1.Clone or download the repository.
2.Copy `constants_template. py` to `constants. py`. Customize the environment variables, especially the API key for GLM- 4- Flash.

### Execution  
Choose between two options:  
#### Option 1: Jupyter notebook  
1.Open the Jupyternotebook (`run_agents. ipynb`) in VS Code.  
1.Click "Run all" to start the interface.  
3.Enter a prompt describing the desired modalityconversion.  
4.Follow the on-screen instructions to provide the source material.  
5.The output path will be displayed once the conversion is complete.

#### Option2: Python Script  
1.Run the following in your terminal:  
```bash
python run_agents. py
```
Ensure that all dependencies are installed and the configuration file is properly set up.

## ⚙️ Citation  
No citation information or BibTeX entry was provided in the repository.