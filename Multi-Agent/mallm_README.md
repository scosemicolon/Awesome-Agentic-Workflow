<!-- Original Repository Metadata
Repository: mallm
URL: https://github.com/Multi-Agent-LLMs/mallm
Stars: 30
Language: Python
Description: Framework: Multi-Agent LLMs For Conversational Task-Solving (MALLM)
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning
Summarized on: 2025-08-01 10:56:05
-->

# Configure Logging for the Library (0 ★)

## 📘 Repository Link  
https:// github.com/Mult i-Agent- LLMs/mal lm

## 💡 Category  
**Primary Cat egory: Multi-A gent**  
- Multi-ag ent systems with m ultiple AI entities w orking together  
- **Evidenc e**: Found keyword s: multi-age nt  

- **Additio nal relev ant cat egories**: Plan ning & Reason ing  

## 🖼️ Description  
MALL M is a framew ork for conversational task-solving using multi-agent large language models (LLMs). It enables the structuring of multi-agent deb ates and provides customizatio n options for various tasks. The repo includes a demo link that illustrates how M ALLM organizes agent interactions and supports different datasets.  

## ✍️ Paper Source  
No paper sourc e mentioned  

## 🔧 Method / Approach  
M ALLM is designed as a modular framewo rk consisting of three main components:  
1. **Agents**: Subdir ectory `mall m/agents /` handles individual AI agents.  
2. **Discourse Policy**: Subdirect ory `mall ms/discourse_polic y/` manages the rules governing conversation flow between agents.   
3. **Decision Protocol**: Subdire ctory `mal lm/decis ion_protoc ol/` defines how decisions are made collectively by the ag ents.  

The framewor k relies on external APIs such as OpenAI and Text Generati on Inference (TGI) to execute tasks. Users provide input JSON files containing task instructions, and the system processes these through a scheduler to generate outputs. Supported datasets include SQuAD 2, ETPC, GSM8K, and others, which follow a specific format for compatibility with the framework's automated pipeline.  

Key features include:  
- Customizable task instruction prompts  
- Support for multiple endpoints (OpenAI, TGI)  
- Evaluation metrics such as BLEU and ROUGE  

## ⚙️ How to U se  
### Installation  
1) Create a conda environmen t:  
```bash
conda create -n mallm pyth on=3 .12
```  
2) Install as a packag e:  
```
pip install  -e .
```  

### Data Setup  
Download and prepare test data using:  
`python data /data_down loader.py --datase ts=[S QuAD2 ,ETPC ]`  

Supported datasets include: AquaRat, BBQGenderIdentit y, BTVote, ETHICS, E TPC, Europar l, GPQA, GSM 8K etc.  

### Running the Framework  
#### From Terminal  
Use the scheduler script with an endpoint URL:  
For TGI:  
 ```bash
 python mallm /scheduler.py --inpu t_json_f ile_pa th=data /dataset s/et pc_deb ugging.json  --out put_jso n_fil e_pat h=test_out .json --tas k_inst ruction_prompt="Para phrase the inp ut text ." --end point_url="htt p://1 27 .0 .0. 1: 80 8 0/v 1"
 ```

For OpenAI:  
 ```
 python mall m/schedul er.py --i nput_j son_f ile_p ath=data /d ata_set s/ etpc _debug g ing.json --ou tput_j son_ fil e_pa th=test_out.j so n --tas_k_ins tructi on_prom pt="P ara phras e the input te xt." --endpo int_u rl="ht tp s:/ /api .ope nai.com /v1 " --api_ke y="<your-k ey>"
 ```

#### Command Line Scripts  
Run via CLI:  
 `mallms-run --inp ut_json_f il e_pa t h=data /dat asets /et pc_d eb ugg ing.json ...`  

Evaluate results:  
 ```

 mallm-evalu ate --input_j son_file_p ath=test_out. json ...
 ```

### As a Module  
Import and use within Python code:  
 
```py  
from mall m import scheduler  
from mal lm.utils.conf ig import Config  

mallm_s cheduler = scheduler .Scheduler(  
    Config(  
        input_j son_fil e_pa ht="data /dataset /etpc _deb ugging .json",  
        outp ut_js on_f ile_pat h="test_ out .json ",  
        tas k_instructio n_prompt="Pa ra phra se the input t ext.",  
        endp oint_url=" http ://1  2 7. 0.   0 .1 :8  0  8   1 /v  1"  
    )  
)  
mallm_sched uler.run()  
```

### Code Structure  
The framework is organized into three main directories:  
 - `agents`: Implements individual AI agent logic  
 -`discourse_policy`: Defines interaction rules between agents  
 -  `decision_protocol`: Handles collective decision-making processes  

## 👨‍💻 Citation  
No citation provid ed