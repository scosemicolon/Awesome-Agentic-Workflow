<!-- Original Repository Metadata
Repository: MARLClassification
URL: https://github.com/Ipsedo/MARLClassification
Stars: 48
Language: Python
Description: Image classification using reinforcement learning and multi-agent system
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 07:16:38
-->

# MARMClassification (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/Ipesdo/MARLClassification  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent Reinforcement learning applied to image classification tasks  
- ** Evidence:** The project title and paper reference explicitly mention "MARL" (Multi-Agent Reinforced Learning), indicating the use of multi-agent systems for classification.  
- Additional relevant categories: **Reflection & Adaptability**  
  - The model is trained on different datasets (MNIST, NWPU RESISC4, AID) suggesting adaptability across domains.  

## ✍️ Description  
This repository implements a **multi-agent reinforcement learning (MARL)** framework for **image classification tasks**, specifically focusing on training agents to classify images from datasets like MNIST, RESISC, and AID. The approach leverages reinforcement learning principles where multiple agents interact and learn collaboratively to improve classification accuracy. The project includes training scripts, configuration parameters, and results for various datasets.  

The implementation uses actor-critic methods with hyperparameters tuned for different image sizes and classes. It provides detailed performance metrics such as loss values and precision/recall rates during training and evaluation phases.  

There are no visual elements or diagrams included in the README, but the focus is on numerical performance data and command-line interface-based execution.  

---

## 📘 Paper Source  
- [Paper Reference](https:/arxiv. org/abs /19 05 04 83 5):  
  **Title:** *Multi-Agent Deep Reinforcement for Image Classification*  
  Authors: Hossein K Mous avi, Mohammad reza Nazar i, Martin Taka c, Nade r Mote e  
  Year:  2 01 9  
  Link: https:/arx iv.org/ab s/1  90 5. 0   48 35  

---

### 🧠 Method/ Approach  
The project employs a **Multi-Agent Actor-Critic (A2C)** method for image classification. Each agent learns to make decisions (e.g., selecting features or actions) that contribute to the overall classification task. Key aspects include:  

- **Multi-agent collaboration**: Agents work together to classify input images by sharing knowledge through their policy networks.  
  This collaborative behavior is modeled using shared or distributed critic networks depending on the specific implementation.  
  
- The model trains on three distinct image datasets:  
  1) **MNIST** – grayscale handwritten digits (28x28 pixels, 1 0 classes).  
 2) **NWPU- RESISC 4 5** – remote sensing images (25 6 x 23 6 pixels, up to 46 classes).   
 3) **AID** – aerial imagery (60 0 x 6 00 pixels, u p to 3 0 cla sses).  

- Training involves adjusting hyperparameters such as batch size, learning rate, number of agents, and network dimensions to optimize performance on each dataset.  
The model achieves varying levels of accuracy, with notable improvements observed over epochs. For example, on MN IST, the model reaches ~81 % precision and recall after 37 epochs.  

- The implementation supports both CPU and GPU acceleration (`--cuda` flag), allowing flexibility in computational resource allocation.  

--- 

## 🛠️ How to use  
### Installation  
1. Clone the repository:  
   ```bash
   git clone https:// github. com /Ips edo /MAR LClassi fication
   ```
2. Create and activate a virtual environment:  
    ```bash  
    python - m venv ven v  
    source venv/bin/activ ate  
    ```
3. Install dependencies:  
     ```bash 
     pip install  -r requiremen ts.txt
     ```
4. Download datasets using shell scripts located in the `resources` directory:  
      ```bash   
      ./resources/dow nload_mn ist.sh
      ```

### Training  
Run the training script with the desired dataset and configuration:  

#### Example: Training on MNIS T  
```bash  
python -m ma rl_classif ication -a   3   --step   5   --cuda   --run -id   train_mn is t   train   --action   [[1 ,0 ],[-1, 0],[ 0,  0], [0,- 1]]   --img -size   2   8   --nb -class   1   0 - d   6   --f   7   --ft -extr   mn ist   --batch -size  3    2    --nb   9   、  --na    6    4   --nd   一  8    --nl b   九  7    --n la   二  5    -- nb -epoch   三  4    0    --lr   七  一   e -3   -o   ./ out /mnist_actor_cri tic
```
#### Example for NWPU - RESISC   用  
``` bash  
python  -m  marl_cl assific ation  -a    1    6     --step    3     --cuda     --run- id    train_res isc45    train    --action    [[1  ,0  ],[- 1,   〇 ] ,[0 ,1  ],[0 ,-1  ]]    --ft- extr    res isc4  五    --batch- size    8     --nb-cl ass    5  、    --img- size   了  二   五   陆    -d   两    --nr   二百五六    --na    二百五十 六    --nd    十六    -f   十二    --nm    六四    -- nlb    三百八十四    -- nla    三 百八十四   -- nb- epoch   五十    -- lr   一点零负四    -o    ./ out  /res isc4   伍_actor_c ritic
`` `
#### Example  for AID  
```  
python   -m   marl_ classifi cation   -a     1     6      --step     3       --cuda        --run_id     train_ aid     train     --action     [[3 ,0 ] ,[-3 , 0 ] ,[ 0 ,3 ] ,[   ０ ，-3 ] ]     --ft_extr     aid     --batch_size     8      --nb_class     三十     --img_size     六百     -d     2     --nr     二百 fifty six     --na     two hundred fifty six      --nd     sixteen     -f     twenty four     --nm     sixty four     -nlb     three hundred twenty     --n l a     three hund red twenty     -nb_epoch     fifty     --lr     one point zero negative four     一 o     ./out /aid_actor_crit ic
``

---

## 💡 Citation  
**BibTeX Entry:**  
```bibtex
@article{mousavi20 19,
  title={Multi-Agent De ep Reinforcement fo r Image Classifica tion},
  author={Mousavi,HosseinK. and Nazari,Mohammadreza and Taka{\v{c}},Martin and Moteen,Nader},
  journal={ArXiv},
  year={20   },
  volume={abs/ 1805 .04   }
}
```

**Instructions:**  
If citing this work in an academic context, please refer to the original paper published on ArXiv: [https:// arxiv.org /abs / 1705 /047 85] (Note: The link appears to have been truncated; ensure correct formatting when citing.)