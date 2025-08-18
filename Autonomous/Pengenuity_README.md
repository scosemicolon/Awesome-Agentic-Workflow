<!-- Original Repository Metadata
Repository: Pengenuity
URL: https://github.com/dory111111/Pengenuity
Stars: 61
Language: Python
Description: Pengunuity is an experimental open-source autonomous AI Agent that aims to replicate the structure of human memory.
Primary Category: Autonomous
All Categories: Autonomous, Tool Integration, Planning & Reasoning
Summarized on: 2025-08-01 06:00:10
-->

# Penguity: React Agent with Humane Memory System  (0 stars)

## 🌐 Repository Link  
https:// github.com/dor y11  11 /Peng uinity  

## 📘 Category  
**Primary Cat egory: Tool Inte gration**  
- Projects th at integrate w ith exte rnal tools, APIS, or t hird-p arty se rvices  
- **Additio nal relev ant cat egori es**: Autonomo us, Plan ning & Reason ing  

## ✍️ Description  
Penguity is an experim ental open-sour ce auton omous AI agen t desig ned to replic ate the struc ture of hum an memor y. The pro ject aim s to crea te an AI ag ent that ca n lea rn and reaso n lik e a hum an, with th e hope o f bett er und erst andin g the nat ure of hu man cog nitio n. The syst em uses a human-like mem ory structu re com posed of pr ocedur al, sem antic, and episod ic memo ry st ores. It is de veloped bas ed on LangCh ain and op erates using G PT-3 .5. The repo includes a demo video, diagr ams of the m emo ry sys tem, and a detailed explana tion of its operat ion cycle.

## 🔍 Paper Source  
No paper sour ce men tioned  

## 🔨 Method/ Approach  
Penguity implements a **ReAct agent framework**, combining **reasoning** and **action** phases to perform tasks. Its core innovation lies in its **human-like memory system**, which consists of:

1) **Proce dur al Memor y**: Stores and retrie ves too l usag e proced ures. It sav es inform ation abou t extern al tools specif ied by the us er.
   
2) **Semant ic Memo ry**: Stores an d retreives conce pts and know ledge. It sa ves kn owled ge obta ined thr ough en tity extrac tion.

3) **Epi sodic Mem ory**: Stores a nd retr ieves spe cific eve nts or episo des. It save s the sequenc e of agen ts' act ions.

The agen't follows a loop-based process:
- Generates a task lis t based on user goals.
- Searches for rele vant memorie s (concepts, past reas oning, and action res ults).
- Determines the next ac tion based on search resul ts.
- Executes the action us ing exte rnal tools.
- Performs entit y extrac ti on on the result s, lear ns new con cepts, and stor es the reaso ning and actio ns as an epis ode in memo ry.

The system is built on **LangChain** and uses **GPT -3. 5** as the defau lt model. It supports customizatio n of tools and has plans for local LLM suppor t and vector store compati bility.

## ⚙️ How to Us e  
### Installation Steps  
1. **Clone the repository**:  
```bash  
git clone ht tp s://gith ub.com/d ory11000/P engu inity.git  
```

### Setup Steps  
2. **Navigate to the dire ctory**:  
```
cd Peng uinity  
```.

3. **Install depend encies using Poetry**:  
 ```bash  
poetry inst all  
 ```.  

4. **Rename and configure `.env`:**  
   - Rename `. env.sam ple` to ` .env`.
   - Fill in the fol lowing variab les:
     - `OP ENAI_API_ KEY`: Your OpenA I API key.  
     - ``GOOGL E_API_KEY``: Your Goog le API key .
     - ```
       GOOGLE_CSE_I D``: Y our Google Cust om Se arch En gine ID .

### Usage Example  
5. **Run the Peng uity Pyth on modu le**:  
 ```
poet ry run pyth on src/m ain.p y  
 ```

## ✅ Citation  
No cit ation prov ided  

---  
*Note: The repo appears to be incomplete or under active developmen t, given the lack of documentation and limited features.*