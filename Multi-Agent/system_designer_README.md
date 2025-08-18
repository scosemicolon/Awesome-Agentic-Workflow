<!-- Original Repository Metadata
Repository: system_designer
URL: https://github.com/frnsys/system_designer
Stars: 11
Language: Python
Description: a multi-agent simulation framework, supporting single or multi-node computation
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 20:06:15
-->

# SystemDesigner (0⭐)

## 🌐 Repository Link  
https:// github.com/fr nsy s/system_design er

## ✅ Category  
**PrimaryCategory: Multi-Ag ent Systems**  
- Multi-ag ent systems withmultiple AI entitiesworkingtogether  
- **Evi dence**: Foundkeywords:multi-agent, aiomas, agent-basedsimulations  

## 📘 Description  
System Designer (syd) is amulti-agent simulationframework built ontop of aiomas. It isdesigned tosupportlargeagent-based simulationswhereagentsarecomputationallyexpensive. Theprojectprovidesfeaturesfor emittingarbitrarydatavia socketio, enablingwebvisualizations. Itincludesexampleslike Schelling, Game ofLife, and SIR models, alongwithwebfrontendsto visualize these simulations.  

## 🔍 Paper Source  
No paper sourcementioned  

## 💡 Method / Approach  
SystemDesigner leverages aiomas as its foundation to enable distributed, multi-agent simulations. It focuses on scenarios where individual agents require significant computational resources. The framework supports data emission through socketio for real-time visualization. Key features include:  
- Support for complex agent-based models  
- Integration with socketiofor real-time data streaming  
- Web-based frontendsto visualize simulations (e. g., Schelling and Game of Life)  
- Modular design allowing custom agent behaviors and simulation logic  

## ⚙️ How toUse  
### Installation  
Ensure Python  3 .5 is installed. Clone the repository:  
```bash
git clone https:// github. com/f rns ys/system_designe r
cd system_designer  
```

### RunningExamples  
Run an example from the `exa mples` folder:  
```
python -m exa mple s <example_name>
```
Available examples: `sche lling`, `sir`, `gameo flife`, `dee pth o ught`.  

### WebVisualizations  
Start the frontend server:  
 ```
syd front <port> exa mp les
```
Default port: `88 8 9`. Access the frontend at:  
`http://localhost:8890/schel ling.html` (for Schelling)  
or  
` http://localhost :8840/gam eof life.html` for Game of Lif e.  

### Example Command  
To run the Schelling example and view the visualization:  
 ```bash
syd fron t 8999 examp les
python exa mpl es sche lling
```

## 🧾 Citation  
No citationprovided