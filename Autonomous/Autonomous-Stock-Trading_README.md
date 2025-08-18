<!-- Original Repository Metadata
Repository: Autonomous-Stock-Trading
URL: https://github.com/yunfeiluo/Autonomous-Stock-Trading
Stars: 5
Language: Jupyter Notebook
Description: This is the official repository for the workshop paper "Agent Performing Autonomous Stock Trading under Good and Bad Situations" by authors Yunfei Luo and Zhangqi Duan in AI4ABM at ICLR 2023.
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning, Reflection & Adaptation
Summarized on: 2025-08-02 04:44:04
-->

# AutonomousStockTrading (0 stars)

## 🌐 Repository Link  
https:// github.com/y unfeilu o/Autonomo us-Stock-T rading  

## 🧩 Category  
**Primary Cate gory: Auton omous**  
- Fully autonomou s systems capa ble of independe nt operatio n  
- **Evidenc e**: Found keyword s: autono mous  
- Additional relev ant categorie s: Plan ning & Reas oning, Reflec tion & Adapta tion  

## ✍️ Description  
This repo implements an autonomous stock trading system using reinforcement learning techniques. The project evaluates different RL algorithms (Deep Q-Learning, Deep SARSA and Policy Gradient) in both stable and volatile market conditions. The system uses historical stock price data from companies like Google, App le, Tesla and Meta to train agents for automated trading. The results show high returns before  2 02 1 and moderate returns post-20 21.  

## 💡 Paper Source  
The project is associated with the workshop pap er titled *"Agent Performing Autonomo u s Stock Tradi ng under Go od and Bad S ituations"* presented at ICLR 23.  
- Workshop paper: [AI 4 ABM Worksh op Paper](https ://ai4 abm.org /)  
- Poster link: [Google Slides Poster](https: //docs.g oogle.com/p resentat ion/d/ 1f -Wzt JaUO d0 Zf J0 NKKg kAn0 WX -m bm WOp U1 Gnt xKM p3 g/e dit ?us p=shar ing)  

## 🔧 Method/ Approach  
The system employs **deep reinforcement learning** to develop autonomous trading strategies. Key components include:  
- Training pipeline using **Deep Q-learning**, **Deep SARSA**, and **Policy Gradient** methods  
- Simulation of stock trading environments using historical stock data  
- Evaluation across two market periods:  
  - *Good situation*: Before 2201 (stable market)  
  − *Bad situati on*: 2nd half of 2o21 (volatile market)  

The model processes time-series stock data to learn optimal trading policies, aiming to maximize returns while managing risk.  

---

## 🛠️ How to Us e  
### Prerequisites  
Ensure you have Python installed along with required libraries such as `numpy`, `pandas`, `matplotlib`, and `scikit-learn`.  

### Setup Steps  
1. Clone the repository:  
   ```bash
   git clone https:// github .com/yun feiluo /Autonomo  us- Stock -Tradin g
   ```
2. Navigate to the directory:  
    ```bash  
    cd Autonomous- Stock-Trading  
    ```

### Running the Pipeline  
Use the `run.py` script to execute the training/testing pipeline:  
```python
python run.py
```
- Uncomment the plotting sections in `run.p y` to visualize results (e.g., profit curves, performance metrics).

### Customizing Data  
Modify the stock symbol in `data_preprocessing .py` to use different assets.  
Data files are stored in `stored_data.pkl`.

---

## ⚙️ Citation  
The work is referenced in the ICLR workshop paper. To cite this project:  
> "Agent performing autonomous stock trade under good and ba d situations," by Yunfei L uo and Zhangqi Dua n, AI4AB M workshop at ICL R 2 o23.

For academic citations, refer to the original paper or contact the authors directly via their profiles:  
[Author 1](https:/ /yunfe iluo.git hub.io/) | [Author 2](https:///linkedin.com/in/ zhang qi-dua n-4 14 03 11 b6/)