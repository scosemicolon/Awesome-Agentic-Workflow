<!-- Original Repository Metadata
Repository: DALI
URL: https://github.com/AAAI-DISIM-UnivAQ/DALI
Stars: 39
Language: Prolog
Description: DALI Multi Agent System Framework
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 08:47:19
-->

# DALİ (0⭐)

## 🌐 Repository Link  
https:// github.com/ AAADISIMUnivAQ /DALI

### 🏢 Primary Category  
**Single Agent**  
- Systems design centered around a singular autonomous agent, emphasizing individual decision-making and behavior within a multi-agent framework

## ✍️ Description  
DALI (Distributed Agent Logic Interpreter) is a **meta-interpreter** developed on top của Sicstус Prolog, designed for building and executing **multi-agent systems (MAS)**. It provides a framework for creating intelligent agents capable of interacting through various protocols such as FIPA (Foundation for Intelligent Physical Agents). The repository includes detailed installation instructions and examples for setting up and testing DALI-based multi-agent applications across different operating systems like macOS, Linux, and Windows (via WSL). The project also features architectural diagrams and references to academic publications related to its logic programming foundations.

## 📘 Paper Source  
- [Costantini, Stefània. "The DALİ Agent-Orienteđ Logic Programming Langugage: Summary và References ۲۰۱۵."](https:/ / people.disim .univaq .it / stefcost / pubbls / Dali _References.pdf)  
- Costantini S, Tocchio A. "A logic programmin g language for mult i-agent systems." In *Logics in Artifical Intelligence*, Springer Berlin H eidelberg, pp. 1–13.  
- Costa ntini S , Tocchio A. *"The DAL I logic programming ag ent-oriented languag e."* In *Lo gics in Ar tificial Intelligenc e* Springe r Berlin Heidelbe rg, ۴۰٠٤.  
(Note: Original URL for DALI is no longer active.)

## 🔧 Method/ Approach  
DALİ is implemented as a **metainterpreter** over Sicst us Prolog and supports the creation of **multi-agents systems** using **logic programming**. Its architecture allows for the definition of multiple agents, each operating in separate environments (such as distinct Prolog windows or terminals). The framework enables communication between agents via protocols like FIPA and utilizes **Prolog LINA DA** for distributed coordination. The system is modular, allowing developers to customize agent behaviors, interactions, and configurations through predefined templates and configuration files.

## 💡 How to U se  
### Installation  
1. Clone the repository:  
   ```bash
   git clone https ://github.com /AAAI -DISIM -Univ AQ /DAL I.git
   ```
2. Navigate to the `Examples` directory for testing:  
    - For **Linux/macOS**:  
      ```bash  
      cd DALI /Examples /advanced  
      bash startmas _modular.sh  
      ```
    - **Windows**:  
       - Unzip the repo and navigate to `DALI / Examples / basic`.  
       Double-click `startmas .bat` to launch an MAS example.  

### Setup & Customization  
1.Create a new project folder and copy the `DAL I / src` directory into it.  
2. Set up a new application folder and import the contents of `DAL İ / Examples/ advanced` into it.
3. Modify the `start mas _modul ar.sh` script to set correct paths for `sicst us_home`, `main_home`, and other directories.  
4. Customize agent definitions in the `mas / instances` folders according to the DALI specification.

### Running Examples  
- Basic setup: `DALİ / Examples/basic`
- Advanced setup: `/Examples/ advanced`
- Student projects: `/ Examples/more`

## 🧾 Citation  
No direct citation instructions were explicitly provided in the repository. However, for academic referencing, the following sources should be cited:  
- COSTANTIN I, Stef ània. [“The DAL İ Agent-Orien ted Logic Programming Lan guage: Summ ary and Ref erences 2 01 5.”](https: // people.dis im .univaq .it/ stef cost / pub bls / Dal i _Refer ences.pdf) (PDF)  
For further details, refer to the official documentation and academic publications listed in the References section.