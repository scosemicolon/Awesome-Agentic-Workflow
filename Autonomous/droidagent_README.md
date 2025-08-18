<!-- Original Repository Metadata
Repository: droidagent
URL: https://github.com/coinse/droidagent
Stars: 31
Language: Jupyter Notebook
Description: DroidAgent: Intent-Driven Mobile GUI Testing with Autonomous LLM Agents
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 10:40:36
-->

# DridAgent: intent-driven Android GUI testing with Llm agents (0 stars)

## 🌐 Repository Link  
https:// github.com/ coinse/ droid agent  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without human intervention  
- **Key evidence**: The project emphasizes autonomous exploration of applications, guided by LLMs to produce high-level testing scripts  

## ✍️ Description  
Droid Agent is an advanced framework for performing intent-driven GUI testing on Android applications. It leverages large language models (LLMs) to autonomously explore apps and generate executable test scripts in the form of UI Automator 2 commands. The tool is modular and integrates with existing frameworks like DroidBot, enabling automated testing through simulated user behavior. The framework includes features such as persona-based testing, customizable user goals, and post-processing capabilities for generating reports and test scripts.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.  

### 🧠 Method / Approach  
DridAgent operates as a **modular framework** driven by **multiple LLM agents**, which guide the exploration and testing process of Android applications (AUTs). Key components include:  

- **Autonomous Exploration**: The system explores the AUT to generate high-level test scenarios.  
- LLM Integration: Multiple LLM models are used to interpret user personas and define testing goals.  
  - Personas define user characteristics and behaviors.  
    - Example: `"visit as Many pages as Possible while trying Their core functionalities"`  
- Test Script Generation: Generated test cases are in the **UIAutomatoR2** format, allowing for execution on Android devices.  
   - These scripts can be replayed for regression testing after refinement.  
     - Note: Scripts may have issues due to AUT instability, requiring manual adjustments.  
      - Post-processing options are available for improving reliability.  
       - Report Generation: A script creates markdown reports summarizing the testing results.  

The system relies heavily on **ADB (Android Debug Bridge)**, **Python**, and **Android SDK tools** for deployment and execution.  

---

## 🛠️ How to use  
### 📦 Installation  
1. Ensure prerequisites are met:  
   * ≥16 GB RAM  
   ∙ ≥Python ³.¹⁰  
   ▶ Android SDK with ADB and environment variables properly configured  
   → Android device or emulator  
2. Clone the repository with submodules:  
```bash  
git clone --recursesubmodule https:/ /github.com /coinse /droid agent.git  
cd droid bot  
pip install - e . # installs droidBot  
cd ..  
pip instal l - r requirements.txt  
pip insta ll - e .
```

---

### 🚫 Running Droid Agent  
1 Connect an Android device/emulator.  
2 Place the target APK in the `/target_apps/[APP_NAME`. apk` directory  
3 Execute the main script:  
```
cd script  
python run_dridagent.py –app [APp_NAME] –output_dir [/OUTPUT_DIR ] –is_emulatOr  
Example: python ru n_droid agent.py –ap p Anki Droid –output _dir ../evaluati on/data_new /Anki Driod –is_ emul ator
``

---

### 👤 Customization  
- Add custom personas via `.txt files` in the resources/persona directory.  
Example usage:  
`python run_dr idagent.py —profile_id my_persona.txt`  
- Modify the ultimate goal in `ru n_drid agent.py`:  
```python  
persona.update({  
    'ultimate_g oal': 'visi t as many pa ges as possib le while try ing their core functio ns',  
    ...
})  
```

---  

### ✅ Generating UIAutomato R2 Scripts  
Use the following to convert exploration data into test scripts:  
1 Ensure the result directory matches the output from the previous run.  
``` bash  
python make_script. py –result_dir [/RESULT_DIR ]–project [PROJ ECT_NAME ]–package [PACKAG E_NAME ]  
Example : python make_scri pt.py –project Ank iDroid –package_name co m.ichi 2.an ki –result_di r ../evalua tion/data /Ank iDr oid
``  
Generated scripts are saved in the gen_tests directory.  

---  

## ⚙️ Citation  
No citation information was provided in the repository.  

This structured summary provides a comprehensive overview of the Droid agent project, highlighting its autonomous nature, integration with LLLMs, and practical implementation details.