<!-- Original Repository Metadata
Repository: Brainiac
URL: https://github.com/jdhruv1503/Brainiac
Stars: 33
Language: Python
Description: Agentic AI-driven Quantitative Alpha Builder. Streamline alpha generation with autonomous research navigation and backtesting.
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Autonomous
Summarized on: 2025-08-01 10:02:33
-->

# 🌐 Brainiac Project Summary

## 🔖 Repository Overview
**Repository:** jdh ruv1603 / Brainiac  
**URL:** https:// github.com /jdhru v15 03/Brian iac  
**Stars:** 0  
**Primary Language:** Not specified  
**Topics:** None  
**Description:** No description provided  

## 🧭 Category
Primary Category:
- **Reflection & Adaptability**
  - Systems capable self-refection, learning and adaptability over time.
  - **Evidence:** Found keywords such as "learning", "reinforcement learning", and "continuous learning".
- Additional relevant categories:
  - Autonomous

---

## 📘 Description
Brainiac is an agential AI-driven quantitative alpha builder designed to automate the generation and optimization of financial alpha signals. It combines advanced NLP techniques, agentic AI systems, and integration with financial platforms like WorldQuant’s BRAIN to enable seamless alpha creation, parsing, and back-testing. The system supports continuous learning, allowing it to refine its output over time by analyzing financial research and adapting to new data inputs.

The project includes a Mermaid diagram illustrating the workflow from data scraping to backtesting, emphasizing the modular and adaptive nature of the system.

---

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.

---

### 🧩 Method/Architecture
The system follows a modular pipeline consisting of several stages:

1. Data Scraping & Analysis:
   - Utilizes NLP to analyze financial research documents.
   - Extracts actionable insights for generating alpha signals.

2. Alpha Generation:
   Based on the Langchain framework, it employs reinforcement learning to iteratively refine and optimize alpha signals for profitability.

3. Alpha Parsing:
   Converts optimized alphas to WorldQuant FAST expression language using RAG-based methods for dataset alignment.

4. Dataset Retrievals:
   Leverages RAG techniques to fetch relevant datasets corresponding to each generated alpha.

5. Backtesting:
   Integrates with Worldquant's BRAINT platform for automated back-testing and performance evaluation.

The system uses external APIs from Llamaparse and Deepinfra for document parsing and model inference respectively.

---

#### 🛠️ How to use
To get started with Brainiack, follow these steps:

1️⃣ **Installation**
```bash 
git clone git@github.com:jdhruvh1593/brainiac.git
cd Brainiac
pip3 install - r requirements.txt 
```

2️⃝ **Configuration**
- Place your Worldquant BRAIN API credentials in JSON format within the `simulation/creds/` directory.
- Configure `LLAMAPARSE_API_KEYS`, `DEEPIFRA_API_KEY` via environment variables.

3️⹂ **Usage**
- Add financial research PDF files to `Alpha Generator/Research PDFs`.
- Add strategy texts to `Alphagen erator/Strategie s`.
- Run `watchdog.py` to monitor for updates and trigger alpha generation and testing.

Example command:
```bash  
cd Simulation 
python3 m ain.py
``` 

---

## ✍️ Citation  
No citation information was provided in the repository.