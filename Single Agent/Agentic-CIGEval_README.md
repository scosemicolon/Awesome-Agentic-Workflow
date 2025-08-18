<!-- Original Repository Metadata
Repository: Agentic-CIGEval
URL: https://github.com/HITsz-TMG/Agentic-CIGEval
Stars: 25
Language: Python
Description: Code of our paper "A Unified Agentic Framework for Evaluating Conditional Image Generation".
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 12:31:58
-->

# C IG Eval (0⭐)

## 📘 Repository Link  
https:// github.com/H IT sz-T MG /Agentic -C IGEval  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## 💡 Description  
CIGEvaluatesconditionalimagegenerationtasksusingalargemultimodalmodelevaluatedthroughamulti-functionaltoolboxforfine-grainedassessment.Theframeworkadoptsadivide-and-conquerscheme,selectingthesuitabletoolforeachsub-questionandassigningscoresbasedontheoutputanalysisbythelarge multimodalmodel.Visualdiagramsareprovidedtoillustratetheworkflowandoverviewoftheframework.  

## ✅ PaperSource  
- **ArXivLink**: https://arXivid.org/ abs/2 50 4. 07 04 6  
- Title: *"AUnifiedAgenticFrameworkforEvaluatingConditionalImageGeneration"*  
- Authors: JifangWang,XueYang,LongyueWang,ZhenranXu,YiyuWang,YaoweiWang,WeihuaLuo,KaifuZhang,BaotianHu,MinZhang  
- Year:  2 02  5  
- ArchivePrefix: arX iv  
- PrimaryClass: cs.CV  

## 🔍 Method/ Approach  
C I GEval proposes a unifiedagenticframeworkforcomprehensiv eevaluationofconditionalimag egenerationtasks. It leverageslarge multimodalmodels(LMMs)a sthecorecomponent, integrating amulti-functionaltoolboxthat enablesfine-grainedevaluation. Thesystemusesadiv ide-and-conq uerapproach,whereeachsub-questionis evaluated using the mostsuitabletoolfromthetoolbox. TheLMManalyzestheoutputsandassignsscores. Additionally, theprojectinvolvessupervisedfinetuning(SFT)ofsmallerLMMstoenhance theiragenticcapabilities,utilizinghigh-qualitytrajectoriesgeneratedfromGPT- 4o.  

### KeyComponents:  
- LargeMultimodalModels(LMM)  
- Multi-FunctionalToolbox  
- Divide-and-ConquerEvaluationStrategy  
- SupervisedFine-Tuning(S FT) on7Bmodels  

## ⛵ How toUse  
### 📦 Installation  
1. Create a conda environment using the provided YAML file:  
   ```bash  
   conda env create  -f  environment.yml  
   ```
2. Configure the grounding tool from [Ground ingD INO](https: //github.com /IDEA -Research /Grounding DINO).  
3. Download evaluation imagesandhumanratingsfrom[Imag enHub]( https:// tiger- ai-lab .github.io /Imag enhub /).  

### 🧪 Usage  
1.Run the evaluation script for 7conditionalimagegenerationsynthesistasks:  
    ```bash
    python evaluate.py  
    ```
2.Use the VIEScore evaluationmethod:  
     ```bash   
    python  evaluate_v ie.py  
     ```
3.Calculatecorrelationbetweenresultsandhumanratingswith:  
      ```bash    
    python spear.py  
      ```

### 🔄 Fine-Tuning (SFT)  
1.Download the SFT dataset from HuggingFace:  
  - Trajectory Data: [CIG Eval_sft _data](https ://hugging face.co /datasets /HIT -TMG /CIG E val_s ft_data)  
  1. Fine-tuned Models:  
       - [Qwen 2-V L-7 B-Instruct -sft](https:/ /huggingfac e.co /H IT -TM G/CIG Eval -Qwen   2 -VL -7 B -Instruc t -s ft)  
       1 - [ Qwen  3 -VL-7  B -Instruct -sf t ](https : //hugging fac e.co  /H I T -T M G /C I G E v al -Q w e n 2 .5 -V L -7  b -i nstruc t-s ft )  
 2. Run the test script on the local model:  
        ```bash     
    python run_test_ 40 p.py  
        ```

## 🎓 Citation  
```b ib tex  
@misc {wang2 25 cigeval ,  
      title = { A Unified Ag entic Framew ork for Evalu ating Con ditional Image Generati on },  
      author = { Jif ang Wang and Xu e Yang and Lon gyue Wang an d Zhen ran Xu and Yi yu Wang an dyao wei Wang and Wei hua Luo an d Kafu i Zhang and Bao tian Hu an d Min Zhang },  
     year = { 225 },  
    epr int = {25 0  4 .07   0   46 },  
   archiv ePre fix = {arX iv },  
  prim aryCl ass = {cs.CV },  
 url = {https : / /arx iv.org /abs /25   8  0 .0 7  9  8 }  
}  
```