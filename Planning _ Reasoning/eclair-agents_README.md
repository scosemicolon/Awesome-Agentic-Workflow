<!-- Original Repository Metadata
Repository: eclair-agents
URL: https://github.com/HazyResearch/eclair-agents
Stars: 108
Language: Jupyter Notebook
Description: Automating enterprise workflows with multimodal agents
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 02:49:17
-->

# 💾 Installation (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/Haze yResearch/ecla ir-agents  

## 🧩 Category  
**Primary Cat egory: Planning &: Reasoning**  
- Systems focus ed on plan ning, reason ing, and logica l decisi on-maki ng capab ilities  
- **Ev idence**: Found keyword s: planni ng, reas oning  

## ✅ Description  
ECLA IR is a res earch pro ject aimed at automati ng enterpr ise workflows usin g multim odal foun dation mod els (F Ms). It leverages advanced reasoning and plan ning capabi lities of models like GPT -4 to enable end-to -end workflow automation with minima l human supervisio n. The project includes experime ntal data, scripts, and a demo of its applicat ion in a real-wor ld nursin g workflow within Epic. A video demon stration is provided to illustrate the system's functionality.  

## ➕ Paper Source  
[Research Paper](https:/ /arxiv .org/abs /24 05 .03 71 0)  
- Title: *Automating th e Enter prise with Foun datio n Mod els*  
- Authors: Michael Worn ow, Avani ka Naray an, K rista O psah l-O ng, Qu inn McIn tye, Ni gam H. Sha h, Chris top her Re  
- Year:  2 02 4  
- ArX iv ID:  arX iv:245 . 03. 7 1  0  
- Class: cs.SE  

## ⚙️ Method/ Approach  
ECL AIR utilizes mult imodal foundation mo dels (such as G PT-4) to automate complex enterprise workflows. The system aims to overcome the lim itations of tradi tional automation technol ogies (e. g., RPA ) by providing near-human level under standing of workflows, along with rapid setup and low technical barriers. The method involves:  
- Generating step-by-step procedures (SOPs) from demonstrations  
- Executing tasks based on natural language descriptions and video inputs  
- Validating the completion of workflows through automated checks  

The project includes datasets and scripts for running experiments on both synthetic and real-world workflows, including a nursing workflow example in Epic.

## 🛠️ How to U se  
### 📦 Installation Steps  
1. Create a Conda environment:  
   ```bash
   conda create - n eclair _env pytho n=3 .10  -y  
   con da acti vate eclair_ env  
   ```
2. Clone the repository:  
    ```bash  
    git clone https ://github.com /HazyRes earc h/eclair -agents .git  
    cd eclair -ag ents /  
    pip install - r requir ements .txt  
    pi p inst all -e .  
    ```

### 🧪 Running Experimen ts  
To run the experi ments from the paper:  
```bash  
export OPENA I_API_KEY =<your_op enai_api_k ey>  
bash e cla ir/v ldb_exp eriments /demo nstr ate_ex perim ents /run_ex periments .sh  
bash ecl air/v ldb_ex perime nts/ex ecute_act ions /run_e xperim ents .sh   
bash e clair /vldb_ex periment s/ex ecu te_gr ounding /run_ expe rim ents . sh # [TOD O]  
bash ec lair /vld b_ex per ime nts/val idate_ exp erim ents/ru n_ex per imen ts.sh  
```

### 👨‍⚕️ Running the Hos pital Workflo w  
For the nursin ging workflow in Ep ic:  
1.Download the data into the `/data/ hospital_data` folder  
2.Run the end -to-end pipeline:  
  ```bash   
  cd ecla ir/age nt  
  python3 pip eline.py  
  ```

## 📘 Citation  
Please consider citin g this work if you find it helpful:  
```
 @misc {worn ow20 24auto mati ng,  
       title ={Automating t he Ent erpri se with F ound ation Mo dels },  
       auth or ={Micha el Worn o w and Av ani ka Nar ay an and Kr ista O psa hl-O ng and Qu inn M cInt yre and Ni gam  H. Sh ah and Chri stop her Re },  
        year ={201 4},  
         epr int ={241 5. 0 37  11},  
          arch ivePre fix ={arX iv},  
           pri maryCl ass ={cs.S E}  
 }  
```