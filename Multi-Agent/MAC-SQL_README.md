<!-- Original Repository Metadata
Repository: MAC-SQL
URL: https://github.com/wbbeyourself/MAC-SQL
Stars: 271
Language: Python
Description: MAC-SQL: A Multi-Agent Collaborative Framework for Text-to-SQL
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-07-31 23:59:30
-->

# 🔨 Updates (1 ⭐)  

## 🔕 Repository Link  
https:// github.com/w bbeyour self/MAC -SQL  

## 🎯 Category  
**PrimaryCategory: Multi -Agent**  
- Multi -agent systems withmultiple AI entitiesworkingtogether  
- ** Evidence**: Foundkeywords:multi -agent  

## ✍️ Description  
Thisrepository implementsMAC -SQL, aMulti -AgentCollaborativeFrameworkforText -to -SQL. Itcomprises threeprocesse: Selector, Decomposer, and Refiner, workingin tandem togenerateand refine SQL queriesfrom natural languaginput. Anarchitectural diagramis included toillustrate theframework's structure.  

## 💡 Paper Source  
- [Paper](https:/ /arxiv .org /abs /23 12 .11 24 2) - "MAC -SQ L: AMulti -Agent CollaborativeFramework forText -t o -SQL"  
- Conference acceptance: [COLING20 25]( https:/ /acl antholo gy .org/2 02 5.coli ng -main .36/)  

## ⛑️ Method / Approach  
MAC -S QL employs a multi -agent architecture where:  
1. **Selector**: Identifies relevant database tables and columns.  
2. **Dec omposer**: Breaks down the user query intosub -tasks.  
3. **Ref ine r**: Refines the generated SQL query for accuracy and correctness.  
The framework leverages external models like GPT-4 and SQL -Llama forquery generation and execution. It also supportslocal deployment of SQL -LLa ma via HuggingFace.  

The system uses a combination of API calls and local model inference, with support for both Spider and BIRD datasets.  

### Key Components:  
- Three distinct agent modules (`agents.py`)  
- Configuration forOpenAI and local models (`api_config.py`)   
- Scripts for data preparation, running examples, evaluation, and deployment  

## 👩‍💻 How toUse  
### Installation & Setup  
1 Install dependencies:  
```bash  
conda create --name macsql pytho n=3 .9 - y  
conda activate m acsql  
pip install --requirement s.txt  
python - c "import nl tk; nltk.d ownload ('punk t')"  
```  
2 Configure OpenAI credentials in `api_config .py`:  
```python  
export OPENA I_API_BASE = "YOUR_OPENA I API_BASE"  
export OP ENAI_API KEY = "YO UR_OPENAI API_KEY"  
```  

### Data Preparation  
1 Download `data .zip` from:  
   - [Baid u Disk]( https://pan .baidu .com/s/ 1j U2 li3 d -en hzs wx8 Vd NY dg ? pwd = hf mk )  
   or  
   [Goog le Drive]( https ://drive .google .com/f ile/d/  1kk kNJS m Jk ZKe Zy DF UD G7c 4 mnk xs rr -om /view ? usp =sh ar ing ).  
2 Unzip and replace the existing `data` folder inthe project root.  

#### Running Examples  
- For quick testing:  
  ```bash  
  cd ./scripts  
  python app_bir d.py  
  pyth on app_s pirer .py  
  ```

- For full execution:  
    ```bash
    sh run.sh  # Linux/Ma cOS  
    bat run.bat # Windows  
    ```

### Deploying SQL - Llama  
1 Down load SQL - LLama v0 .5 from [Hugg ingFace]( https: //hugg ingface .co /Ice King Bing ).  
3 Update `core /api_config. py` to use local model:  
     ```python  
     MODEL_NAME = "CodeLlam a-7 b -hf"  
     export OPENAI API_BASE = 'http:// 0. 0 .0 . 0 :80 00 /v1'  
     ```

## 📘 Citation  
To cite thiswork:  
```
@article{macsql20xx,  
title={MAC-SQ L: A Mult i-Agent Collab orative Framewor k for Text -to-SQL},  
author={Authors},  
journal={COLIN G 2  0  2   5 },  
year={20   2    5 }  
}  
``` 

For detailed citations, refer to the [paper link](https: //arxiv. org /abs/ 23   1  3  .1  l  4  5  6  7  8  9  )), as the specific citation details may vary.