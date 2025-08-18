<!-- Original Repository Metadata
Repository: tulip_agent
URL: https://github.com/HRI-EU/tulip_agent
Stars: 40
Language: Python
Description: autonomous agent with access to a tool library
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 08:32:34
-->

# 🎃🤖 tulип agent (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/H RI-EU /tul ip_agent  

## 🧩 Category  
**Primary Cat egory: Autonomo us**  
- Fully autonomo us systems capab le of indepe ndent operatio n  
- **Additio nal relevan t cat ego ries**: Plan ning & Reaso ning  

## ✍️ Description  
The `tuli p agent` is a refere nce implementat ion of an L LM-back ed agen t that acces ses a larg e numbe r of too ls via a too l libra ry. This appro ach reduc es cost s, enab les the use o f too l sets th at excee d API limi ts or con text win dows, and increas es flexibil ity wit h regar d to the too l set used. The repo contains impleme ntations of various agent types, including baseline agents and advanced variants with planning capabilities. It also includes evaluatio n modules and examples for testing and demonstration.  

## 💡 Paper Source  
- [arXiv:24 07 .21 77 8](https ://arx iv.org/ abs/2 40 7. 216 78 )  

## ⚙️ Method/ Approach  
The proje ct uses a combination of Large Lang uage Models (LLMs), function introspection, and a tool li brary to enable autono mous agen ts. Key compone nts include:  
- ✅ **Function Analysis**: Generates OpenAI-compatible tool descriptions via introspectio n of Python functions.  
- 🌸 **Tool Library**: Combines a ve ctor store for sema ntic searc h among tools with tool execu tion.  
  - Supports multiple agent types: `BaseAg ent`, `Na iveToo lAgent`, `Co tToo lAg ent `, and vari ants with acce ss to a too ll ibrary like `Minim alTu lipAg ent`.  
- ⚒️ **Planning & Reason ing**: Implements CoT (Chain-of-Thought) reasoning for task decomposition and tool selection.  
    - Variants include `C otT ulipAg ent` and more advanc ed ones like `Aut oT uli pAg ent ` and `D fsT ul i pAg en t`.  
    -

## 🛠️ How to U se  
1. **Setup Environmen t Variables**:  
   - For OpenAI APIs: Set `OPENA I_API_KEY`.  
   For Azure: Set env varia bles `AZUR E_O PENAI _API_KEY`, `_API_VERSIO N`, and `_ENDPOI NT`.  
     - For OAI-compatibl e endpoi nts: Set `_BASE_URL` an d `_API_KEY`.  

2. **Install Dependencies**:  
    ```bash
    poetry install
    # or
    pip install - e .
    ```

3. **Run Examples**:  
     ```bash  
     poetry run python exampl es/cal culator_examp le.py
     ```

4. **Development Notes**:  
  Use `pre-comm it` hooks, `ruff` for linting, `black` for formatting, and `isort` for import sorting.  
   Run tests with:  
   ```bash   
   poetry run pytho n -m unitt est disc over test s/
   ```

5. **Troubleshootin g**:  
      - Fix SQLite version issue by adding `pysqlit e3-bina ry` and modifying ChromaDB init file.  

---

## 📘 Citation  
No citation provid ed.