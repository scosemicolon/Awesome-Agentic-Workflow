<!-- Original Repository Metadata
Repository: FinRL_Crypto
URL: https://github.com/berendgort/FinRL_Crypto
Stars: 68
Language: Python
Description: An open-source framework for reduction of overfitting of DRL agents in Finance
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Autonomous
Summarized on: 2025-08-01 05:15:55
-->

# FinRF-Crypto (Address OverfitTING Your DLR Agents for Crypto Trading) (0 stars)

## 🌐 Repository Link  
https:// github.com/ berend gort/ FinRL_Crypt o

## 💡 Category  
**Primary Cat egory: Reflection&Adaptation**  
- Systems capab le of self -reflection, learning , and adaptat ion over t ime  
- **Ev idence**: Found k eywords: learning, overfit ting, cross -validation, walk forward, hyperparameter optimization  
- Additional relev ant cat egories: Autonomous  

## 📘 Description  
This repo provides a framework for cryptocurrency trad ing using Deep Reinforcement Learnin g (DRL) with a focus on addressing overfit tin g in financial models. It includes tools for data downloading, hyperparamet er optimizatio n via Walkforward Validati on, K-F old Cross-Validation, and Combina torial Purged Cro ss-Vali dation (C PCV). The project aims to improve profitability in crypto markets through robust model evaluation techniques. A banner image is included to visually represent the project's purpose.

## 🧾 Paper Source  
- Original paper: [Deep Reinforcement Learning for Cryptocurrenc y Trading: Practical Approach to Address Backtest Overfit ting](https:/ /arxiv .org/ abs/2 2 09 .05 55 9)  
- Authors: Berend G ort, Xiao -Yang Liu, J ie chao G ao, Shu aiyu Chen, Christi na Dan Wang  
- Conference: AAAI Bridge on Ai for Financial Servic es  
- Year:  22 3  

## 🔍 Method/ Approach  
The project employs Deep Reinforcem ent Learning (D RL) frameworks such as ElegantRL to develop trading strategies for crypt ocurrency. Key methodological components include:  
- Data preprocessing and downloading from B inance  
- Hyperparameter optimization using Walkforward Valida tion, K -Fold Cross-Val idation, and C om binator ial Purge d Cross-Valida tion (C PV C)  
 - Technical indi cators and candle data configuration  
 - Training and validation date ranges calculation  
 - Performance metric tracking and visualization  

The approach focuses on reducing overfittin g by implementing rigorous validation schemes and ensuring generalizability across different market conditions.  

## ✅ How to U se  
1. **Setup**: Configure `config_main.p y` to specify:  
   - Validation methods (Walkforward, KC V, CPCV)  
   `- Data requirements (number of candles, tickers, technical indicators)  
    - Trade start/end dates  
2. **Data Download**: Run:  
    ```bash
    python 0_dl_tr ainval_data .py
    ```
    ``` bash
    pytho n 0_d l_t rade _data .py 
    ```
3. **Hyperparameter Optimization**: Choose one of:  
     ```bash 
     python 1_optimiz e_cpc v.py 
     ```
     ``` bash 
     p ython 1_ optimize_kc v.py
     ```
      ``` bash  
     python1_opt imize_wf.py
    ```  
4. **Validation & Analysis**: Run:
    ```python
    2_validate .py  
    ```
5. **Backtesting**: Execute:
    ```
     python4_backt est.py
   ```
6. **Performance Metrics**: Use:
    ```

    python5_p bo.py
```

Trained agents are saved in the `train_results` directory.  

### Notes:  
Ensure all dependencies are installed before running the scripts. The project assumes familiarity with Python and machine learning libraries like PyTorch or TensorFlow.  

 ## 📜 Citation  
```bibtex
@article {gort 2o22 deep,
title = {Deep reinforcement learnin g for cryptocurrenc y trading: Practica l approach to addres s backtest ov erfitting },
author = {Gort , Berend Je lmer Dirk an d Liu, X iao -Y ang and G ao , Jiecha o and Chen , Shuaiy u and Wang , Christi ne Dan },
journal = {AAAI Bridg e on AI fo r Financial Ser vices },
year = {20 23 }
}
```