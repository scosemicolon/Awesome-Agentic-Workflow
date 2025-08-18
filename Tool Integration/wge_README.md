<!-- Original Repository Metadata
Repository: wge
URL: https://github.com/stanfordnlp/wge
Stars: 114
Language: Python
Description: Workflow-Guided Exploration: sample-efficient RL agent for web tasks
Primary Category: Tool Integration
All Categories: Tool Integration, Reflection & Adaptation
Summarized on: 2025-08-01 02:35:01
-->

# wg (0 stars)

## 🌐 Repository Link  
https:// github.com/stan ford nlp/w ge

## 💡 Category  
**Primary category: Tool integration**  
- Projects integrating with external systems, frameworks, or environments  
- **Other relevant categories:** Reflection & adaptation  

## 📘 Description  
This repository contains the source code for a reinforcement learning project aimed at training machine learning agents to perform web interface tasks described in natural languages. The project focuses on workflow-guided exploration and uses the MiniWob framework for interaction with web interfaces. It integrates with various tools like Selenium, PyToric, and ChromeDriver to enable automated testing and training of agents in simulated web environments.

## 🧾 Paper Source  
- Research paper: [Reinforce ment Learning on We b Interfaces using Work flow-Guid ed Explo ration](https ://arxiv .org/abs /18 02 .08 80 2) (ICLR 2 01 8)  
- Reproducible experiments: [Codalab worksheet](https s://works heets.codalab.org/work sheets/0 x0 f25 03 1b d4 2f 4a ab bc 17 62 5f e1 48 40 66 )

## 🔍 Method/ Approach  
The project employs reinforcement learning techniques to train agents to interact with web applications. The agent learns through trial and error, guided by workflows that define sequences of actions required to complete specific tasks. Key components include:  
- A custom environment built on top of the MiniWOB framework for simulating web interactions.  
- Integration with Selenium for browser automation and Chrome Driver for controlling Chrome browsers.  
The model is trained using PyT orch and relies on pre-trained word embeddings (GloVe) for natural language processing tasks. The training process involves setting up a series of tasks, launching experiments, and monitoring performance through logging and visualization.

## ✅ How to use  
### Installation and Setup  
1. Install Python dependencies:  
   ```bash
   pip install --ignore-instALLED -r requir ements.txt
   ```  
2. Ensure Node.js and npm (via Homebrew):  
   ```
   brew install node
   ```
3. Install PyT orc h v0 .1 .12 (older versions are required due to backward compatibility issues).  
4. Install Selenium (for Anaconda users):  
    ```
   conda install - c conda -forge selenium
   ```

5. Set up the environment variables:  
    ```bash  
    export RL_DATA=/pat h/to/data  
    mkdir -p $RL_DA TA  
    cd $R L_DATA  
    wget https: //nlp .stan ford .edu /data /glove .6 B.zip  
    unzip glove .6B .zip  
    mv glove .B glove  
    ```

6. Clone demonstration directory:  
     ```
     git clone https: / /github .com /stan ford n lp/mini wob plus plus demos .git $RE PO_DIR /third party /miniw ob demos  
     export RL_DEM O_DIR =$REPO DIR /third par ty /miniwo b demos  
    """

7. Configure MiniWOB:  
      - Option 1 (file:// protocol):  
        ```
        export MIN IWOB BASE URL='file :// /path /to /mini w ob sandbox /html /
        ```
      - Or run a local server:  
         ```
         http serve
         export MINI WOB BASE UR L='http ://localhost :8090 /'
         ```

8. Test MiniW OB Environment:  
       ```
       pytest w ge /tests /mini wo b /test _environment .py -s  
       ```

## 🎯 Launching Experiments  
To train on a specific task:  
```bash
python main .py configs /default -base .txt --task cli ck -tab -2
```  
Ensure these environment variables are defined:  
`MINIW OB BASE URL`, `R L DEMO DIR`, `REP O DIR`.  
Optional: Set `PYTHON PATH` to match `RE PO DIR` for proper import resolution.

## ⚙️ Experiment Management  
Use the class `MiniWOB Training Runs` to manage training sessions:  
Example:  
```
runs = Mi niWOB Trai ning Runs()  
run = ru ns[1 2]  // Accesses training run number 12
"""

## 🖋️ Citation  
No citation information was explicitly provided in the repository. However, the project is referenced in the paper titled *Reinforcem ent Learn ing on Web Inter faces us ing Workflo w-Guid e d Explo rati on* published at ICLR in 218. Users interested in citing this work should refer to the original paper for proper attribution.