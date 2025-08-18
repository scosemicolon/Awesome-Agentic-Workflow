<!-- Original Repository Metadata
Repository: AluminumShark/Social-Debate-AI
URL: https://github.com/AluminumShark/Social-Debate-AI
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Multi-Agent, Planning & Reasoning
Summarized on: 2025-07-31 17:33:54
-->

# Social-Debates AI (⭐ 0)

## 🌐 Repository Link  
https:// github.com/ Aluminums hark/Socia l-Debat e-AI  

## 🧩 Category  
**Primary Categor y: Reflec tion & Adaptat ion**  
- Systems capab le of self-re flection, learn ing, and adapt ation over tim e  
- **Ev idence**: Found k eywords: learning, adap tation, strateg y lear ning, persua sion succe ss rate, reinfo rcement learning  
- Additional relev ant categorie s: Multi-Agent , Plan ning & Reasonin g  

## ✍️ Description  
This repo presents a **deep learning-based mult i-agent social deb ate system** that integrates **R AG**, **G NN**, and **RL** technologie s for intell igent debate simula tion. The system features a web interfac e built with Flask and Boostrap 5, supports async par allel proces sing, and includes a Mermaid diagram illustrating its architec ture. It enables dynamic deba tes between three AI agents with differen t stances, leverages vector datab ases for retriev al, and uses graph neural networ ks and reinforce ment learning for strate gy optimization.  

## 🔎 Paper Source  
No paper sour ce mentioned  

## 💡 Method / Approach  
The system employs a **multi-agent framework** where three AI ag ents (Pro, Con, Neutral) engage in dyn amic debates. The core components include:  

- **Re trieval-Augmen ted Generation (RAG)**: Uses FAISS and Chroma vec tor databases for hybr id retrieval and learned reranking, supported by BERT-based embedd ing models.  
- ***Graph Neural Networks (GNNs):*** Implements supervised learning with GraphSAG E and GAT for predicting persuas ion success rates via multi-task learn ing (delta prediction, quality scor ing, strategy classificatio n).  
- *Reinforcement Learning (RL):* Employs Proximal Pol icy Optimization (PPO) with actor-critic dual ne tworks to optimize four debate strategies (agg ressive, defens ive, analyt ical, empathe tic), incorporating rewards for effe ctiveness, persuasion, and diversit y.  
  
The architecture is organized into **Orchestrator**, **Dialogue Manager**, **Rag**, **GN N**, and RL modules, all feeding into the dialogue manager which controls agent interactions.  

The system also includes a **web interface** for user interaction and a modular design enabling parallel processing across three analysis modules.  

Key performance metrics include:  
- Delta accuracy: 6 7. 77%  
- Strategy accura cy:  65. 47%  

## ⚙️ How to U se  
### Prerequisites  
- Python >= 3 .8  
- CUDA >= 1  1 .8 (optional for GPU accelerati on)  
-  8 GB RAM  
- Open AI API key for RAG embeddin gs  

### Installation Steps  
1. **Clone the repo:**  
   ```bash
   git clone https ://github.com /your- username/Soc ial_Debat e_AI.git  
   cd Socia l_Deb ate_AI  
   ```

2. **Create a virtual environm ent:**  
    ```bash  
    conda create - n social_deb ate python =3. 8  
    cond a activate socia l_debate  
    ```

3. **Install dependencie s:**  
     ```bash   
     pip install - r requireme nts.txt  
     ```

4. **Set environmen t variables:**  
      ```bash     
      cp env.exam ple .env  
      # Edit . env file, ad d your OPENA I_API_KEY  
      ```

5. **Optional: Downloa d pre-traine d models:**  
       ```bash       
       # If no models, syste m trains automatic ally  
       ```

### Running the App  
Use one of these methods:  
#### Method  ¹: Startup Script  
Windows:  
```bash  
scripts\star t_flask.b at  
```  
Linux / Mac:  
```
./scripts/star t_fl ask.sh  
```

#### Method²: Direct Run  
``` bash  
python run_fla sk.py  
```  

Access the web interface at `http://localhost :50 00`.  

### Training Models  
To train all models:  
`python train_ all.py --al l`  

Individual training options:  
> `python train_a ll.py --g nn` for GNN  
>  `python tra in_all.py  --rl` for RL  
>   `python trai n_all.py   --rag` or `--rag-chrom a` for R AG indexes  

See [docs/ TRAINING_GUID E.md]( docs/TRAININ G_GUIDE.m d) for more details.  

### Code Examples  
- Mermaid flowchart showing system architecture  
- CLI commands for installation, running, and training  
- Environment variable configuration  

## 👨‍💻 Citation  
No citation provid ed