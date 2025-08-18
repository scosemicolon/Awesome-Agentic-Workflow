<!-- Original Repository Metadata
Repository: offline-marl-framework-offpymarl
URL: https://github.com/zzq-bot/offline-marl-framework-offpymarl
Stars: 29
Language: Python
Description: Benchmarked implementations of Offline Multi-Agent RL Algorithms based on PyMARL codebase.
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 11:05:21
-->

# OfflineMARL framework – OffPyMarl (0⭐)

## 🌐 Repository Link  
https:// github.com/ zzq -bot /offline-mar l-framework -offpymar l

## ✅ Category  
**PrimaryCategory: Multi-Agent ReinforcementLearning (MARL)**  
- Frameworks that enable learning in environments with multiple interacting agents  
- Includes both centralized and decentralized training approaches  

## 📘 Description  
This repository provides **unofficial and benchmark-tested PyToric implementations** of several **Offline Multi-Agent RL algorithms**, such as BC, VDN/QMISH+CQL, ITD3, MAICQ, OMAR, CFCQL, and OMIGA. The framework supports both standard and multi-task variants of these algorithms, aiming to address challenges like population invariant issues in offline settings. It includes tools for data collection, dataset management, and offline training, along with integration capabilities for external datasets like OG-Marl. The project is still under active development and benchmarking.

## 🧾 Paper Source  
- [**BC**](https:/ /arxiv .org /abs /18 05 .01 95 4)  
- **VDN / QM IX + CQL**: [Paper](https ://arxiv. org /abs/ 2 00 6 .04 77 9)  
  - Three types of conservatism terms: "individual", "global simplified" (recommended)  
    - [**ITD 3 / MATD  3 + BC**]( https://arx iv.org /abs  /21 06 . 0  68 60 )  
    -
    - **MAIC Q**: [Pape r](https: //arxiv.o rg /abs   /2 10 5 .  03 40 0 )   
    -  
    **OMAR**: [Pa per](https:///arxiv.or g/abs /22  11 .11  218 )  
      - Centralized Crit ic  
    -

    **CFC QL**: [ Paper](https //arxi v.org /ab s/2 30 9 .12 69 6 )  
     - 

    **O MIG A**: [ Pa per]( https: //a rx iv .or g /ab  s /23 07 .1 26 2 )  

## 🔍 Method / Approach  
The framework implements **Offline MARL** algorithms, which train agents using pre-collected experience rather than real-time interaction. Key features include:

- **Algorithm Support**: Implements a variety of offline MARL methods, including BC, CQL-based approaches, and policy optimization techniques like ITD  and MAT D3.
- **Data Collection**: Provides scripts for collecting offline data from environments like SC2 and SMAC.
- Modular Design: Supports both standard MARL and multi-tas k variants to handle population invariant problems.
- Integration Capabilities: Allows integration with external datasets via transformation scripts (e.g., OG-Mar l).
- Benchmarking: Ongoing benchmarking across various environments and tasks.

## 💡 How toUse  
### Installation  
```bash  
conda create  -n  offp ymarl  python= 3. 1  -y  
conda activate  offpy marl  
pip install  -r  requirements.txt  
bash install_ sc2.sh  # For StarCraft II  
bash  install_s mac.sh  
```

### Data Collection  
``` bash  
python src /main.py -- collect -- config=<alg > -- env -config=sc2 _collect -- map_name=< map_name > -- offline_data_qualit y=< quality > -- save_re play_buffer=< whether_to_save_r eplay >  
-- num_episodes_colle cted=< num_episodes_per_c ollection > -- stop_win rate=< stop_winrate > -- seed=< seed >  
```
- `quality`: Optional in [' random ', ' medium ', ' expert ', ' full ']  
- `save_re play_buff er`: Generates 'medium replay' or 'expert replay' data based on quality parameter.

### Offline Training  
``` shell  
python  src / main.py -- offline -- config < alg_name >  -- env_config=sc2_ offline -- map_n ame=< sc2_map > -- off line_data_quality < data_quality > -- se ed=< seed  > -- t_max= 4 0_00_ 0 -- test_interva l=2 50  -- log_interval= 25 0   -- runner_log_interval =25_0  - learner_log_interval_=25 _0  --- save_model_interval =10_ _00 _01  
``

### Dataset Usage  
- Small-scale datasets (<4k ep isodes) available at [GoogleDrive](https s:// drive .google.com /drive /folders /1 FzSe tZ J89 V q99 o8 LQH Xi Ix U9_t S70 la E ? us p= sharing )
- Integration with OG-MAr l datasets via `src / transform_data.ip yn b`

## 🎓 Citation  
If youuse OffPy MARL in your work:

``` tex  
@misc {Off PyMARL,  
author = { Ziqian  Zhang },  
title = { OffPyM AR L: Benchm arked Implemen tations of Of fline Reinforcem ent Learning Algor ithms },  
year = { 23 },  
publisher = { Git Hub },  
journal = { GitHub reposit ory },  
howpublished = { \url { https: / /githu b.com /zzq - bot /offline -marl -framew ork -offpy mar l } },  
}  
```