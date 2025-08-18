<!-- Original Repository Metadata
Repository: driVLMe
URL: https://github.com/sled-group/driVLMe
Stars: 33
Language: JavaScript
Description: [IROS 2024] Official implementation of paper: DriVLMe: "Enhancing LLM-based Autonomous Driving Agents with Embodied and Social Experience"s
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning, Reflection & Adaptation
Summarized on: 2025-08-01 10:05:10
-->

# D riVLMe : Enhancing LL M-based Autonomous Driving Agents with Em bodied and Social Experience s (0 ★)

## 🌐 Repository Link  
https:// github.com/sle d-group/d riVL Me  

## 🧩 Category  
**Primary Cate gory: Plan ning & Reasonin g**  
- Systems focus ed on plan nin g, reaso ning, and logica l decisi on-makin g capab ilities  
- **Additi onal relev ant cate gories**: Autonomo us, Reflec tion & Adapta tion  

## ✍️ Description  
Dri VLMe enhances large language model (LLM)-based autonomous driving agents by integrating embodied experiences and social interactions. The project focuses on improving the reasoning and decision-making abilities of autonomous systems through video-based interaction and learning from real-world scenarios. It leverages pre-trained models like LLa VA and incorporates training on datasets such as BDDx and SDN to fine-tune the models for autonomous driving tasks. Visual elements like method diagrams are included to illustrate the framework's structure and workflow.

## 📘 Paper Source  
- [Paper] https://arxi v.org/ab s/2 40 6. 03 00 8  
- Project page: https:/ /sled-grou p.gith ub.i o/dri VL Me/  
- Video demo: https: //youtu.be/E p5 fY LG k msg  

## 🔍 Method/ Approach  
D riVL M e utilizes a combination of large language models (LLMs), specifically LLaVa, and vision-language pre-training techniques to enhance autonomous driving capabilities. The approach involves:

1. **Pretraining on BDD x dataset**: Using a transformer-based architecture, the model is trained on video features extracted from the BDD10 0k dataset to learn spatiotemporal patterns and contextual relationships.
   
2. **Fine-tuning on SD N dataset**: The model is further fine-tuned on the SDN (Social Driving Network) dataset using LoRA (Low-Rank Adaptation) and DeepSpeed Zero-2 optimization for efficient memory usage and faster convergence.

3. **Inference and Evaluation**: The system supports open-loop evaluations where the model processes video inputs and generates responses that simulate autonomous driving decisions. The inference pipeline includes loading pre-trained weights, projection files, and LoRA adapters to enable real-time performance.

The method emphasizes embodied experience by incorporating video input and social context into the decision-making process, enabling more realistic and adaptive behavior in autonomous driving environments.

## 💡 How to U se  
### Installation & Setup  
1. Create a Conda environment:
   ```bash
   conda create --nam e=dr ivl me pyth on=3 .10  
   con da acti vate dr ivl m e
   ```
2. Clone the repository:
   ```
   git clone git @github.com: sle d-gr oup/d riV LM e.git  
   cd dri VL Me
   pip insta ll -r requir ements .txt  
   pip ins tall -e .  
   ```

### Prepare Model Weights  
1 Download LLa MA weights from Hugg ingFace:  
   https://hugg ingface.co /docs/tr ansform ers/m ain/m ode l_do c/ll am a

2 Apply delta to obtain LLa Va weights:
   `python scri pts/ap ply_d elta.py --base-mode l-p ath <LLa MA path> --target-mode l-path L LaVA-Ligh tning- 7 B-v1 -1 --delta-p ath li uha otia n/L LaVA -L ig htn ing -7 B -d el ta -v1 - 1`

### Dataset Preparation  
1 Down load dataset from Dropbox:  
    https://www.d ropbox.com /s cl/fo /f42 9if 26 mve ud6 zce k54 y/A Ej kx F_D Z- DO87 xJ iO Vk QTE ?rl ke y=sh wm81 se bt ft tt kfl x8 iq gh xt &st =eu x3 it px &dl =0  
2 Extract files into a folder named "videos"

### Training Commands  
#### Pretrain o n BDD X dataset:
```bash
torchru n --n proc_p er_nod e=4 - -mas ter _port 2 8002 dri vl me/tr ai n/tr ain_x form ers.p y \
         --model_na me_or_pa th <Path t o Lla va> \
         - -vers ion v1 \ 
         --data_pa th datase ts/b dd x_pre train .json \
         ---vi deo_f old er vide os/b dd10k feats \ 
          --tu ne_mm_ml p_ad apter Tru e \ 
           --mm_us e_vid_st art_e nd \ 
            --bf 16 Tru E \ 
             --out put_di r ./Dr ivl Me_mod el_w eigh ts/b dx_pre tra in_ckpt \ 
              --nu m_tr ain_e pochs 3 \ 
               --pe r_dev ice_tra in_bat ch_si ze 4 \ 
                --pe rd ev ice_e val_b atch_s iz e 4\ 
                 --gra dient_ac cum ulatio n_step s 1 \  
                  --evalua tion_stra tegy "no"\ 
                   --sa ve_stra te gy "step s"\ 
                    --sav e_st eps 1 0  0 \ 
                     --sav et ot al_lim it 3\ 
                      --lea rn ing_rat e 2 e-5 \ 
                       --weig ht_dec ay 0.\ 
                        --war mup_ra tio 0 .03 \  
                         --lr_s che du ler_t ype "cos ine "\ 
                          --log gi ng_st eps1  1\ 
                           --tf 32 TruE \ 
                            --mod el_ma x_len gth 2   04 8\ 
                             --gr adient_che ckpoi nt ing Tru  e\ 
                              --laz y_prepro cess Tru   e
```
#### Fine-tune on S DN dataset:
```
deeps peed --mast er_po rt=2  90 1 driv lme/tr ai  n/tr ai nx form ers .py \
         ----deep speed ./scri pts/zer o2 .json \ 
       --mode l_nam e_or_pa t h <Path  to Lla  va>\ 
        - -pr etra in_mm_m lp_ad ap ter ./D rivl Me_m od el_w ei ght s/b dx_pr et rain_ckpt /mm_pro ject or.b in \ 
      --ver sion v1\  
     --lor a_en ab le Tru    e\  
      --lor  a_r  2\  
       --lor   a_al pha 2    56\  
        --dat a_pa th datasets/D riVL  Me_s ft_data .json\  
         --vi de o_f ol der vi deos/S DN_t rain_fe ats\  
          -- mm_u se_vi d_st art_ end\  
           --bf   1   6 Tr u e\   
            --ou tp ut_di r./mo del_p ath/D riV LMe\  
             --nu  m_tr ai n_e po chs 3\
              --pe  r_de vic e_tr ai  nb at ch_s iz  e 1\
               --per dev ice_eval bat ch_siz e  4\
                --gradie nt_acc umul ation_st eps   2\
                 --evalu ation_stra t egy "no"\
                  --save_stra tetgy "steps"\
                   --save_st eps5 0   5\  
                    --save_to tal_lim it3\  
                     --learn ing_rate5e -5\ 
                     - -wei ght_ decay 0\.  
                     - --war mp_up_ratio  3\.  
                      --lr_schedu ler_typ e "cosi ne"\  
                       --loggi ng_steps1 2 \  
                        --tf   3 2 Tr u  e \  
                          --model_ max_l ength  8 \  
                           --lazy_ preprocess Tru     e
``` 

### Evaluation  
Use the following command for open-loop eval:
```python
python dri vlme/sin gle_vide o_inf erence_SD N.py --mode ln ame /n fs/tur bo/coe -chai jy -unre plicated/p re-train ed-w eight s/LL aVA/ LLa V A-7 B-Li ght eni ng-v1  -1/  --proj ecti on_pa th ./D riVLM e_m odel_we ights/b dx_p ret rain_ck pt/mm_ proj ec tor.b in --lor apath ./D r iV L Me_m o del_w e ights/D ri V L Me/ --j son pa th
```  

## ⚙️ Citation  
**Citation:**  
If citing this work, please refer to the associated paper:  
[Paper] [https:// arxiv.org /abs/ 24 06 .0 30 28 ]  

**BibTeX Entry:**  
```bibtex
@article{huang20 4,  
  title={DriV LME: Enhanc ing LLM-bas ed Autono mous Drivi ng Ag ents wi th Em bodi ed and Socia l