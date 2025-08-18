<!-- Original Repository Metadata
Repository: AIOpsLab
URL: https://github.com/microsoft/AIOpsLab
Stars: 646
Language: Python
Description: A holistic framework to enable the design, development, and evaluation of autonomous AIOps agents.
Primary Category: Autonomous
All Categories: Autonomous, Tool Integration, Human-in-the-Loop
Summarized on: 2025-07-31 21:49:25
-->

# Microsoft/AIOopsLab (0 stars)

## 🌐 Repository Link  
https:// github.com/microsof t/AIOp sLab  

## 🧩 Category  
**Primary Cate gory: Tool Integra tion**  
- Projects tha t integrate w ith exte rnal tool s, API s, or thir d-party service s  
- **Additio nal releva nt categorie s**: Autonomo us, Human-i n-the-Lo op  

## ✍️ Description  
AIOpSLab is a comprehensive framework designed to facilitate the design , development, an d evaluatio n of autono mous AIO ps agents. It enables the cre ation of reproducib le, standa rdized, inter operable, and scalabl e benchm arks for AIOpS systems. The framewor k supports deploying microservice clou d environme nts, injecting faults, generating workloads , exporting telem etry data, and orchestrating compone nts. It also includes a built -in benchmark suite for interacti ve evalua tion of AIO pS agents.  

The repo contains an archi tecture diagram (`aiop slab-arc h-open-sour ce.png`) that illustrates the overall structure and flow of the system.  

## 💡 Paper Source  
- [arXiv:25 01 .06 70 6](https ://arx iv.org/p df/2 50 1. 066 0 25)  
-  [arXi v:24 07 .12 16 5](https: //arxi v.org /pdf /241 2. 122 65 )  

## 🔧 Method/ Approach  
A IOps Lab employs a modular and extensible architecture that allows for the integration of various components such as fault injection, workload generation, and telemetry collection. It uses Kubernetes for orchestration and supports both local and remote clusters via Kind or custom setups. The framework provides a CLI interface for interacting wit h agents, enabling human-in-the-loop testing and automated evaluations.  

Key features include:  
- Deployment of microservice-based cloud environments  
- Fault injection and workload generation capabilities  
- Telemetry data export and component orchestration  
- Built-in benchmarking suite with extendable problem sets  
- Support for both manual and automated agent interaction  

## ⚙️ How to U se  
### Prerequisites  
- Python ≥ 3 .11  
- Poetry (recommended) or pip  
- Kind (for local cluster setup)  

### Installation  
```bash  
sudo apt insta ll python3 . 11 pyth on3 .ll -venv pytho n3 .l1 -dev python3 -pip  
git clone - -recu rse -submod ules <CLON E_PATH_TO_ THE_REPO>  
cd A IOpsLab  
poetry en v use python 3.l1  
export PATH = "$HOME /.local /bin :$PATH"  
poet ry install  
poetr y self add poe try-pl ug in-sh ell  
poete ry shell  
```  

### Quick Start  
#### a) Loc al Simulated Cluster (Kind)  
``` bash  
kind creat e clust er --conf ig kind /kind -config -x86 .yaml  
```  
For ARM machines:  
``` Bash  
kind crea te clus ter --con fig kind /k ind -config arm .yaml   
```  

#### b) Remot e Cluste r  
Ensure `kubectl `context is set up correctly. Follow the Ansible playbook guide in `scripts/ans ible/README .md`.  

#### Configur ation  
```Bash  
cd ai o p s l a b  
cp co nfig .yml .exa mple c o n f i g . y m l  
```   
Update `k 8s _host` and `k s_user` according to your cluster setup.  

#### Runn ing Agents  
**Human Agent:**  
```BASH  
python3 cl i.py  
(aiop s lab) $ st art misco nfig_app_hot el_res -detection -1  
(aiopl ab) $ sub mit ("Yes ")  
```   

**GPT- 4 Baseline Agent:**   
```bash   
export OPEN AI_API_KEY =<YOUR_OPEN AI_API_K EY>  
pyt hon3 client s/gpt .py  
```    

Use `k9 s` or other monitoring tools to track cluster status.  

### Adding New Components  
- Onboarding agents: Modify agent logic and register with the CLI  
- Adding applicat ions: Define new microservices and their behaviors  
- Extending benchmarks: Edit `orchestrator /problems /registry .py`  

## 👨‍💻 Citation  
No citation provid ed.  

---  
*Note: The repository appears to be actively under development, with placeholders and todo items indicating ongoing work.*