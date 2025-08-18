<!-- Original Repository Metadata
Repository: Awesome-Traffic-Simulation
URL: https://github.com/zachytong/Awesome-Traffic-Simulation
Stars: 38
Language: nan
Description: Autonomous driving traffic agent/scene simulation/generation
Primary Category: Autonomous
All Categories: Autonomous, Hybrid, Multi-Agent
Summarized on: 2025-08-01 08:58:29
-->

# AwesomeTrafficAgentSceneSimulationForAutonomousDriving (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/zackytong /Awesome-Trafficsimulation  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems designed for full autonomy in navigation and decision-making  
- **evidence**: Keywords like "autonomous driving" and "traffic simulation" indicate focus on autonomous systems  
- Additional relevant categories: Hybrid, Mult-Agent  

## ✍️ Description  
This repository serves as a curated list of research papers and projects focused on **data-driven traffic simulation**, particularly for **autonomous vehicles**. It includes topics such as **learning-based traffic agent modeling**, **scene generation**, and **adversarial trajectory generation**. The collection highlights both general traffic simulators and specialized models targeting **safety-critical behaviors**. Contributions are encouraged to expand the list of projects and methodologies.  

## 💡 Paper Source  
The repository lists numerous research papers focusing on traffic simulation and autonomous driving. Key sources include:  
- [Generative ActiveLearning for Long-Tail Trajectroy Prediction viaControllable Diffussion Model](https:/arxiv/org/abs25722215)  
- Long-Term Traffic Simulation With Interleved Autoregressice Motion And Scenario Generation  
- AdvBMT:Bidirectional MotionTransformer ForSafety-CriticalTrafficScenarioGeneration  
- RIFt:Closed-LoopRLFine-TuningForRealisticAndControllableTrafficSimulation  
- RAde:LearningRisk-AdjustabledrivingEnvironmentViaMulti-AgentConditionalDiffusion  
- Building Reliable Sim Driving Agents By Scaling Self-Plays  
- SafetyCriticalTrafficSimulationWithGuidedLatentDiffusionModel  
- LangTraj:Diffusion Model And Dataset For Language-Condioned TrajectorySimulation  
...and many others listed in chronological order.  

All papers are sourced from **arXIV** and have corresponding project websites or GitHub repositories where applicable.  

### 📖 Selected Papers Summary  
| Title | Link | Notes |
|-------|------|--------|
| GenerativeActiveLearningforLongTailTrajectoryPredictionviaControllableDiffusion | [arXriv](https:///arxivorg/abs//25/07/22/61/5) | Focuses on controllable diffusion models for long-tail trajectory prediction |
| LongTermTrafficSimulationwithInterleavedAutoregressiveMotionandScenarioGeneration | [ArXiv]([https:///arxiv/abs/) | Combines motion prediction and scenario generation for long-term simulations |
| AdvBmt:BidirectionalmotiontransformerforSafetyCriticalTrafficScenariogeneration | [ARXIV](https: //arxiv org/abs 25 06 09 48 5) |
| RIFT:ClosedLoopRlFinetuningforRealisticandControllableTrafficsim | [https:// arxiv org abs 24 05 33 44] | Uses reinforcement learning for realistic traffic simulation |
| RADE:LearingRiskAdjustableDrivingEnvironmentViaMultAgentConditionalDiff | [http://arx iv.org/ abs 02 03 17 8] | Conditional diffusion for risk-adjustable environments |

## 🔧 Method/ Approach  
The primary methodological focus is on **generative models**, particularly **diffusion models**, for **traffic scene generation** and **agent behavior modeling**. Techniques include:  

- **Diffusion Models**: Used for generating realistic and controllable traffic scenarios, often conditioned on natural language or other inputs.  
- Reinforcement Learning (RL): Applied for fine-tuning agents to simulate realistic driving behaviors.  
  - Example: RIFT uses closed-loop RL for training traffic agents.  
    - **Methodology**: Training agents through iterative refinement using real-world feedback.  
      - **Key Concept**: Closed-loop RL enables agents to learn from simulated interactions.  
        - **Implementation**: Requires environment interaction and reward shaping.  
          - **Use Case**: Training autonomous vehicles to handle complex traffic situations.  
            - **Outcome**: Improved safety and realism in traffic simulations.  
              - **Tools**: PyTorch, TensorFlow, etc., depending on the specific implementation.  
                - **Advantages**: High flexibility and adaptability to different traffic conditions.  
                  - **Limitations**: Computationally intensive and requires large datasets.  
                    - **Applications**: Autonomous vehicle testing, safety validation, and scenario design.  
                      - **Future Directions**: Integration with real-time data and hybrid approaches combining multiple techniques.  

- Multi-Agent Systems: Emphasize interactions between multiple agents (vehicles, pedestrians, etc.) to simulate complex urban environments.  
   - **Example**: RADE uses conditional diffusion for multi-agent environments.  

These methods aim to improve the **realism**, **control**, and efficiency of traffic simulations for **self-driving systems**.  

---

## 🛠️ How to use  
While no direct codebase is hosted here, the repository provides **links to GitHub projects** and associated **research papers** that can be explored further. To get started:  

1. **Explore the Papers**: Review the list to understand current trends and methodologies in traffic simulation.  
2. **Visit Project Websites**: Many linked projects provide detailed documentation and codebases.  
3. **Contribute**: Add new papers, projects, or tags to help grow the community resource.  

For those interested in implementing these methods:  
```bash
# Example: Clone a sample project (replace with actual repo name)
git clone https:// github .com / OpenDriveLab / Nexus
cd Nexus
pip install -r requirements.txt
python run_simulation.py
```

---

## ⚙️ Citation  
No citation information was explicitly provided in the README. However, contributions to this repository should follow standard academic practices when citing referenced papers. Users are advised to consult the original publications for proper citations.