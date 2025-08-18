<!-- Original Repository Metadata
Repository: pirateAI
URL: https://github.com/hu-po/pirateAI
Stars: 88
Language: Python
Description: Pirate trainer (Deep Learning, Autonomous Agents, 3D, Unity, Hyperopt, Keras)
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Autonomous
Summarized on: 2025-08-01 03:51:19
-->

# pirateAI (1 ⭐)  

## 🔊 Repository Link  
https://www.github.com/hugop/pirateai  

## 🧩 Category  
**Primary category: Reflection and Adaptation**  
- Systems that evolve through iterative learning and adaptation  
- **Other relevant categories:** Autonomous, Reinforcement Learning  

## ✍️ Description  
Pirate AI is a simulation-based project that develops autonomous agents ("pirates") in a virtual environment. The agents compete to locate a hidden treasure, with the most successful ones being promoted within a hierarchical structure known as a "ship." The project combines reinforcement learning, hyperparameter tuning, and evolutionary strategies to improve agent performance over time. Key components include Unity-based environments, Keras models, and a SQLite database tracking agent progress. Visual aids like diagrams and screenshots illustrate the environment and model architectures.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.  

### 🧠 Method / Approach  
The project employs a hybrid approach combining **reinforcement learning**, **hyperparameter optimization**, and **evolutionary selection** to develop effective agents. Here's a breakdown of the methodology:  

1. **Environment Setup**:  
   - Uses Unity ML-Agents to simulate a 2D island environment where agents (represented as pirates) navigate to find a treasure.  
   ```markdown
   - Pirates are spawned in pairs and compete to reach the treasure. 
   - The winner gains rank within the ship, while losers are eliminated. 
    ```

2. **Model Architecture**:  
    - Utilizes convolutional neural networks (CNNs) for processing visual inputs (12x12 RGB images).  
    ```markdown  
    Examples of models include:  
    * ff_a3C (based on encoder design from "Learning to navigate complex environments")  
    ```
    - Leverages pre-trained models like Xception and ResNet50 for feature extraction.  

3. **Training Process**:  
     - **Hyperparameter Optimization**: Uses `hyperopt` to search for optimal configurations (e.g., learning rates, batch sizes, layer counts).  
     ```markdown   
     - Validation loss (from cross-entropy) is used as the primary metric during training.  
     ```
     - Best-performing models are selected and added to the "ship" database.  

4. **Evaluation and Selection**:  
      - Selected models are deployed in a "marooning" game where they compete against each other.  
      ```markdown    
      - Winners gain points (saltyness), while losers get removed.  
       ```
      - Performance metrics like "saltynessed" are used to evaluate real-world effectiveness rather than purely relying on training loss.  

5. **Iterative Improvement**:  
       - Alternates between training new models and testing existing ones in the environment.  
        ```markdown     
        - This cycle allows for continuous refinement of both models and hyperparameters.  
         ```

## 🛠️ How to Run  
To run the project, follow these steps:  

### Prerequisites  
Ensure you have the following installed:  
```bash
pip install tensorflow==2.x keras hyperopt unity-machines-learning-agent
```
> Note: The project may require a custom fork of Unity ML Agents, which might not be actively maintained.  

#### Steps to Run:  
1. Clone the repository:  
   ```
   git clone https://www.gitub.com/hugo-p/pirateAi
   cd pirateAI
   ```

3. Set up the Unity environment:  
  - Download and configure the Unity ML-Agent package.  
  > Note: Specific Unity versions or dependencies may be required.  

2. Train Models:  
Use `hyperparam_optimization.py` to run hyperparameter searches:  
```
python hyperparam_optimizations.py
```

3.Run Simulation:  
Deploy trained models in the Unity simulation:  
 ```
 python run_simulation.py
 ```

4. Monitor Progress:  
Check the TensorBoard logs for training metrics:  
 ```bash
 tensorboard --logdir=logs/
 ```

### Notes:  
- The project is no longer actively maintained, so compatibility issues may arise.  
- Ensure sufficient GPU resources for training; otherwise, consider reducing model complexity.  

---

## 📘 Citation  
No citation information was provided in the repository.  

--- 

Let me know if you'd like help setting up the environment or debugging the project!