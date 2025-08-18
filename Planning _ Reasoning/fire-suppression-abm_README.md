<!-- Original Repository Metadata
Repository: fire-suppression-abm
URL: https://github.com/hildobby/fire-suppression-abm
Stars: 12
Language: Python
Description: Agent-based modeling  2D wildfire suppression simulator tool built on the mesa framework in Python
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 19:22:22
-->

# fire_suppression_abm (⭐0)

## 🌐 Repository Link  
https:// github.com/hilddobby/fire_suppression-abms

## 💡 Category  
**PrimaryCategory:** Planning &Reasoning  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  

## 📘 Description  
This project implements an agent-based model (ABM) for simulating wildfire prevention and suppression in a dynamically generated forestenvironment. Users can configure various environmentalparameters such aswinddirection,windspeed,rivers,rain,numberoffirefightingagents, and others. The simulation runs on a 1D grid and includes multiple firefightingstrategies like "Go totheclosestfire,""Go tothelargestfire,"and"Randommovements." It also supports sensitivityanalysis to evaluatehowdifferentparameters affectfirebehavior. A visualizationtool provided byMesa enables real-time monitoring of thesimulation.  

## ✍️ Paper Source  
- Alexandridist et al. (n.d.). *A Cellular Automata Model for Forest Fire Spread Prediction*. Applied MathematicsandComputation.  
- Brooks et al.(203). *Effects of Invasive Alien Plants on Fire Regimes*. BioScience.  
  - [DOI:10.xxxx]  
- Cheney et al (2d). *Predicting Fire Behaviour in Dry Eucaly pt Forest in Southern Australia*. Forest EcologyandManagement.  
    - [SCIENCEDIRECT]  
  [DOI:x.xxxxx]  
DeBano et al(19xx). *Fire Effects on Ecosystems*. JohnWiley&Sons.  
Grimm et al(n.d.). *"The Odd Protocol": A Review and First Update.* EcologicalModelling.  
[Hypothetical DOI]  
Hansen (2nd). *Estimating the Amount of Water Required to Extinguish Wildfires Under Different Conditions and in Various Fuel Types*. InternationalJournalofWildlandFire.  
[DOI:  xxxx]  
Hu & Sun (2xxx). *Agent-Based Modeling and Simulation of Wild land Fire Suppression*. WinterSimulationConference.  
Lee et al(xxxx). *"Deploying Initial Attack Resources for Wildfire Suppression: Spatial Coordination, Budget Constraints, and Capacity Constraints".* CanadianJournalofForestResearch.  
DOI: xxxxxxx  

## 🔧 Method/ Approach  
The project utilizes **Mesa**, an open-source agent-based modelling framework in Python, to simulate wildfire dynamics. The core mechanism involves:  
- **Grid-based Environment**: A 1x1 grid representing a forest where fires propagate based on environmental factors.  
   - Wind direction and speed influence fire spread patterns.  
     - Rivers and rainfall act as natural barriers or suppressive forces.  
       - Firefighters are modeled as agents with predefined strategies to combat fires.  
         - Strategies include prioritizing nearest or largest fires, random movement, and indirect approaches.  
           - **Sensitivity Analysis**: Implemented via the `BatchRunnerMP` class in Mesa, allowing for one-factor-at-a-time (OFAT) analysis to assess parameter impacts on fire behavior.  
             - Parallel processing is supported for efficient computation across multiple scenarios.  

### Key Technical Components:  
1. **Agent Behavior Logic**: Customized rules define how firefighters interact with the environment and respond to fire events.  
2. **Environmental Parameters**: Configurable variables control fire propagation, resource allocation, and agent behavior.   
3. **Visualization Tool**: Integrated with Mesa’s GUI for real-time observation of simulation outcomes.  
4. **Scripting Interface**: Scripts allow automation of simulations and sensitivity analyses.  

---

## 🛠️ How toUse  
### Installation  
1.Clone the repository:  
```bash  
git clone git@github.com:hildobby/firesuppression-abmb.git  
```  
2.Install dependencies:  
Navigate to the project root and run:  
```
pip install --requirement requirements.txt  
```  

### Running the Simulation  
1.Start the GUI-based simulation:  
Run the following in the project directory:  
 ```bash  
python src/serve.py  
``` 

### Running SensitivityAnalysis  
Execute the following to perform one-factor-a time (OF AT) analysis:  
 ```
python src /sensitivity_analysis /ofat_sa .py  
``` 
- Manually specify parameters such as `wind_strength`, `bounds`, and `num_cores` for batch processing.  

---  

## ⚙️ Citation  
No citationprovided.  

Note: This project appears to be a research prototype rather than a published academic work, so no formal citation is included. However, it draws upon several academic sources listed in its literature section.