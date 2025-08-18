<!-- Original Repository Metadata
Repository: Quadratic-Programming-for-Continuous-Control-of-Safety-Critical-Multi-Agent-Systems-Under-Uncertaint
URL: https://github.com/EXPSIN/Quadratic-Programming-for-Continuous-Control-of-Safety-Critical-Multi-Agent-Systems-Under-Uncertaint
Stars: 13
Language: MATLAB
Description: Quadratic Programming for Continuous Control of Safety-Critical Multi-Agent Systems Under Uncertainty
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-08-01 18:34:59
-->

# Examples

## 🔖 Repository Link  
https:// github.com/ EXPSİN / Quadratic-Programming -for-Continuous -Control-of -Safety -Critical -Multi-Agent -Systems -Under -Uncertaint  

## 🎯 Category  
**PrimaryCategory: Multi -Agent**  
- Multi -agent systems withmultiple AI entitiesworkingtogether  
- ** Evidence**: Foundkeywords:multi -agent  
- Additionalrelevantcategories:Autonomous  

## ✍️ Description  
Thisrepository contains simulations related to thepaper *"QuadraticProgramming forContinuousControl ofSafety - CriticalMulti - AgentSystems UnderUncertainty."* Theproject includes MATLAB scripts for simulating various experiments, including comparisons with original methods, three quadrotor systems in 2D space, and the impact of gain parameters on safety. An animated GIF is included to illustrate one of the simulations.  

## 💡 Paper Source  
[Research Paper]  
- Title: *Quadraticprogramming forcontinuouscontrol ofsafety - criticalmulti - agentsystemsunderuncertainty*  
- Authors: Wu, Si; Liu, tengfei; Egerst edt, Magnus; Jiang, zhong -ping  
- Journal: IEEE Transactions onAutomatic Control  
- Year:  2 02 3  
- Publisher: IEEE  
- DOI: [DOI not explicitly provided, but accessible via IEEE Xplore](https://ieeelxplore.ieeee.org/ abstract/document/ 10 04 37 32)  

## 🔧 Method / Approach  
The method focuses on using quadratic programming (QP) for continuous-time control of multi-agent systemswith uncertainty. It aims to ensure safety and robustness in dynamic environments by incorporating constraints into the optimization framework. The simulations demonstrate how different factors such as gain parameters affect system safety under uncertain conditions. The approach likely involves formulating control objectives as QP problems with safety constraints, which are then solved numerically.  

The implementation uses MATLAB for simulation, with specific files like `S0 1_compare_original_resh aped.m`, `S 0 2_three_quadrotors _2 D.m`, and `S_03_ga in_impact_sa fety.m` representing different experimental setups.  

### Key Technical Concepts:  
- Quadratic Programming (QP): Used for optimizing control inputs subject to constraints.  
- Safety Constraints: Ensuring safe operation in uncertain environments.  
 - Dynamic Uncertainty: Modeling and handling uncertainties in system dynamics.  

 ## 🛠️ How toUse  
1. **Clone the Repository:**  
   ```bash
   git clone https:// github .com / EXPS IN / Quadr atic -Progra mming -for -Contin uous -Contro l-of -Sa fety -Critica l -Multi -Age nt -Sys tems -Und er -U ncertaint.git
   ```
   
2. **Install Dependencies:**  
Ensure you have MATLAB installed, as the simulations are implemented in MATLAB. Some functions might require additional toolboxes (e.g., Optimization Toolbox).  

3. **Run Simulations:**  
Open MATLAB and navigate to the directory containing the `.m` files. Run the following scripts:  
   - `S1_compare_ original_ reshaped.m`: Compares the proposed method with the original approach.  
   -- `S2_three_ quadrotors 2 D .m`: Simulates a multi-quadrotor system in  3D space.  
    - ` S3_gain_impact_safety .m `: Demonstrates the effect of gain values on system safety.  

4. **View Results:**  
The repository includes an animated GIF (`gif`) showing the results of one of these simulations. You can view it directly from the repository or generate it within MATLAB using the provided scripts.  

5. **Customize Experiments:**  
Modify the parameters in the `. m` files to test different scenarios, such as varying levels of uncertainty or changing control gains.  

6. **Visualizations:**  
Some simulations produce plots or animations that help visualize agent behavior and safety performance over time.  

7. **Documentation:**  
Refer to the paper for detailed theoretical background and mathematical formulations.  

8. **Reproducibility:**  
Follow the same setup and parameter choices as described in the paper to reproduce the results.  

9. **Troubleshooting:**  
If issues arise during execution, check for missing toolboxes or syntax errors in the MATLAB scripts. Ensure all required files are present in the working directory.  

10. **Contribution:**  
Feel free to extend the simulations or propose new experiments based on the framework presented in the repository.  

---

## 📘 Citation  
[Academic Citation]  
```latex
@article {Wu -Liu -Egersted t -Jiang -20  1 -TAC ,  
title = {Quadratic programmin g for continuous contro l of safety -critical multi -agent sys tems under uncertainty},  
author = {W u, Si an d Liu, Ten gfe i and E gerst edt, Magn us and Jia ng, Zhon g -Ping },  
journal = {IEEE Transactions o n Automat ic Cont rol},  
year = {203},  
publisher = {IE EE}  
}
```  

[Usage Instructions]  
If citing this work in an academic context, please reference the paper as above. This repository serves as a simulation companion to the referenced paper and should be cited accordingly.