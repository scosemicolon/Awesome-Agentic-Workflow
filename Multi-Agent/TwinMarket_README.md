<!-- Original Repository Metadata
Repository: TwinMarket
URL: https://github.com/TobyYang7/TwinMarket
Stars: 39
Language: nan
Description: [ICLR 2025 Financial AI Workshop] A multi-agent framework that leverages LLMs to simulate socio-economic systems
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning
Summarized on: 2025-08-01 08:44:12
-->

# Twin Market: A Scable Behavioral And Social Simulation For Financial Markets(0 ⚪)

## 🌐 Repository Link  
https:// github.com / TobyYang8 / TwinMarket  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous agents interacting to model complex behaviors  
- **evidence**: Found keyword: "multi-agent"  
- Additional relevant categories: Planning & reasoning  

## ✍️ Description  
Twin Market is a scalable simulation framework designed to model socio-economic dynamics in financial markets by leveraging Large Language Model (LLM)-based agents. It simulates individual investor behavior, social interactions among agents, and emergent market phenomena like bubbles, volatility, and crashes. The framework uses the Belief- Desire- Intention (B-D-I) model to capture cognitive processes, while also incorporating behavioral biases and social networks to reflect real-world market dynamics. Visuals include diagrams showing the framework overview, data sources, and experimental results related to information propagation, belief divergence, and market turbulence.

## 📘 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.

## 🔧 Method/ Approach  
The framework employs the **Multi-Agent System (MAS)** paradigm, where agents operate based on a **Beliefs-Desires-Intentions (BDi)** model to make decisions. Each agent has:  
- Beliefs about the market state  
- Desires representing goals or preferences  
- Intentions defining specific actions taken  

Agents exhibit **behavioral biases** (e.g., overconfidence, herdling) to mimic real human traders. They interact via a **dynamic social network**, where connections are formed based on trading similarities and updated with a **time decay factor**. The system also models **information propagation** through the social graph, including mechanisms for:  
1. Information aggregation  
2. Opinion leader emergence  
3. Echo chamber formation and polarization  

Data integration comes from real-world sources like XueQiu (social media for investors), CSMar (stock market database), and news platforms. These datasets are preprocessed to form a joint probability distribution for training and simulation.

## 💡 How to use  
Unfortunately, no detailed installation instructions or usage examples were provided in the repository. However, based on standard practices for such frameworks, you would typically:  
```bash
# Clone the repository
git clone https:// github .com / Toby Yang7 / Twin Market

# Install dependencies (assuming Python-based)
pip install -r requirements.txt

# Run the simulation (example command)
python run_simulation.py --config config.yaml
```

## 🎓 Citation  
No citation information was provided in this repository.