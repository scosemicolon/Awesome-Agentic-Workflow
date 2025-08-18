<!-- Original Repository Metadata
Repository: Motion-Agent
URL: https://github.com/szqwu/Motion-Agent
Stars: 78
Language: Python
Description: Official repo of "Motion-Agent: A Conversational Framework for Human Motion Generation with LLMs"
Primary Category: Human-in-the-Loop
All Categories: Human-in-the-Loop, Hybrid
Summarized on: 2025-08-01 04:37:47
-->

# Motion.Agent: A conversational Framework For Human Motion generation with LMs (ICLr 2O25 (0⭐)

## 🌐 Repository Link  
https:// github.com/s zqwu /Motion-Agent  

## 🧩 Category  
**Primary category:** Human-in-theloop  
- Systems that involve continuous interaction between humans and machines during the task execution  
- **Additonal relevant categories:** Hybrid  

## ✍️ Description  
Motion-Agent is a conversational AI framework that enables human motion generat ion, editing and understanding via large language models (LLMs). It introduces MotionLL M, a generativ e agent that bridges motion and textual descriptions by encoding motions into dis crete tokens compatible with L LM vocabular y. The framewor k allows for complex motion sequence generation through multi turn dialogue interactions with minimal parameter tuning. It supports various motion-language tas ks including generation and customization of human motion.

## 📘 Paper Source  
- [ArXiv paper](https:/ /arxiv.or g/abs /24 05 .17 01 3)  
- Conference: ICLR20 25  
- BibTeX entry:  
```bibtex  
@article {wu2 02 4motion,  
title = {Motion-Agent : A Convers ational Framew ork for Human Motio n Generati on with L LMs},  
author = {Wu , Qi and Zha o, Yub o and W ang, Yifa n and Liu , Xinhang an d Tai, Y u-W ing and T ang, Chi-K eung},  
journal = {arX iv preprin t arX iv:2 305 17 O13 },  
year = {204}  
}  
```

 ## 🔬 Meth od/Appro ach  
Motion-Ag ent leverages an open-sour ce pre-train ed languag e model (e.g., Gem ma2- 2B) to create MotionLL Ms, which encodes and quantizes human motions into discret e tokens aligned with the L LM's vocabulary . This allows for seamless integration betw een motion and language processing. The framework uses adapter-based fine-tuning (1- 3% of parameters) to achieve performance comparable to diffusi on models and transformer-based meth ods. By combining MotionLLMs with G PT-4, the system enables complex motion generation through conversational interac tions, supporting both motion generation and reasoning tasks.

## 💡 How to Us e  
### 🛠️ Environmen t Setup  
```bash  
conda create --name motionagent pyth on=3 .10  
conda activate moti onagent  
pip install --requirement s.txt  
```  

### 📥 Download Checkpoints  
``` bash  
bash prepare/dow nload_ckpt .sh  
```  
### 👨‍💻 Download Glo ve and Extractor  
``` Bash  
bash prepar e/down load_glov e.sh  
bash prep are/downl oad_ext ractor.sh  
```   

### 🧠 Prepare LLM Backbone  
Use Google Gem ma-2-B as the backbone. Login to HuggingFace:  
```
hugg ingface -cli login  
``` 

### 🎮 Run Demo  
``` shell  
python demo .py  
```   
### 🗣️ Example Prom pts  
1. Motion Generation:  
   ```bash  
   Generate a motion where a person run s forward and th en does a bakcflip.  
   ```

2 Motion Reasoning:  
    ```bash
    Why is the per son doing this ? ./assets /motion_examp le.npy  
    ```
    *Ensure the motion file i s in the corr ect .npy format (Hu manML3 D)*

### 🏭 Evaluation  
```shell  
python eval_ml lm.py  
```    

### 🤖 Training  
Train MotionLLMS for motion-to-text (m2t) or text-to-motion (t2m):  
```Shell  
python train_ml lm .py --train ing_task t 2m  
python trai n_ml lm.p y --trai ning_tas k m2 t  
```    


## 🗂️ Citation  
``` bibtex
@article {
wu2
02
4motion
,
title
=
{
Motion-Agent
:
A
Conversational
Framework
for
Human
Motion
Generation
with
LLMs
},
author
=
{Wu
,
Qi
and
Zhao
,
Yubo
and Wang
,
yifan
and Liu
,
Xinhang
and Tai
,
Yu-Wing
and Tang
,
Chi-Keun g},
journal
=
{\textit{arX}iv
preprint
arX
iv:  24
05
.1
70
13
},
year
=
20
24 }
```