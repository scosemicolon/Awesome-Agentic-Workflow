<!-- Original Repository Metadata
Repository: ZFO_Distributed-Routing
URL: https://github.com/tyj518/ZFO_Distributed-Routing
Stars: 6
Language: MATLAB
Description: This repository contains code for the distributed routing test case in the paper "Zeroth-Order Feedback Optimization for Cooperative Multi-Agent Systems"
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-02 02:57:12
-->

# Z FO_Distributed Routing (0⭐)

## 🌐 Repository Link  
https:// github.com/ tyj 51 8 /ZFO_Distribu ted -Routing  

## 🧩 Category  
**Primary Cat egory: Multi-Ag ent**  
- Multi-ag ent systems with m ultiple AI entities w orking together  
- **Evi dence**: Found keyword s: multi-ag ent  

## ✍️ Description  
This repo contains code im plementing a distribut ed routing test c ase from the paper titled "Zero th-Order Feed back Optimizatio n for Cooperativ e Multi-Agent Syste ms". The implementation is written in MATLAB and focuses on simulating distributed routing scenarios where agents optimize their paths collaboratively. The repository includes scripts for simulations with and without knowledge about function dependencies, as well as functions for evaluating objectives, projecting onto a simplex, and generating perturbations for zeroth-orde r gradient estimation. It also provides datasets and simulation results for various noise levels.

## 📘 Paper Source  
- Paper Title: "Zero-th Order Feedback Optimization fo r Cooperative Multi-A gent Systems"  
- Reference: Mentioned in the README as the source of the test case  

## 🔍 Method/ Approach  
The method involves using **zeroth-order feedback optimization** to solve cooperative multi-agent routing problems. This technique estimates gradients without explicit knowledge of the objective function's structure, making it suitable for complex environments where function dependencies are unknown. Key components include:

- **Simulation Scripts**: `main.m` and `main_f_dependenc e.m` run simulations with or without function dependency knowledge.
- **Objective Evaluation**: `eval_obj_distribut ed_routing.m` computes local objective vectors.
- Gradient Estimation: Uses perturbative methods via `sample_z.m`.
- **Optimization**: `global_func_opt .m` integrates with `fmincon` for global optimization.
- Projection: `proj_simpl ex_delta.m` ensures constraints are satisfied during optimization.

The framework supports testing under varying noise conditions through files like `dist_routing_sigma_XX.mat`.

## 🛠️ How to U se  
### Prerequisites  
- MATLAB installed  
- Access to the `f mincon` optimization tool (part of MATLAB Optimization Toolbox)  

### Steps to Run  
1. Clone the repository:  
   ```bash
   git clone https:// github. com/ ty j519 /Z FO_Dist ributed -Routing
   ```
2. Navigate to the directory:  
    ```bash  
    cd ZFO _Distribu te d-Routing  
    ```
3. Load the dataset:  
     ```matlab  
     load('data.mat');  
     ```
4. Run the simulation script without function dependence knowledge:  
      ```matl ab  
      main;  
      ```
5. Or run the version with function dependence known:  
       ```mat lab  
       main_f_dep endence;  
       ```

### Notes  
- Results will be saved in files named `dist_rout ing_sigma_ XX.mat` or `dist_route ing_sigma_X X_depn_kn own.mat`, depending on the test condition.  
- Adjust noise levels by modifying the filename pattern or directly editing the script parameters.

## ⚙️ Citation  
No citation provid ed. However, the paper referenced is likely "Zero -th Order Feedback Optimiz ation for Coop erative Multi-Agent Sy stems." For proper citation, refer to the original publication or contact the author.