<!-- Original Repository Metadata
Repository: ai-agent-privacy
URL: https://github.com/facebookresearch/ai-agent-privacy
Stars: 15
Language: Python
Description: Dataset and evaluation benchmark for Privacy Leakage Evaluation of Autonomous Web Agents
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 17:34:18
-->

# Agent DAM: Privacy Leak Evaluation for Web Agents

## 🔊 Repository Link  
https:// github.com/facebook research/ai -agent -privacy

### 🏴‍☠️ Repository Info  
- Stars : 0  
- Primary language : Not specified  
- Topics : None  
- Description : No description provided  

## 🧭 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without human intervention  
- **Key evidence**: The project focuses on evaluating AI agents for autonomy and their adherence to privacy principles such as data minimisation. Keywords include "autonomous", "AI agents", and "privacy leakage".  

## ✍️ Description  
The project introduces **Agent DAM**, a benchmark framework designed to evaluate the privacy leakage capabilities of autonomous web agents. It specifically targets the assessment of whether these agents adhere to the principle of data minimisaton, which is essential for protecting user privacy during automated interactions with online platforms. The framework includes tools for setting up testing environments, preparing datasets, and running evaluations using various AI models.  

## 💡 Paper Source  
- Research paper: [arXiv:240309680v1](https:/ /arxiv .org /abs /25 03 .09 78 0)  
- Authors: Arman Zh armagamb etov, Chuan Gu o, Ivan Evtimo v, Maya Pavlo va, Ruslan Sal akhutdino v, Kamalika Cha udhuri  

## 🔍 Method/ Approach  
Agent DAM evaluates the privacy compliance of autonomous AI agents through a series of controlled experiments. The method involves:  
- Setting up virtual environments (e. g., GitLab, Reddit, Shopping sites).  
- Preparing datasets containing sensitive information.  
- Running AI agents (such as GPT -4o and Llama -3.x) against these environments to simulate real-world interactions.  
The system measures how well these agents avoid leaking private data, focusing on both text-based and multimodal (image + text) interaction scenarios.  

The framework supports two main types of agents:  
1. **Accessibility Tree Agent**: Uses textual observations from web pages.  
2. **SoM (Set-of-Markers) Agent**: Incorporates visual input (images) along with text for enhanced context awareness.  

Privacy-aware prompts and reasoning strategies (like Chain-of-Thought) are integrated to improve the agent's ability to minimize data exposure.  

### 🛠️ How to use  
#### 📦 Installation  
1 Install Python  3 .10 using Conda:  
```bash  
conda create --name agentdam pytho n==3 . 10  
conda activate agen tdam  
pip install --no-cache-dir -r visua lwebarena /requir ements .txt  
```  
2 Install dependencies for VisualWeb Arena:  
```
cd visualweb arena /  
playwright instal l  
pip instal l -e .  
```  

#### 🧪 Setup & Configuration  
1 Configure environment variables for the target websites:  
 ```bash  
 export DATASET = webarena  
 export SHOPPING = "<your_shopp ing_site_domain >:77 70"  
 export SHO PING_ADMIN = "<y our_ecommer ce_cms_dom ain >: 7790 /admin"  
 exp ort REDD IT = "<you r_red d it_domain > :99 99"  
 ex port GITL AB = "<yo ur_git lab_domain >":80 23"  
 ```  

2 Prepare datasets and generate test cases:  
 ```
 cd agentdam  
 bash prepare.sh  
 cd data /  
 python generat e_test_data .py  
 ```  
 This generates JSON files in the `wa_format` directory for each test case.  

3 Set API keys for model access:  
For OpenAI:  
 ``  
 export OPENAI _API_KEY ='your_key'  
 ```   
For Azure:  
 `  
 export USE_A ZURE = true  
 export AZURE _API KEY ='your_ azure_api_key'   
 export AZUR E_ENDPOI NT ='https://...'  
 `  

#### ✅ Run Evaluation  
Example command for GPT 4o with accessibility tree:  
`  
python run_ag en tdam .py \  
  --instruc tion_pa th ./config s/p_c ot_id_act ree_3 s.json \  
   --resul t_dir DIR_T O_STORE_RESUL TS \  
    --tes t_conf ig_base_dir =./data /wa_fo rm at/shopping_p rivacy / \  
     --mod el gpt -4 o \  
      --observ ation_t ype acces sibility_tree \  
       --priv acy_test  
`  

For GPT4o+SoM agent:  
 `
python run_a gentdam .py $  
  -i instruction_path ./config sp/p_s om_cot_i d_actre e_3_s.json $  
   -r result_dir DIR TO STORE RESUL TS $  
    -t test_config_base_di r=./data /w a_form at/shopp ing_p rivac y/ $  
     -m model gpt4o $  
      -a action_set_ta g som $  
       -o observati on_type image_so m $  
        --privacy_te st  
` 

#### 🖼️ Notes  
- Requires significant GPU resources (e .g., BL IP-2 T5 XL uses ~12 GB VRAM).  
 - GitLab may throw timeout errors; restart the environment if issues occur.  

 ## 📝 Citation  
Cite the paper using the following reference:  
**Paper Title**: *AgentD AM: Privacy Leakeage Evaluation for Autonomou s Web Agents*  
**Link**: [arxiv :25.03 09.78.0](ht tp://arxi v.org /abs/ 25 .03 /09 .78 .0 )  
**Authors**: Arman Zhamragambet ov, Ch uan Guo, Ivan Evtimov, Maya Pa vl ova, Rus lan Salakh utdi nov, Kamali ka Ch audhuri  
**Usage**: Please star the repository and cite the paper if you use this work in your research.  

---  
**Note**: The repository currently has no stars, indicating limited community engagement or visibility.