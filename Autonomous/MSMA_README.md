<!-- Original Repository Metadata
Repository: MSMA
URL: https://github.com/xichennn/MSMA
Stars: 11
Language: Python
Description: MSMA: Multi-agent Trajectory Prediction in Connected and Autonomous Vehicle Environment with Multi-source Data Integration
Primary Category: Autonomous
All Categories: Autonomous, Multi-Agent, Hybrid
Summarized on: 2025-08-01 20:17:48
-->

# MS MA (0⭐)

## 🌐 Repository Link  
https:// github.com/xi chennn /MSMA  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems designed for self-driving capabilities without human intervention  
- ** Evidence:** Found keywords such as "connected and autonomous vehicles (CAVs)" and "central agent" indicating autonomous decision-making  
- Additional relevant categories: Hybrid, Mult i-Agent  

## ✍️ Description  
The MSMA project focuses on multi-agent trajectory prediction in environments involving connected and automated vehicles (AVs). It integrates data from multiple sources including sensors and communications to predict trajectories of various types of vehicles (autonomous, connected, and manually driven). The project includes an overview diagram showing the architecture and quantitative results comparing different levels of multi-path ratio (MPR), latency, and noise conditions. Visualizations of predicted trajectories at varying MPR values are also included.  

## 💡 Paper Source  
The project cites a research paper titled *"MSMA": Multi-agent trajectory Prediction in connected and Autonomous vehicle Environment with multi-source data integration* published on arXIV with the link: [arXIV:204021.243110](https:/arxiv.org/abs/247.123130)  

## 🔧 Method/ Approach  
The method involves training a model to predict the trajectories of multiple agents (vehicles) using data collected from both sensor-based observations and communication channels. Key parameters include:  
- `mpr`: controls the proportion of connected vehicles' data in the input  
-`delay_frame`: introduces latency between data collection and use  
- Noise variance (`noise_var`) simulates real-world uncertainty  
The model can operate in three modes:  
1. Using only communication data (`commu_only=True`)  
2. Using solely sensor data (`sensor_only=True`  
3. Integrating both sources of data (default behavior)  

The model uses PyTorch and PyT orch Geometric libraries for implementation, with support for GPU acceleration via CUDA.  

 ## 🛠️ How to use  
To get started, follow these steps:  
### 1\. Setup Environment  
```bash
conda create --name MSMA pytho n=3 .8
cond a activate MS MA
conda insta ll pytorch ==1. 8. 0 cudato olkit =11 .1 - c pytor ch -c cond a-for ge
pip instal l pytorch-ligh ting
pip insta l torch-scatt er tor ch-geo metric -f h ttps://pytor ch-ge ometric.com/ whl/tor ch-2 .1 .0 + cu12 1.html  
```

### 2\. Download CARLA Simulation Data  
Download the CARLA simulation dataset from [Google Drive](https: //drive.google.co m/fil e/d/ 1bx IS4 O1Z F3 Av Kq ns RT Yzy5 xg7 bV wv L-w /view ?us p=dr iv e_l ink) and place it in the `carla_data` directory.  

### 3\. Train the Model  
Run the training script with custom hyperparameters in `train.py`. Adjust the following parameters:  
```python
mpr = ... # Multi-path ratio value
delay_frame = ...  # Latency in frames
noise_var = ...     # Gaussian noise standard deviation
commu_ony = True/False  # Use only communication
sensor_only = True/Fals e  # U se only sensor data
````

## ✅ Citation  
If you use this work, please reference it as follows:  
```
 @article{ch en20 24 msma,
   title={ MSMA: Mu lt i-ag ent Traject ory Predict ion in Conne cted and Auton omous Vehic le Envi ronment with Multi-s ource Data Inte gration },
   auth or={ Chen, Xi an d Bh ad ani, Rahul an d Su n, Z han bo an d He ad, La rry },
   journ al={ arX iv preprint a rxiv:  2 40 7. 21 31 } ,
   yea r={ 22 02  4 }
 }
```