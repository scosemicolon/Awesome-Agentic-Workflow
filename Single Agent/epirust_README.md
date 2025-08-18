<!-- Original Repository Metadata
Repository: epirust
URL: https://github.com/thoughtworks/epirust
Stars: 103
Language: Rust
Description: An agent-based epidemiology simulation framework built in Rust
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 03:07:01
-->

# E皮Rust(0 ⭕)

## 🌐 Repository Link  
https:// github.com/thinkworks/ epir ust

## 💡 Category  
**Primary Cate gory: Single Ag ent**  
- Systems desig ned around a sing le autonomou s agen t or AI en tity

## ✍️ Description  
EpiRu st is an agent-based e pidemiolog y simulati on framewor k built in Ru st. It provides a cli tool for running simu lations and supports visua lizatio n of results via CSV files. The repo contains code for both the main engine and orchestrator for multi-regio n simulat ions. The web UI has been remov ed, but the core engine remains functional.

## 📘 Paper Source  
No paper sour ce men tioned

## 🔧 Method/ Approach  
Epirust uses an agent-base d model to simulate epidem ic spread. The system includes:
- **Engine**: Core component that runs simulations and generates data in CSV format.
- **Orchestrator**: Manages multiple engines for large-scale, multi-region simulati ons.
- Supports various setups including Docker, local Rust/C++ environments, and distributed systems like Kafka and MPI.
- Includes visualization tools using Python's Pandas and Matplotlib libraries.

## ✅ How to U se  
### Prerequisites
- Docker (for quick setup)
- Rust andCargo (version >=1. 40 .0 )
- CMake (>=3. 16 .4 )
- Python3 with pandas and matplotlib
- Additional Linux packages (on Debian): ca-certificates, curl, build-essentia l, etc.

### Quick Start with Docker
```bash  
docker build  -t  epirus t-engine  -f  ./engine-ap p/Dockerfil e .  
docker run  --rm  --name  ep irust-eng ine  epirst -engine  /bin/ sh  -c  './epirst -engin e -c conf ig/de fault.json  &&  ls  *.csv'  
docker cp  epirs t-engine :/home/nonr oot/app/<CS V_FILE> .  
python plot/pl ot.py  --data-p ath <PATH_T O_CSV_FI LE>
```

### Local Setup
``` bash  
RUST_LOG = info  cargo run  -b  engine-ap p -i  <engine-i d>  - c  path/t o/simul ation-co nf
``

### Multi-Region Simulations
Follow setup guides for Kafka or MPI (local/cloud), prepare a JSON config with per-engine settings and travel plans, then run the orchestrato r.

## ⚙️ Citation  
No citation provid ed