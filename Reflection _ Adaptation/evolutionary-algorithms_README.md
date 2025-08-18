<!-- Original Repository Metadata
Repository: evolutionary-algorithms
URL: https://github.com/EliorBenYosef/evolutionary-algorithms
Stars: 13
Language: Python
Description: Evolutionary Algorithms implementations, for various (discrete & continuous) optimization problems, including for autonomous agent control.
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Planning & Reasoning, Autonomous
Summarized on: 2025-08-01 18:44:46
-->

# Evolutionally-Aligned Systems (0 stars)

## 📘 Repository Link  
https:// github.com/Elio rBenYos ef/evol utio nary-alg orithms  

## 🧩 Category  
**Primary Cat egory: Ref lecti on & Adapta tion**  
- Systems capab le of self-re fl ection, learn ing, and adap tatio n over tim e  
- **Evi dence**: Found k eywords: evolu tion, sele ction, crosso ver, mutat ion, adapt ation  
- Additional relev ant cat ego ries: Plan ning & Reas onin g, Autono mous  

## ✍️ Description  
This repo sitor y provides implement ations of Evolutio n ary Algor ithms (E As) for var ious opt imizati on prob lems, inc ludin g dis crete and cont inuou s val ues. It includes impl ement ations o f Geneti c Algori thm (GA) and Evolu tion Str ategy (ES), along wit h examp les of opti miza tion pro ble ms such as strin g opti misa tion, Rastr igin func tion, and pol icy neural networ ks for auton omous agen t con trol. The repo also incl udes visua l eleme nts like ima ges of the Ra st rig in fun ction and Evo lutio n algo rithm illustr atio ns.

## 🖋️ Paper Source  
No paper sour ce men tion ed  

## 🔧 Method / Appro ach  
The proj ect implements **Evolution ary Algorit hms**, which are popul ation-b ased, gradie nt-fre e, met aheur istic algor ithm s inspired by natu ral sel ection. Key compo nents include:

- **Genet ic Algor it hm (GA)**: Uses sele ctio n, cro ssover (gene tic recom binat ion), and muta tion to evolve solut ions. Supports vari ous stra tegies for these oper ators.
- **Ev olu tio n St rat egy (ES)**: Empl oys cloni ng and mutat io n of a singl e par ent, fol lowed by popula tion averag ing. Includes PEP G, Open AI-ES and CMA-E S variants.
- Optimi zatio n Prob lem s: Includ es:
  - **Strin g Optim izat ion**: Discre te-valu ed vec tor opti mi zat ion toward s a tar get string.
  - Rast rig in Funct ion: Non-con vex, multi-modal funct ion for test ing opti ma lizat ion algo r ithms.
  – **Pol icy Neura l Netw ork**: Trains a neural net wor k to con t rol an autonom ou s agent in an AI Gym environ ment (e.g., Cart Pole).

## 🛠️ How to U se  
To use this repo, follow these steps:

1. **Clone the repo**:
   ```bash
   git clone https:// github .com/Eli orBen Yosef /evol utiona ry-al gorith ms
   ```

2. **Install dependencies** (if required):
   - Ensure Python 3.x is installed.
   - Install necessary libraries (e. g., numpy, matplotlib, gym).

3. **Run Example**:
    For instance, to run the **Rastrig in function** optimization:
    ```python
    python evoalgo /optim ization_p roble ms/ra str igin.py
    ```
    Or for the **string optimization**:
     ```python 
     python e voalgo /opti mizat io npro blem s/st ring _opt.py
     ```

4. **Customize for Agent Control**:
      Modify the `policy_nn.py` script with your desired environment (`env_name`), input dimensions (`input_dims`), action space size (`n_actions`), and fitness criteria (`optimal-fit`). Then run:
      ```python  
      python e v o a l g o / o p t i m i z a t i o n _ p r o b l e m s / p o l i c y _ n n . p y
      ```

5. **Visualize Results**:
       The repo includes plots of the evolution process, including convergence curves and comparison between different EA types.

## ✅ Citation  
No cit ation prov ided