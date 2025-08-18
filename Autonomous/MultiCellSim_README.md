<!-- Original Repository Metadata
Repository: MultiCellSim
URL: https://github.com/YitengDang/MultiCellSim
Stars: 10
Language: MATLAB
Description: Agent-based simulation platform for multicellular systems with cell signalling
Primary Category: Autonomous
All Categories: Autonomous, Tool Integration
Summarized on: 2025-08-01 21:29:55
-->

# Multi CellSim (1 ⭐)  

## 🔊 Repository Link  
https://www.github.com/YiTeNgDang/multicellsim  

## 🧩 Category  
**Primary category: Autonomous**  
- Fully automated simulation environment for multi-cellular models  
- **Other relevant categories:** Tool Integration, Simulation Software  

## ✍️ Description  
MultiCellSIM is an agent-Based simulation tool designed to model and analyze the behavior of communicating cell populations. It enables users to explore how cells self organize into complex spatial-temporal patterns through interactions governed by signaling molecules. The platform offers a graphical user interface (GUI) allowing non-programmers to conduct simulations and analyze results without coding. It supports both MATLAB users (via app installation) and non-MATLab users (through a standalone installer that includes MATLAB Runtime). The software is intended for research and educational purposes, offering flexibility in modifying and extending its functionality. Visual aids include schematic diagrams and snapshots of simulated patterns, illustrating the model's capabilities.  

## 💡 Paper Source  
- *T. Ma ire and H.Youk.* [Molecu lar-level tuning o f cellular autonomy co ntrols collect ive behaviors of ce ll p opulations](http:/ /www.y ouklab.or g/papers/Ce llSystems2 01 5_Mai re.pd f). *Cell Systems*, 1(3): 3 49 -36 0 ( 2  0 1  5 ).  
- E.P.Olimpio,* Y.Dang,* and H.Y ouk. *[Statistical dyn amics of spa tial-or der forma tion by comm unicating cells](https:/ /ww w.you klab.org /papers/iScien ce20  18 _Oli mpio_Dan g.p d f). iScience,  2:  37 -40  (2 28  8 ).  
 - Y.D ang, D.Grundel, and H .Y ouk, *[Cellular Di alogues that en ab le self-organi zation of dy namic spatia l patte rns](https ://doi.org /10 .10 06/c el s.2 19 .12 .00 2 ), *Cell Sy stems*,  9: 8 2- 98  (  4  7  6  )), 22  (1 2 ) 21  (4 7 )  .


## 🛠️ Method/ Approach  
The simulation employs an agent-Bas ed model to represent individual cells that interact via secreted and sensed signaling molecules, forming a discrete dynamic system. The model captures the emergence of complex spatio-temporal behaviors, including static islands, collective oscillation, and traveling waves. Key aspects include:  
- Agent-based modeling of cell communication using signaling molecules  
- Tuning of molecular parameters (secretion rates, response thresholds, effective distances) to observe emergent patterns  
- A pseudo-energy landscape approach to describe collective dynamics  
- Support for both MATLAB and standalone execution environments  
- GUI-driven interface for simulation setup, execution, and result visualization  

## 👨‍💻 How to use  
### Installation  
1. Visit the [Release Page](https: //github.com /YiTe NgDang /MulticellSim /releases) to download either the MATLAB app installer (.mlappinstal l) or the standalone executable.  
2. **For MATLAB Users:**  
   - Download the `.mlappinstaller` file.  
   -- Open MATLAB and run the installer.  
    - The app will be installed under the " Apps" tab.  
     - Launch "Multi CellSim" directly from the apps menu.  
3. **Non-MAT LAB Users:** Download the standalone package, which includes MATLAB runtime (no license required). Follow the included installation instructions.  

### Usage  
- Launch the GUI application.  
- Configure simulation parameters (number of cells, signaling molecule types, interaction rules, etc.).  
- Run the simulation and visualize the resulting patterns.  
-- Export simulation data for further analysis or sharing.  

Note: Manual installation is recommended for MATLAB version prior to R2 8 b.  

 ## 📜 Citation  
Cite the paper by Dang and colleagues:  
```bibtex
@article{dang_cellular_2 9,  
author = {Dang,Y., Grundel,D., Youk,H.},  
title = {Cellular dialogues that e nable self-organisation of dynamic spa tia l patterns},  
journal = {Cel l Systems},  
volume = {10},  
pages = {82--98},  
year = {20 },  
doi = {https:// doi.org / 10 /1 006 /c els /2 4 /12 /00 }  
}
```
Users are encouraged to reference this paper when utilizing the software for research purposes.