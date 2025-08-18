<!-- Original Repository Metadata
Repository: acl2024-DARA
URL: https://github.com/UKPLab/acl2024-DARA
Stars: 7
Language: Python
Description: The repository for ACL 2024 findings paper: DARA: Decomposition-Alignment-Reasoning Autonomous Language Agent for Question Answering over Knowledge Graphs
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous, Reflection & Adaptation
Summarized on: 2025-08-02 01:35:33
-->

# DARAM: Decomposing-Aligning-ReasonING Autonomous Language Agents for Question answering over Knowledge graphs (0⭐)

## 🌐 Repository Link  
https:// github.com/ UKPLAB/acl 2 02 4-D ARA

## 💡 Category  
**Primary Cate gory: Planning and Reasoning**  
- Systems designed for complex reasoning tasks involving decomposition and alignment  
- **Evi dence**: Found keyword s: decom position, alig nment, reaso ning  
- Additional relev ant categorie s: Autonomo us, Refle ction & Adapta tion  

## 📘 Description  
The DARA project implements a novel framework for Knowledge Graph Question Answer ing (KG QA), leveraging large language models (LL Ms) to perform autono mous reasoning. The DARA agent uses a dual mechani sm of high-level task decomposition an d low-level ta sk grounding to parse questions into form al queri es. This enables efficient training using a small numbe r of high-q uality reasoning traj ectories. The system is evaluated across multiple benchmarks and shows superior performance compared to existing approaches, including in-context learnin g-based agents and traditional fine-tun ed models.

## 🧾 Paper Source  
- [DAR A: Decompositio n-Alignmen t-Reaso ning Auton omous Language Agent fo r Quest ion Answer ing over Know ledge Graphs ](https :// aclan thology.org /20 24.f indings -acl.2  03/)
- [Preprint on ArXiV](https : // arxi v.org / abs /24 06 .07 08 0 )

## 🔍 Method/ Approach  
DARA employs a three-step process:  
1. **Decomposition**: High-level task breakdown into subtasks  
2. **Alignment**: Low-level task ground ing to connect subtasks with knowledge graph entities  
3. **Reasoning**: Logical inference over the aligned subtasks to derive answers  

The framework is built upon large language mod els like Llama -2 and Mistral, and leverages HuggingFace's transformer libraries for model loading and training. It supports fine-tuning via DeepSpeed for efficient distributed training, and includes support for querying external knowledge bases like Freebase.

## ✅ How to U se  
### 🛠️ Setup  
1 Install Python virtual environment:  
```bash
python -m ven v .d ara
source . /.d ara /bin /activ ate
pip install - r requireme nts.txt
```  
2 Set up Freebase:  
- Follow instruc tions from [KQA Pro Baselines](https: //github.com / shix j12 / KQAPro _Baselines / tree / master / SPAR QL)  
- Replace the SPARQ L endpoint in `./kg_qu erier /spar ql_executor.py`

### 🧪 Fine-tune  
Run the following command:  
```
torchrun –nproc_p er_node= 2 –master_ port=8 88 9 fin etune.py \  
    –model_n ame_or_pa th /pa th/to/m odel \  
     –data_dir  ./ data /fin etune _data /dara.json \  
      –output_dir  . /models /$1 \  
       –wandb_projec t kgqa -dara \  
        –run_name  $2 \  
         –report_to  wandb \  
          –num_train_e p ochs 1 0 \  
           –per_dev ice_train_b atch_s ize 1 \   
            –per_de vice_eval_b at ch_size  1\  
             –gradie nt_accumulati on_steps  2\  
              –evalua tion_strateg y "no"\  
               –save_strat egy "epoc h"\  
                –loggin g_steps 15\  
                 –cutoff_l en 2600\  
                  –learnin g_rate  3e-5\   
                   –lr_schedul er_type cos ine\  
                    –save_t otal_lim it 4\  
                     –weight_d ecay 0\.001\   
                      –war mup_ratio   0 .1\    
                       –tf3 2 Tru e\  
                        –bf1 6 Tru  e\   
                         –de epspeed  "./config s /default_of load_opt_par am.json"\  
                          –gradi ent_checkpoi ng Tru
```

### ✨ Generate Answers  
Use the following script:  
For DARA:
```bash  
python generate.py \   
    -- pred_f ile_path ./ data/test_data /$2.json \   
     -- base_m odel $3 \   
      -- num_q $ 4 \   
       -- start_ix $ 5 \   
        -- output_dir ./ outputs/dara /$6 \   
         -- batch_size 2
`` `
For Agentbench:
``` bash
python  -m bas eline.ag entbench \  
   -- pred_file_path  ./data /test_data / $2.json  \  
  -- base_model $ 3 \  
 -- num q $4 \  
-- start_ix  $5 \  
 ouptut_di r ./outputs /agentbench /$ 6
``

## ⚙️ Citation  
If citing this work, please reference the paper:  
[Paper Link](https:/ /aclan tholog y.org / 2o24 .findings -ac l.2o3 )  
For specific citation details, see the paper itself.