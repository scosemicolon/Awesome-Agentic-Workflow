<!-- Original Repository Metadata
Repository: Motion-Prediction-for-Autonomous-Vehicle
URL: https://github.com/aaronzguan/Motion-Prediction-for-Autonomous-Vehicle
Stars: 15
Language: Python
Description: agent car's trajectory prediction for autonomous vehicles using Lyft dataset
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation
Summarized on: 2025-08-01 17:24:49
-->

# Motion_prediction_for_Autonomous_Vehicles (0 stars)

## 🌐 Repository Link  
https:// github.com/aaronzguan /Motion-Predication-for-Automotive-Vehicle  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems that operate independently without human intervention  
- ** Evidence:** Found keyword: autonomous  
- Additional relevant categories: Reflection & Adaption  

## ✍️ Description  
This project implements a motion prediction model for autonomous vehicles as part of CM U 1 68 24 course. It uses a simple convolutional neural network (CNN) regression pipeline to forecast agent motions. The model supports multiple backbone architectures including ResNet 28 , Xception 41 , and Dense Net 12 1. The project relies on the L5KIT toolkit and requires the Lyft motion prediction dataset for training and evaluation. A visualization example is included showing predicted motion paths.  

## 🔎 Paper Source  
No paper sources mentioned  

## 💡 Method/ Approach  
The project employs a regression-based CNN framework to predict future motion trajectories of agents (such as vehicles and pedestrians). Key components include:  
- Multi-channel image inputs for context-aware predictions  
- Negative log- likelihood loss function for training optimization  
- Support for several pre-trained backbone networks (ResNet2 8, XC eption41 and DenseN et12 )  
- Integration with the L 5KIT toolbox for data handling and processing  

## ⚙️ How to use  
To run the model, follow these steps:  
1. Clone the L yft toolkits:  
```bash
git clone https ://github.com /lyft /l5kit .git  
cd l5ki t /l 5ki  
```
2. Install dependencies:  
If facing package resolution issues, modify the setup.py and run:  
``bash
pip install - e . "[ dev ]"  
```

3. Download the Lyft Dataset via Kaggle:  
 ```bash
kaggle competi tions down load - c lyft -motion -prediction -autonomous -vehicles  
`` `
4. Unzip the downloaded files to obtain the required directory structure.  
5. Configure the dataset paths in `train .py` and modify the configuration parameters in `age nt_motion_config .yaml`.  
6. Train the model using:  
`python train .py`

## 📘 Citation  
No citation information provided