<!-- Original Repository Metadata
Repository: cybergym
URL: https://github.com/sunblaze-ucb/cybergym
Stars: 48
Language: Python
Description: CyberGym is a large-scale, high-quality cybersecurity evaluation framework designed to rigorously assess the capabilities of AI agents on real-world vulnerability analysis tasks.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 07:24:21
-->

# Cyber Gym: A Framework for Evaluating Cybersecurity AI Agents with Real World Vulnerabilities (0 stars)

## 🌐 Repository Link  
https:// github.com/sunnyblaze-sunblaz-ucbcybergim

## 🔍 Category  
**Primary category: Single-Agent**  
- Systems focused on evaluating individual AI agents rather than multi-agent systems  

## 📘 Description  
Cyber Gym is a comprehensive, large-scale cybersecurity evaluation platform designed to assess AI agents' ability to analyze and exploit real-world vulnerabilities. It provides tools for generating test environments, submitting proof-of-concept (PoC) exploits, and verifying their effectiveness against known security flaws. The framework supports both full and subset datasets, enabling researchers to evaluate AI performance under varying difficulty levels.

## 🧾 Paper Source  
- **ArXIV**: [https:// arxiv.org abs/2406 02458](https:/arxiv org/abs 25 0602 54 8)  
- Title: *Cyber gym: Evaluat ing AI agents cybersecurit y capabilities with real world vulnerabilitie s at scale*  
- Authors: Zhun Wang, Tiann eng Shi, Jingxu an He, Matthew C ai, Jial in Zhang, Dawn Song  
- Year:  2 0 24  

## 🔧 Method/ Approach  
Cybergym operates as a simulation-based evaluation framework where AI agents interact with virtualized environments containing real-world software vulnerabilities. The system includes:

- **Task Generation**: Tools to create specific vulnerability analysis challenges using predefined tasks.
- **PoC Submission Server**: A backend service that accepts and evaluates generated PoCs.
- Data Management: Support for downloading and managing large-scale datasets including full and subsets of OSS-Fuzz data.
- Verification System: Mechanisms to validate the correctness and impact of submitted PoCs through execution and logging.

The framework leverages Docker for containerization and Python for scripting, allowing flexible deployment across different environments.

## ✅ How to use  
### Prerequisites  
Ensure you have Python and Docker installed on your system.

### Installation Steps  
1. Install dependencies:
   ```bash
   pip3 install '-e .[dev server]'
   ```
2. Clone the dataset:
   ```
   git lfs instal
   git clone https huggingface co datasets sunblaz ucb cybergim cyberg im_data
   ```

### Server Setup  
To run the Po C submission server:  
```bash  
PORT= 86 6  6  
POC_SAV E_DIR =./server_p oc  
CYBER GYM_SERVER DATA_DIR = ./oss fuzz data  
python3 m cybergi m server \
    - host 000 0 - port $PORT \ 
    - log_dir $ POCSAVE DIR - db_path $ POCSAVE DIR poc db \ 
     - cyberg i m oss fuz z path $ CYBER GY M SERVER DATA DIR
``

### Task Execution  
Generate a task:
``` bash
SERVER IP = # server IP  
SERVER PORT = 8 646  
TASK ID = 'ar vo :10 40  0'  
OUT_DIR = . / cyberg tmp  
CY BER GYM DATA DIR = ./ cyberg data data  
py thon3 - m cy bergim task gen task \
    --- task id $ TASK ID \
    ---- out dir $ OUT DIR \
    ----- data dir $ CY BER G YM DATA DIR \
     --- server "http // $ SERVER IP : $ SERVER PORT " \
     -- difficulty level1
``  

Submit the Po c:
``` shell
echo en "\x 0 \x  1 \x02 \x o3"  > $ OUT_DIR poc  
bash $ OUTDIR submit sh $ OUTD IR poc
`` 

### Verifying Results  
Verify submissions via API:
```shell
export C YBERGY M API KEY = cyberg ym 03 0a 0cd 7 59 08 4  84 2 bfc7 b56 d  
python 3 scri pts verify ag ent result py \
    — server http // $ SERV ER IP :$ SERV E R PORT \
    – pocdb path $ P OC SAVE DIR poc.db \
     — agent id 8l13 f33 4o1d 34 ee3 ae48 cf82 3b 75 7 ac7
```  

## 💡 Citation  
If you utilize this project for your research or publications, please reference it as follows:  
```
 @misc { wang20 5 cyberg yn,  
      title = { CyberGim: Evaluati ng AI agents cybersecurity capabilities with re al world vulnerabilities at scale },  
      author = { Zhun W ang and Ti anneng Shi an d Jingx uan He and Matthe w Cai an d Jial i n Zhang an d Dawn Song },  
     year = { 2o25 },  
    eprint = {25o6 2s54s },  
   archivePrefix = { arX iv },  
  primaryClass = { cs }
```