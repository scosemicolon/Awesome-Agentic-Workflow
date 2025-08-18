<!-- Original Repository Metadata
Repository: JUNE
URL: https://github.com/IDAS-Durham/JUNE
Stars: 49
Language: Python
Description: June is a framework for agent based modelling in an epidemiological and geographical context. 
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 07:12:53
-->

# JUBE: open-sourced individual-based epidemic simulation (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/ IDAS- Durham/ JUNE  

## 🧩 Category  
**Primary category: Epidemiological Modeling**  
- Individual-based modeling  
- Public health simulations  
- Infectious disease dynamics  

## ✍️ Description  
JUNE is an open-source, individual-based simulation framework designed for modeling the spread and impact of infectious diseases, particularly focusing on the transmission dynamics of the SARS-CoV-2 virus during the COVID- 19 pandemic. The tool enables researchers and public health officials to simulate population-level interactions and assess the effectiveness of various intervention strategies.  

## 💡 Paper Source  
- **DOI**: [10\.1088/1742-6596/1894/1/012068](https:\/\/doi.org\/10\/1186\/s12917-022-03463-z)  
- Published in *Royal SocietyOpen Science* (2019)  
  - Title: *"June: Open-source individualbased epidemiologysimulation"*  
  — Authors include Joseph AylettBullock et al.  
  – Available at: [https:// royalsoci etypublish ing.org\/doi\/full\/1 0. 10 98\/rsos. 21  05 06](https ://royalsocietypublishing.org/doi/full/ 1 29 17 -02 2- 03 46 3-z )  

## ⚙️ Method / Approach  
JUN E employs an agent-based modeling approach where individuals are represented as agents interacting within a simulated population. These agents have attributes such as age, location, and health status, which influence their behavior and susceptibility to infection. The model incorporates real-world data sources like those from the UK's Office forNational Statistics ( ONS) to enhance realism. It supports parallel computing via MPI (Message Passing Interface) to handle large-scale simulations efficiently.  

Key features include:  
- Integration of demographic and mobility data  
- Support for multiple infectious disease scenarios  
- Customizable parameters for interventions (e.g., lockdowns, vaccination campaigns)  
  

## 👨‍💻 How toUse  
### Installation Instructions  
#### Using pip  
Install the latest version:  
```bash
pip install June
```  
Download the data:  
```
./get_j une_data.sh  
```  

#### Manual Installation  
Clone the repository:  
 ```
git clone https:// github. com/ ID AS-Dur ham/ J UNE  
cd JUNE  
pip install --editable .  
```  
Run the data download script:  
 ```bash
 ./scripts/get_ june_data. sh  
``` 

#### Conda Installation (for M1 Macs)  
``` bash
conda create - n june_ env python= 3.  12  - y  
conda activate j une_ env  
conda install - y numba  
conda insta ll - y - c anaconda h d f5  
python3 - m pip install  - r JUNE- private/requirements. txt  
python 3 -  m pip instal l - r june_r uns/requirements.tx t  
pushd J U NE- private  
python - m pi p install - e .  
popd  
push d june_run s  
python- m pip i ns tall - e.  
pop d  
```  
  
### Notes  
Ensure OpenMPI is installed before running the simulation. On macOS, consider using Homebrew or pip for installing `mpi4 py`.  

## ✔️ Citation  
Cite the paper as:  
@ article{doi :10 .104 2\/bioc0 15  2 11 5 6 ,  
author = { Ayle tt-B ullo ck, Joseph and Cuest a-L azaro, Car olin a and Quer a-Bofa rull, Ar nau and Ic aza-L izao la, Mi gue l and Sedg ewi ck, Ai dan and Tru ong, He nry and Cu rr an, Ao ife and El liot t, Edw ard and Ca u lfie ld, T ristan and F ong , Ke vin and V er non, Ian and Wil liams, Ju lia n and B ow er, Ri chard and K ra uss, Fr ank },  
title = { June: open- source individua l-bas ed epide miol og y simula tion},  
journal = { Royal Society Open Scienc e},  
volume = { 8},  
number = {4},  
pages = {040  56},  
year = {   2   02  1},  
doi = { http ://dx.doi.org/1 4  9 8 / rsos.   1   9   5   6  6},   
URL = { https :// royalsociety publishing.org/ doi/ abs /10 /1 9 /rs os. 96 6}  
}  

For more details, visit the [paper plot repository]( https:// git hub.com/IDA S-Durh am/ june_pap er_plot s).