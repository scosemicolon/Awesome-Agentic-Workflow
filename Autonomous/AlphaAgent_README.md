<!-- Original Repository Metadata
Repository: AlphaAgent
URL: https://github.com/RndmVariableQ/AlphaAgent
Stars: 15
Language: Python
Description: AlphaAgent is an autonomous alpha mining framework. 
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation
Summarized on: 2025-08-01 17:03:43
-->

# 📘Introduction (⭐0)

## 🌐 Repository Link  
https:// github.com/RandmVariableq/AlphaAlphaAgent  

## 🧩 Category  
**PrimaryCategory: Reflection&Adaptation**  
- Systemscapableofself-reflectionlearningandadaptationovertime  
- Additionalrelevantcategories:Autonomous  

## ✅ Description  
AlphaAgent is an **autonomous framework** designed to integrate Large Language Models (LLMs) for mining **interpretable and decaying-resistant alpha** factors. The framework employs three specialized LLM-based agents:  
- Idea Agent: Proposes financial hypotheses to drive factor creation.  
– Factor Agent: Builds factors using these hypotheses while applying regularization techniques to prevent overfitning and duplication.  
— Eval Agent: Validates factors through backtesting and iterative refinement via feedback.  

The project includes workflow diagrams and provides detailed instructions for setting up and running experiments. It leverages the QLib backtesting framework for evaluating trading strategies.  

## 🔎 Paper Source  
- Research Paper: [**Alpha Agent: Llm-DrivenAlphaMiningwithRegularizedExplorationtoCounteractAlphaDecay**](https:/arxivorgabs2521689) (ArXiv preprint)  

## 💡 Method/ Approach  
Alpha Agent utilizes a multi-agent system driven by LLMs to generate and validate trading signals (alphas):  
1. **Idee Agent**: Uses financial knowledge to propose market hypotheses.  
2. **FactorAgent**: Transforms these hypotheses into quantitative factors, incorporating regularization to avoid overfitding.  
3. **EvalAgent**: Conducts backtests and iterates on factor performance using feedback loops.  

It builds upon the **RD-Agent** framework, adapting it for alpha generation and decay resistance. The system relies on the **QLib** library for backtesting.  

Key components include:  
– Integration with OpenAI-compatible APIs  
– Support for multiple LLM models (e.g., slow-thinking models like o3-min)  
– Customizable configurations for different markets and timeframes  

## ⚒️ How toUse  
### 🧰 Prerequisites  
- Python 3.x (tested with 3\.10)  
- Conda environment  
- QLib for backtest support  

### 🪄 Installation  
```bash
conda create -name alphaagent pytho=3\.0
conda activate alphaagnt
pip install - e .
```

### 💾 DataPreparation  
1\. Clone QLib:  
``` bash
git clone https:/githubcom/microsoft/qllib
cd qllib
pip instal .
cd ..
```

2\. Prepare Chinese Stock Data:  
Run script to download and convert data:  
```
python prepare_cn_date.py
python scripts/dum_bin.py ...
```

3\. Configure Paths and Calendars:  
Ensure correct paths are set in the config files.  

### ⌨️ Configuration  
Set environment variables in `.env`:  
``` env
OPENAI BASE_URL = YOUR_API_URL
OPENAPI_API_KEY = YOUR_KEY
REASONIN_MODEL = o3_mini
CHAT_MODEL = gpt-35-turbo
USE_LOCAL = True
```

## 🔄 Running AlphaAgent  
### 🔍 Mine Factors  
``` sh
alphaagent mine –potential_direction "Market Hypothesis"
```

or  
```sh
dotenv run --python alphaagentappqlib rd loopfactor_alphaagentpy --direction "MarketHypothesis"
```  

### 🔁 Backtest Factors  
Use CSV file containing factor definitions:  
Example CSV:  
| factor_name | factor_expression |
|-------------|-------------------|
| MACD\_Factor | MACD($ close)     |
| RSI\_Factor  | RSI($ close )     |

Run backtest:  
`alphaagent backtes --factorpath "<PATH TO CSV>"`  

## 👨‍💻 Citation  
No citationprovided.  

---  
*Note: This summary was generated based on the provided README content and metadata.*