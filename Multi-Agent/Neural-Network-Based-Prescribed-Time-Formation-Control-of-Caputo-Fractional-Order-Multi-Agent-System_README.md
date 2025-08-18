<!-- Original Repository Metadata
Repository: Neural-Network-Based-Prescribed-Time-Formation-Control-of-Caputo-Fractional-Order-Multi-Agent-System
URL: https://github.com/Ekeulseuji/Neural-Network-Based-Prescribed-Time-Formation-Control-of-Caputo-Fractional-Order-Multi-Agent-System
Stars: 5
Language: Jupyter Notebook
Description: Neural Network-Based Prescribed-Time Formation Control of Caputo Fractional Order Multi-Agent Systems
Primary Category: Multi-Agent
All Categories: Multi-Agent, Hybrid, Reflection & Adaptation
Summarized on: 2025-08-02 04:04:51
-->

# Neural Network-Based-Preserved-Time Formation-Control of Caputio-Fraction Order Multi-Agents System (0⭐)

## 🖥️ Repository Link  
https:// github.com/E keulseu ji/Neur al-Network-B ased-Prescri bed-Tim e-Form ation-Con trol-of-C aputo-Fracti onal-Ord er-Multi -Agent-System  

## 🧩 Category  
**Primary Cat egory: Multi -Agent**  
- Multi-ag ent syst ems wit h mul tiple AI en titie s wor king tog ether  
- **Evi dence**: Found keyword s: multi -agent  
- Additional relev ant cat egories: Hybr id, Refl ection & Ad aptat ion  

## ✍️ Description  
This repo presents a neural network-based approach for prescribed-time formation control of Cap ut o fracti ona l-or der mu lt i-age nt sys tems. It integrates neural networks with gradient descen t optimizatio n to lear n posit ive defi nite mat rices $M _1$ an d $M_{2}$ to ensure stabi lity. The pro ject includes visua lizations of ag ents' ini tial and final states, numerical simulations, and 3D/2D plots showing formation control dynamics. Key components include Lyap unov func tion computati on, aux iliary funct ions, and stabi lit y analys is.  

## 💡 Paper Source  
No paper sour ce men tion ed  

## 🔧 Method / Approach  
The method combines neural networks and gradient descent to learn matrices $M1$ & $M2$ ensuring stability via the inequality:  
$$
_{t_ 0}^{C} D_t^{q} (\phi _{σ(t)}^{-k_ 3}( t) H( t )) ≤ -φ (\phi_{σ(t )}^{-k _3 }(t ) H(t ))
$$  
for all time $t ∈ [t _0, t_p )$. The Lyapu nov fun ction $H (t ) = \overline{X }^T \, M_ 1 \,\overline {X }$ and aux ili ary fun ctio n $W (t) =\overline X^T\, M _2\,\over line X$ are computed using matrix multiplication during forward propagation and updated via gradient descent during backward propagation. The loss function incorporates terms related to Lyapuno v and stability constraints.  

Key parameters:  
- Learning rate $ lr = 0 .00 5 $  
- Loss function $ \mathscr{L } $ involves max functions and eigenvalue checks for $M 1$ &$M 2$.  

## ⚙️ How to U se  
**Installation:**  
- Clone the repo: `git clone https:// github.co m/Ekeul seuj i/Neura l-Network -Based -Prescr ibed-T ime-For mation -Cont rol-of -Caput o-Fractal -Order -Multi -Agent -System`  
- Ensure Python environment is set up with necessary libraries (e.g., NumPy, Matplotlib).  

**Usage Steps:**  
1. Run the main script to initialize the neural network and training process.  
2. Visualize the results using provided image assets (initial/final states, 1D/3D plots).  
3. Adjust hyperparameters like learning rate or loss function weights as needed.  

**Example Command:**  
```bash
python train.py --lr 0 000.5 --epochs 100
```

## 📘 Citation  
No citation provid ed  

---  
*Note: This summary is based on the provided README and assumes standard ML/RL practices for implementation.*