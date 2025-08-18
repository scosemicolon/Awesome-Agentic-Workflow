<!-- Original Repository Metadata
Repository: Optima
URL: https://github.com/thunlp/Optima
Stars: 59
Language: Python
Description: Code for paper "Optima: Optimizing Effectiveness and Efficiency for LLM-Based Multi-Agent System"
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning
Summarized on: 2025-08-01 06:11:57
-->

# Install NCCL for CUDA Support (0 stars)

## ⚙️ Repository Link  
https:// github.com/thumlp/Opta  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Evidence**:Foundkeywords:inference,scalinglaws,multia gentsystems  
- Additionalrelevantcategories:Multi-Agent  

## ✅ Description  
Optima is a training framework optimized for Large Language Model (LLM)-based multi-agentsystems. It aims to enhance communicationefficiencyandresponseaccuracythroughiterativetraining,whilereducingtokenusageandimprovinginference-timescalinglaws. Theprojectincludesvisualslikeanoverviewdiagramtoillustrateitsarchitectureandworkflow.  

## 💡 Paper Source  
[ResearchPaper] [https:// arxiv.org/pd f/2 41 0 .08 1  15 ]  

## 🔧 Method/ Approach  
Opt ima employs a noveltrainingframeworkthatfocusesonoptimizingmulti-agentsystemsbyleveragingiterativetrainging. It introducesversatiletrainingmethods:iSFT(i nt ermediate SupervisedFine-Tuning),iDPO(IterativeDirectPreferenceOptimization),andiSFT -DPO(combinedapproach). These methodssupportenhancedcommunicationeffectiveness, reducedtokenconsumption, and improvedinference-scalinglaws. ThesystemisbuiltwithPyTorch,vLLM, andFlashAttention, enablingefficientdeploymentandtraining.  

Keyfeaturesinclude:  
- Reductionintokenusage  
- Enhancedcommunicationeffectivity  
- Improvedinference-scallinglaws  
- Supportforvariousdatasets(e.g.,ARC-C)  

## ⏭️ How To Use  
### 📦 Installation  
Set up two condaevironments:oneforvLLMdeploymentandanotherfortraining.  

#### vLL MEnvironment  
```bash  
conda create --name optima -vll m python= 3 .11  
conda activate optimavllm  
conda install -c conda-forge nvidia / label / cuda -12 .1 .0 :: cuda -nvcc  
conda installe pytorch = 2 .3 . 1 torchvision torch audio pytorch	cuda=1 2 1 - c pytorch- c nvidia  
pip installvllmv ==0. 5 .3  
```  

#### TrainingEnvironment  
 ```bash  
 conda create -- name optima_train python=   3  .1  .  0  
 con da activate optimatrain  
 con do install - c conda - forge nvidia/labe l /cuda -1 3 ..1 . 0 ::cuda - nvcc  
 condo install pytor ch= 2..3. 1 ... etc...  
 pip install flash - at tn -- no - build - isolation  
 pip instal r requirements.txt  
 ```  

### 🚶‍♀️ Running Examples  
#### iS FT Setting  
``` bash  
MKL _THREADING_LAYER = GNU python s ft_script.py \  
--train_config_ path train/s ft_recipes / arc.yaml \  
 --v llm_env optimav llm \  
  --alignment_ env optima_tr ain  
```  
#### ID PO Setting  
 ``` bash  
 MKL _THREA DING_LAYER=G NU python d po_script.py\  
 --train_ config_ path tra in/dpo_ recipes / arc.yam l \  
   --v l lm_env optim av llm\  
   ---alignment_ en v optima_ train  
```   
#### i SFT - DPO Setting  
  ```bash   
 MKL_THREADI NG_LAYER= G NU python s f t_dpo_ script.py \   
 --train_con fig_ path trai n/sf t_dp o_recip es / arc. y am l \   
  --v.llm_env op tima_v llm  \   
   --alignmen t_env opt imatrain  
```   

### 🧪 Inference & Evaluation  
Use the inference script to evaluate models on various datasets:  
``` Bash  
python inference_ script .py \  
    --mod el_root_ path ./ checkpoints / arc_sft  \  
     --tok enizer_ path $ {pretrained_ tokenizer_ path } \  
      --dataset_ type arc \  
       --device0 \  
        --port80 00  \    
         --num_ thread 1.28  \     
          --output_ root_ path./inference_ results \  
           --v_llm_env optimalvllms  
```    

## 📘 Citation  
No citationprovided.