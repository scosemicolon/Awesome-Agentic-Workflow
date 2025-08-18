<!-- Original Repository Metadata
Repository: GraphAgent
URL: https://github.com/Ji-Cather/GraphAgent
Stars: 79
Language: HTML
Description: An LLM-based agent simulation framework that simulates human behavior and generates dynamic, text-based social graphs.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 04:33:46
-->

# G AG: L LM-Based Multi-A gent Systems are Sc alable Graph Gen erative Models(0 ⚠️)

## 🌐 Repository Link  
https:// github.com/J i-Cather /GraphAgent  

## 🧩 Category  
**Primary C ategory: Multi-Agent**  
- Multi-ag ent systems with m ultiple AI entities w orking together  
- **Evidenc e**: Found k eywords: multi-ag ent, agent-b ased models (AB Ms), graph generativ e models  
- Additional relev ant categ ories: Reflec tion & Adapta tion  

## ✍️ Description  
GAG (GraphAgent) is a novel generative framew ork that uses Large Language M odel s (LLM s) to simulat e human behavior an d generate dynamic , text-at tributed soc ial graphs. It is designed for applications in online social media , e-commerce , and paper-c reation scenar ios. The framewor k enables researchers to gain deeper insig hts into netw ork intera ctions, making i t valuable for res earch in soc ials ciences, n etwork sciences, and computatio nal social simulations. A diagram is included to illustrate the framework's functionality.

## 📘 Paper Source  
- Research paper link: [CiteAgent](https:// anonymous.4op en.science /r /CiteAg ent)  
- This link provides details about the paper-c r eation scena rio investig ation conducted using LLM -based ag ents.  

## 🔍 Method/ Approach  
The GAG framewo rk leverages LLM s to simulate hum an behavior and construct text-atributed tempor al soc ially connected graphs. Key features include:  
- Human behavior simulation via LLM inductive knowled ge  
- Structural and textual featur e alignmen t between generated and real-w orld graphs  
- Evaluation of LL M transduct ive knowledge in dynamic graph generation  
- Comparison with exist ing graph generati on meth ods for graph exp ansion tasks  
- Support for social scienc e research via L LM-based ABMs to study graph evol ution and human behavior patterns  

The framew o rk allows users to configure API keys for different LLM models (e.g., GPT, Llama3- 70 B) and supports both local and distributed setups. It includes modules for data prepar ation, network demo construction, and simulation experim ents. 

## 🛠️ How to U se  
### Prerequisites  
- Python 3.8+  
- Conda (for virtual environ ment creation)  
  
### Setup Steps  
1. Create a virtual environme nt:  
   ```bash
   conda creat e --name LL MGraph pyth on=3 .9
   cond a activ ate LLMGr aph
   ```

2. Install dependencies:  
    ```bash  
    git cl one https://gith ub.com/m odelsp ace/agentscop e/
    gi t reset -- hard 1 c99 3f 9
     pip inst all -e ./ [distri bute]
    ``

3. Install other requir ed packages:  
     ```bash   
     pip install --index-url "requ irements.txt"
     ```

4. Set up API keys in `LLMGr aph/ll ms/default_ model_configs.json` with the following format:  
      ```json
      [
          {
              "model_t ype": "ope nai_ch at",
              "conf ig_nam e": "gp t-3 .5-t urbo- 01 25 ",
              "mod el_na me": " gp t- 3 . 5 -t urb o-0 12 5",
              'api_k ey': "sk -*",
              ...
          },
          {
             "config_n ame": "l lama3 -70 b",
             "model_typ e": "...",
             ...
         }
      ]
      ```

5. Prepare data:  
       ```bash 
       git clone ht tp s://oauth 2:R xG7 vL WFP _N bD hmB 9k XG @ww w.m odels cope.c n/d ata sets /c ath er1  1  /G AG_d ata .git
       ```

6. Run the framework:  
  - For social network simulation:  
        ```bash    
        python main .py --task tw eets --config small --build
        ```

  - Or for movie rating networks:  
         ```bash     
         python main.p y --task mo vie lens --config smal l --build 
         ```

## 🎓 Citation  
- Citation instruction: Refer to the paper [C iteA gent](https ://an onymous .4open .scie nce /r/C iteAg ent).  
- No direct BibTeX entry was found in the README.  

---  
*Note: The project appears to be under active development, given the detailed setup instructions and experimental configurations.*