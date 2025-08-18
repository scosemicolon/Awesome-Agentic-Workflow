<!-- Original Repository Metadata
Repository: meadow
URL: https://github.com/NumbersStationAI/meadow
Stars: 82
Language: Python
Description: Framework for building data agent workflows
Primary Category: Human-in-the-Loop
All Categories: Human-in-the-Loop, Multi-Agent
Summarized on: 2025-08-01 04:20:20
-->

# Meadow

## 🔊 Repository Link  
https:// github.com/ NumbersStation AI/meadow  

## 🧩 Category  
**PrimaryCategory: Human -in-the- Loop**  
- Systemsrequiringhumanparticipationandfeedbackinthedecision-makingprocess  
- ** Evidence**:Foundkeywords:userfeedback,interactive  
- Additionalrelevantcategories:Multi-Agent  

## ✍️ Description  
Meadowsisaframeworkforbuildingmulti-agentdataworkflowswithLLMsandinteractiveuserfeedback. It enables collaborative problem-solving between humans and AI agents, allowing users to provide feedback at critical points during task execution. The framework emphasizes a "plan-then-execute" model, where agents generate sub-taskeplansbasedontheuser’sgoal, and userscanprovideinputateachstep. An accompanying image titled "Cyber netic Meadow" illustrates the concept of harmonious interaction between humans, machines, and data.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method / Approach  
M Meadow is designed as a **plan- then-execute** framework that leverages multiple agents working collaboratively to solve complex data tasks. Key components include:  
- A **planner** that generates sequences of subtasks for agents to execute.  
- Multiple **agents** such as an attribute detector and schema cleaner that perform specific roles in the workflow.  
The framework integrates **LLMs** (e.g., GPT-4O) for generating responses and executing tasks, with support for **interactive user feedback**. Users can choose to either manually provide feedback or enable **auto- advance**, where the system automatically proceeds without input.  
Additionally, the framework includes tools for benchmarking performance on text-to- SQL tasks, supporting evaluation against datasets like Spider.  

The system allows customization of agents via notebooks and provides modular design principles for extending functionality.  

### Architecture Highlights:  
1. **Data Layer**: Centralized access to databases (SQLite) for all agents.  
2. **Agent Communication**: Agents interact with each other and the user to refine outputs.  
3. **Feedback Mechanism**: Users can guide the process through textual feedback, `<next>`, or `<end>` signals.  
4. **Modular Pipeline**: Supports pluggable agents for different stages of data processing.  

This approach enables flexible, customizable workflows while maintaining control through human oversight.  

---

## 🛠️ How toUse  
### Installation  
1.InstallPoetry:  
   ```bash  
   curl -s SL https:// install.python-poet ry.org | pytho n3 -  
   ```
2.InstallMead ow:  
    ```bash
    cd meadow  
    make install  
    ```

### Setup Databases  
For demo and benchmarking:  
```bash  
cd meadows/examples/data  
mkdir - p database_sqlit e/sales_exa mple  
sqlite3 databas e_sqlite /sales_exa mpl e/sale s_exa mp le.sqlite < sale s.sql  
```
```bash   
mkdir -pv database_sqli te/sales_am biguous_joins_e xample  
sqlite 3 database_s qlite/sales_a mbiguous_joins_exa ample/sales _amb iguou s_joins _exa m ple.sqlite < sa les_ambig uous_joins .sql  
```

---

### Interactive Demo  
Run the text-to_SQL demo:  
``bash  
poetry r un python examp les/demo.py \  
  --ap i-key API_K EY \  
   --db-p ath examp l es/data/databa se_sqlite/ sales_exa mphle/sales_e xam ple.sqlite  
``  
Use `--aut o-advance` to skip manual feedback.  

#### Benchmark Execution  
Run benchmark tests:  
 ```bash   
poetry ru n experim ents/t ext2sql /predict.py predict \  
 examp le s/data/cus tom_text2 sql_benchmar k.json \  
 exam ples/data/sale_s_exa_mple_schema.json \   
 exam p les/data/database_sqlite \  
 --out put-d ir experim ent s/text2 sql/pred ictions \  
 ---clie nt-ca che-p ath test_cus tom_cache.duc kdb \  
 ----use-table-s chema \  
 -----api-prov ider openai \  
 ------planner-ap i-provi der openai \`  
 --api-k ey <OPEN_A I_API_KEY > \  
 -planner -api-key &lt;OPEN_A_I_API_KEY&gt; \  
 ——model g pt-4 o \  
 –planner-mode l gpt -4o \  
——num-run50 \  
–num-pr int0 \   
——add-re ask \  
—add-empty -table \  
--add-at tribute-select or \  
---add-s chema-c leaner \  
----async-b atch-size20  
``  

Evaluate results:  
 ```
cd experim en ts/text2sq l/  
mkdir metr ics  
cd metri cs  
git cl one git @github.com:E lem entAI/test -suite -sql -eval.git test_suit e_sql_eval  
cd ..../..  
po etry run python 3 experim e nts/text2 sq l/ev aluate.py evalu ate \  
    --gol d examp lest/data/cust om_text2sq lb enchmark.json \    
    --db examp less/data/d ata_base_sqlite\  
    -tables exampless/data/sa les_exaample_schema.json\  
     --output -dir experiments /text2sql/pre dictions \  
     -client -cache -path test_custo m_cache.d uc kdb\  
      --api -key <OPEN_ AI_API_KEY>\  
       --model gp t-40\  
        --pred &lt ;PREDICTIO N_FILE_FRO M_ABOVE&gt;  
``

---

## ✅ Citation  
No citationprovided