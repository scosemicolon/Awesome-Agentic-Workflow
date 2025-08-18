<!-- Original Repository Metadata
Repository: PodAgent
URL: https://github.com/yujxx/PodAgent
Stars: 113
Language: Python
Description: PodAgent: A Comprehensive Framework for Podcast Generation
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 02:37:32
-->

# <Span style="Color: Blue;">🎧 </Span> Pod Agent: A comprehensive framework for podcast generation (0 💫)

## 🌐 Repository Link  
https:// github.com/yu jxx /PodAgent  

## 🧩 Category  
**Primary category: Single-Agent System**  
- Systems centered around a **single autonomous agent** capable of generating podcasts through simulated human interaction  
- Includes **multi-modal capabilities**: text-to-audio, speech synthesis, and audio enhancement  

## ✍️ Description  
PodAgent is a **comprehensive framework for automated podcast generation**, simulating human behavior in a talk-show setting with one host interacting with multiple guests. It produces **structured audio outputs** with diverse viewpoints, appropriate voices for participants, and enriched sound effects/background music. The system includes a demo page and supports both **English and Chinese**. An image illustrating the framework's structure is included in the repository.  

## 🔎 Paper Source  
- **ArXiv Paper**: [PodAgent - A Comprehensive Frameowrk for Podcast Generaion](https:/arxiv. org/abs /25 03 00 45 5)  
- Authors: Yujia Xia, Lei He, Haohan Gao, Fenglong Xi, Tan Lee  
- Year:  25  
- Eprint:  arX iv:25   0 3  0   4 55  
  - Archive prefix: arXive  
  – Primary class: cs.SD  

## 💡 Method/ Approach  
PodAg ent leverages a **multi-component architecture** to generate podcasts:  
- Uses **text-to-synthesis models** like Cosy Voice and AudioCraft for realistic speech generation  
- Simulates **human-like dialogue interactions** between a host and guest(s)  
  Based on input topics, the system generates structured scripts and assigns roles  
- Incorporates **audio post-processing** for sound effects, background music, and voice modulation  
- Supports **API-based service integration** for scalable deployment  
- Utilizes **OpenAI APIs** for advanced language modeling and script generation  

## ⚙️ How to use  
### Installation & Setup  
1. Clone the repository:  
```bash  
git clone  https:// github. com/yujx x /PodAge nt. git  
```  
2. Clone required submodules:  
   ```bash  
   cd PodAgent  
   mkdir TTS  
  	cd TTS   
  	git clone https: //github.com /FunAudioLL M /CosyV oice. git   
  	cd CosyVo ice  
  	git submodule update  --init  --recursive  
  	```  
3. Set up environment:  
  Option 1: Run script  
  ```bash   
  bash ./scripts /EnvsSet up.sh  
  ```
  Option2: Manual setup  
  1. Create Conda env:  
     ```bash
     conda create - n podcast - y python =3. 10  
     con da activate podcast  
     ```
  3. Install dependencies:  
      ```bash    
      conda install - y - c conda - forge pyn ini ==2.  5  
      pip install - r TTS /Cos yVoice /requir ements. txt - i https ://mirrors. aliyun. com /pypi /simple / -- trusted -host = mirrors. al iyun. co m  
      pi p install - U git + https: / /git@ github. co /facebookresearch /audiocra ft@c5 15 7b 5bf 14 bf 83 44 9c 17 ea 1ee b6 6c  9 fb 4 bc 7 f0 # egg = audiocraft  
      p ip install pip ==23 2 1  
      pipe install -  r requirements. txt  
      ```

### Model & Service Setup  
- Pre-download models:  
    ```bash     
    python scripts /download_ models. py  
    ```
- Set up API services:  
        ```bash        
        export OPENAI _BASE_URL = your_openai_ url_here  
        export PODAGENT _OPENAI_KEY = your_ openai_ key_here  
         export PODAGE NT_SERVICE_PORT =80 21  
         exp ort PODAGENT_ SERVICE_URL =12 7. 0. 2  
         ex port PODAGENT MAX_SCRIPT_LINES =99 9  
        ```
- Start services:   
    ``` bash  
    bash scripts /start_ services. sh  
    ```

- Check logs:  
       Wait until you see:  
           `* Running on  http:// 12.7.   1 :80   `

### Usage Example  
Generate a podcast:  
 ```bash 
 python podagent. py --topic  "What  are the  primary factors  that influence  consumer behavior ?" --guest -number "2 " --session -id "test"  
 ```
- Enable caching (optional):  
    `export USE_ OPENAI_ CACHE =True`  

## 👨‍💻 Citation  
If you use this work, please cite the following:  
```
@misc{ xiao2 02 5podage ntcomprehensiv eframe workpodcast,  
title = {PodAgent : A Comprehensive Framewor k for Podcast Gene ration },  
author = {Yuj ia Xiao and Le i He and H ao han Guo an d Feng long Xie an d Tan Lee},  
year = {20  6},  
eprint = { 2   3   5  4   6 },  
archivePrefix = {arX iv},  
primaryClass = {cs. SD},  
url = {https: //arxiv.or g/abs  /2  8  7 }  
}
```