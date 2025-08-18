<!-- Original Repository Metadata
Repository: Motion-Prediction-of-Agents-in-the-Vicinity-of-Self-Driving-Car
URL: https://github.com/AmeyDeshpande97/Motion-Prediction-of-Agents-in-the-Vicinity-of-Self-Driving-Car
Stars: 8
Language: Python
Description: The goal of the project was to predict the motion of an autonomous vehicle and the surrounding agents given their trajectory for the past one second. For this, we used rasterized images as an input to a CNN baseline. To the given parameters, we added the velocities along x and y direction. This helped predicting instantaneous velocity of the agent at every time step. In addition, the baseline was modified by adding an LSTM decoder to study their impact on predictions. Instantaneous velocity was an added parameter for the model and predicting instantaneous velocities can be used to improve the motion prediction of the agents and can facilitate agent interaction and cooperative driving
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-02 00:13:42
-->

# Motion Prediction of Agents in the Vicinity of Self-Driving Car (0⭐)

## 🌐 Repository Link  
https:// github.com/ AmeyDes hpande9 7/Mot ion-P redicti on-of -Ag ents-i n-th e-V icin ity-o f-Se lf-D riving -Car  

## 🧩 Category  
**Primary Cat egory: Autonomo us**  
- Systems designed for self-driving vehicles and autonomous navigation  
- **Evi dence**: Found keyword s: auton omous, self-dri ving car, motion pred iction  

## ✍️ Description  
This project focuses on predicting the motion trajectories of agents (such as other vehicles, pedestrians, etc.) around a self-driving car using historical trajectory data. The model leverages rasterized image inputs processed through a Convolutional Neural Network (CNN) baseline, augmented with velocity features in both x and Y directions. An additional LSTM decoder is integrated to explore its impact on predictive accuracy. Predicting instantaneous velocities aids in improving motion forecasts and supports cooperative driving scenarios.

## 📘 Paper Source  
No paper sour ce mentioned  

## 🔍 Method / Approach  
The project employs a hybrid deep learning approach combining CNNs and LSTMs for motion prediction:  
- Input: Rasterized images representing the environment, combined with velocity vectors from historical trajectories.  
- Model Architecture: A CNN serves as the encoder to process spatial data, while an LSTM-based decoder captures temporal dependencies.  
Key innovations include:  
1. Integration of instantaneous velocity as an explicit feature.  
2. Evaluation of LSTM's effectiveness in enhancing motion prediction accuracy.  
3. Application of predicted velocities for improved agent interaction modeling in autonomous driving contexts.

## 💡 How to U se  
Due to limited documentation, specific installation and usage instructions are not explicitly provided. However, typical steps may involve:  
```bash
# Clone the repository
git clone https:// github .com/A meyDes hpand e97 /Motion -Predictio n-of -Agents -in -the -Vicinity -of -Self -Driving -Car

# Install required dependencies (example)
pip install torch torchvision numpy matplotlib
```
Usage would likely involve running training scripts that load datasets, preprocess rasterized inputs, and train the CNN-LSTM model. Further experimentation would require modifying hyperparameters and evaluating performance metrics such as Mean Absolute Error (MAE).

## 🎓 Citation  
No citation provid ed