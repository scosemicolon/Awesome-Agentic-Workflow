<!-- Original Repository Metadata
Repository: MAKGED
URL: https://github.com/ElevenLiy/MAKGED
Stars: 29
Language: Python
Description: MAKGED is the first multi-agent framework for collaborative error detection in knowledge graphs.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Hybrid, Autonomous
Summarized on: 2025-08-01 11:02:10
-->

# MA KGED: Mult-Agent Framework For Knowledge Graph ErrOr Detection (1 ⭐)  

## �ink Repository Link  
https:// github.com /ElevenL iy/MA KGED  

## 🟩 Category  
**Primary Cate gory: Multi-Ag ent**  
- Multi-ag ent systems with m ultiple AI entities w orking together  
- **Evi dence**: Found k eywords: multi-ag ent, ag ent discuss ion, ag ents  
- Additional relev ant cate gories: Hyb rid, Autonomo us  

## ✍️ Description  
MAKG ED is a multi-ag en t framewor k designed for collabor ative error dete ction in know ledge graphs. It addresses two main challe nges in KG qualit y manag ement: multi-perspect ive analy sis and transpar ent decision-making. The framew ork employs four speci alized ag ents, hybrid embedd ing generat ors, and LLM-powered collab oration protoco ls to detect errors in knowl edge graphs. The repo includes a Mermaid diagram illustrating the framewo rk architec ture and benchmark results against standard datasets like FB1 5K and WN1 8RR.  

## 💡 Paper Source  
- [arX iv Paper](https ://arxiv .org /abs /25 01 .15 79 1)  

 ## 🔬 Meth od/Appro ach  
MA KG ED utilizes a **multi-ag ent framew o rk** that combines **hybr id embeddings** and **LL M-powered collaboration** to detect er rors in knowled ge graphs. Key components include:  

1. ***Bidirectional S ubgraph Constructio n***:  
   - Creates head_forward/backward and tail_forward/backw ard subgraphs for multi-perspective analysis.  

2. ***Hybrid Embe ddings***: Combines **GCN-based structur al featur es** with **LLMs seman tic featur e s** using a concatenation layer.  

3. ***Multi-Ag en t Discuss ion Protoc ol***: Implements a three-phase process:  
    - **Phase 1**: Indep endent anal ysis by ag ents.  
    -- **Phase2**: Three-round discus sion between ag ents to reach consensus.  
   -- **Phas e3**: Summariz er voting to resolve ties.  

4. ***Agent Arch itecture***: Four specialized agents (Head/ Tail × Forward / Backward) work collaboratively to analyze and detect errors.  

The framew ord is validated on real-world data from China Mobile’s knowledge graphs.  

 ## 🚁 How to U se  
Unfortunately, no installatio n instruc tions, setup st eps, or usage examp les are provided in the README. Users would need to refer to additional documentation, such as the paper or supplementary materials, to implement the framework.  

For practical use, the following steps may be required:  
1. Clone the repository.  
2. Install dependencies (likely including PyTorch, Transformers, and Mermaid libraries).  
3. Run the model on the provided datasets (FB 15 K, WN19 RR).  
4. Follow the discussed protocols for multi-agent collaboration and error detection.  

However, due to lack of detailed implementation guides, further exploration into the codebase or associated resources is recommended.  

 ### 📜 Citation  
No citation informatio n or BibTeX entry was found in the repository or README. To cite this research, please refer to the provided arX iv link:  
[arX i v Paper](h ttps://arx iv.org/ abs/2 50 1. 1  57 91)