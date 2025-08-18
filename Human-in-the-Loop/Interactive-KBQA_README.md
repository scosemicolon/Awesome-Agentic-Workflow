<!-- Original Repository Metadata
Repository: Interactive-KBQA
URL: https://github.com/JimXiongGM/Interactive-KBQA
Stars: 25
Language: Python
Description: A KBQA solution framework based on the agent-environment paradigm in the era of LLMs.
Primary Category: Human-in-the-Loop
All Categories: Human-in-the-Loop, Planning & Reasoning
Summarized on: 2025-08-01 12:27:02
-->

# Interactive-BKQA (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/Ji mXion gGM /Interactive-K BQA  

## 🧩 Category  
**Primary Cate gory: Human -in -the -Loop**  
- Systems requir ing human participa tion and feed back in the decisi on -making proce ss  
- **Evi dence**: Found keyword s: interac tive  
- Additional relevan t categorie s: Plan ning & Reason ing  

## ✍️ Description  
This repo presents the off icial code for an ACL  2 02 4 paper titled "Interact ive -KB QA: Multi -Turn Interac tions for Know ledge Base Qu estion An swering with Large Lang uage Models". The project focuses on enhancing knowledge base question answering through multi-turn interactions using large language mod els (LLMs). It includes a diagram illustrating the overall proces s, as well as detailed guides for setting up databases, preparing datasets, and interacting with models.  

## 💡 Paper Source  
- [ACL Anth ology](https ://acl anthology.org /20 24 .acl -long .56 9)  
- arX iv: [24 0  15 1 31 ](https : //arxiv .org /abs /24   0   1   51  3 1 )  

## ⚙️ Method / Approach  
The project employs a multi-turn interaction framework where LLM s such as GPT -4 and finetuned open -source models are used to answer questions over knowledge bases. Key components include:  
- A **question type classifie r** built using BERT -base -uncased to identify question types.  
- An **interactive dialogue system** that allows the model to ask clarifying questions and refine answers iteratively.  
  - Supports multiple datasets including WebQ SP, CW Q, KQA Pr o, and Meta QA.  
    - Each dataset has its own configuration options (e.g., conjunction, count, golden entities).  
- Fine -tuning of open -sour ce LLM's us ing human -annot ated data with DeepSpeed ZER O-3 optimizatio n.  
   - Trained on NVIDIA A1 00 GPUs.  
     - Inference APIs are supported for deployment.  

The system emphasizes human-in-the-loop interactions by allowing users to provide feedback during the questioning and answering process.  

### 📌 Technical Highlights  
- Asynchronous tool invocations via HTTP API  
- Support for both pre-trained and fin etuned LLM models  
- Customizable interaction modes (e .g., golden entity, conjunction)  
  

## 👨‍💻 How to U se  
### 🛠️ Setup  
1. Follow the [Database an d Tool Setup Guide](./ doc /db_and_to ol_setu p.md) to build and configure the required tools.  
2. Prepare datasets using the [Dataset Preparati on Guide]( ./ doc /dataset_prepa ration.md ).  

### ✅ Question Type Classification  
Use the BERT model to classify question types:  
```bash  
# Train  
python cla ssifier /bert_for_c wq.py  
python clas sifier /ber t_for_k qapro.py  

# Inferenc e  
python classif ier /bert_ for_cw q_infer .py  
python cl assifier /b er t_for _kqapro_inf er.py  
```  

### 💬 Interactive Dialogue  
Run the main interaction script with various configurations:  
#### WebQ S P  
``` bash  
python ll m_inter active_kb qa.py --d ataset webq sp --model_n ame gpt -4- 11 6-previe w  
```  
#### CW Q (Conjunctio n)  
``` shell  
python l lm_inter active_k bqa.py - -dataset cw q --model_na me gpt--4- -116 -preview --qtyp e conjun ction  
``` 

#### KQA P ro (Count)  
 ``` shell  
 python llm_int eractive_kb qa.p y --dataset  kqap ro --model_ name gpt --4- --11 --preview -- qtype Count  
 ```  

### 🔁 Fine -Tuning Open -Source LLM  
Train models using human -anno tated data:  
 ``` bash  
 # Training  
 bash scri pt/webq sp+cw q/trai n_dia log_ds_z ero3.sh  
 bash sc ript/kq ap ro/train_di alog_ds_zer o3.sh  

 # Inference  
 bash scr ipt/webq s p+cw c/infer_ap i_dialog_v LL M.sh  
 ``` 

### 🧪 Evaluation  
Evaluate predictions using dedicated scripts:  
 ```
 python script /eval_all_we bqsp.py  
 python script/ eval_all_c w q.py  
 ```  
  

### ⚠️ Notes  
- Ensure all tools and models are properly set up before starting the interaction process.  
 - Prediction files follow a specific naming convention for easy retrieval.  
  

 ## 📜 Citation  
No citation provid ed.  

---  
*Note: This summary was generated based on the provided README and repository metadata.*