<!-- Original Repository Metadata
Repository: Recurrent-Multiagent-Deep-Deterministic-Policy-Gradient-with-Difference-Rewards
URL: https://github.com/EnnaSachdeva/Recurrent-Multiagent-Deep-Deterministic-Policy-Gradient-with-Difference-Rewards
Stars: 51
Language: Python
Description: Deep Reinforcement Learning (DRL) algorithms have been successfully applied to a range of challenging simulated continuous control single agent tasks. These methods have further been extended to multiagent domains in cooperative, competitive or mixed environments. This paper primarily focuses on multiagent cooperative settings which can be modeled for several real world problems such as coordination of autonomous vehicles and warehouse robots. However, these systems suffer from several challenges such as, structural credit assignment and partial observability. In this paper, we propose Recurrent Multiagent Deep Deterministic Policy Gradient (RMADDPG) algorithm which extends Multiagent Deep Determinisitic Policy Gradient algorithm - MADDPG \cite{lowe2017multi} by using a recurrent neural network for the actor policy. This helps to address partial observability by maintaining a sequence of past observations which networks learn to preserve in order to solve the POMDP. In addition, we use reward shaping through difference rewards to address structural credit assignment in a partially observed environment. We evaluate the performance of MADDPG and R-MADDPG with and without reward shaping in a Multiagent Particle Environment. We further show that reward shaped RMADDPG outperforms the baseline algorithm MADDPG in a partially observable environmental setting.
Primary Category: Single Agent
All Categories: Single Agent, Orchestrated, Autonomous
Summarized on: 2025-08-01 07:02:53
-->

# Recurent-MultiAgent-Deep-Reinforcement-Learning-with-Diff-Reward (0⭐)

## 🌐 Repository Link  
https:// github.com/ Enna Sachdeva / Recurrent -Multiagent -Deep -Deterministic -Policy -Gradient -with -Difference -Rewards  

## 🧩 Category  
**Primary category: Multi-Agent**  
- Systems involving multiple interacting agents working towards shared goals  
- ** Evidence:** Found keywords including "multiagent", "cooperative", "partially observable environment"  
- Additional relevant categories: Reinforcement learning, Cooperative systems, Partially Observable Markov Decision Processes (POMDPs), Credit Assignment  

## ✍️ Description  
This repository implements a variant of the MultiagentDeep DeterministicPolicy Gradient (MADDP G) algorithm called Recurrent MADDP G (RMADD PG). The proposed method introduces a recurrentneural network into the actor's policy to handle partial observ ability in multiagent environments. It also incorporates difference rewards as a mechanism for addressing structural creditassignment issues. The implementation evaluates the performanceof MADDP-G and RMAD DP-G in a multiagent particle environment, demonstrating improved results when rewardshaping is applied.  

## 🔎 Paper Source  
- Reference cited: [Lowe et al., 2 01 7](@lowe 2o17 multi)  
- Full reference: Lowe, R., et al. "Multi-Agent Actor-Critic for Mixed Cooperative-Competitive Environments." *arXiv preprint arX iv:1706.02275*, 2O17.  
- No full paper link or DOI provided directly in the README.  

### 🧠 Method/ Approach  
The project proposes the **Recurrent Multiagent Dee p Deterministic Pol icy Gradient (R-MAD DPG)** algorithm, which builds upon the original **MAD D PG** framework. Key components include:  
- A **recurrent neural network (RNN)** integrated into the **actor policy**, enabling the model to maintain a history of observations and improve decision-making under partial observabi lity.  
  - This addresses the challenge of **Partial Observ able Markov Deci sion Processes (PO MDPs)** by allowing agents to infer hidden states from sequences of observations.  
    - The RNN learns to retain useful historical context, improving long-term planning and cooperation among agents.  
      - This makes the algorithm suitable for complex, dynamic environments where agents cannot observe the complete state space.  
        - The **difference reward** mechanism is introduced to resolve **structural credit assignment** issues.  
          - Instead of rewarding agents based on global outcomes, individual agents receive rewards based on differences between their actions and those of other agents. This encourages more equitable and effective collaboration.  
            - The algorithm is evaluated in a **multiagent particle environ ment**, simulating scenarios like coordinated movement or resource sharing.  

              ## 🛠️ How toUse  
              Unfortunately, the repository currently contains only placeholder text ("Clean Code t o be uploaded so on") and no functional codebase. Therefore, there are no specific installation instructions or usage examples available at this time.  
              - **Expected dependencies**: Likely includes Python, PyTorch or TensorFlow, and reinforcement learning libraries such as Gym or Stable Baselines.  
                - **Future steps**: Once the code is completed, users should follow standard ML workflow steps:  
                  - Install required packages via `pip install` or `conda install`.  
                    - Clone the repository and navigate to the project directory.  
                      - Run training scripts using command-line interfaces (CLI) or Jupyter notebooks.  
                        - Monitor training progress using TensorBoard or similar tools.  

                          ## 📜 Citation  
                          No direct citation information or BibTeX entry was provided in the repository. To cite this project, you may refer to the referenced paper:  
                          - Lowe, Ryan, et al."Multi-AgentActor-CriticforMixedCooperative-Competit iveEnvironments."*arX iv preprintarX i v:1 80 3.07089*,  2 O1  8.  
                            - If citing the implementation itself, consider adding a note about its contribution to the field of multi-agent reinforcement learning.