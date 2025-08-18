<!-- Original Repository Metadata
Repository: MDocAgent
URL: https://github.com/aiming-lab/MDocAgent
Stars: 192
Language: Python
Description: MDocAgent: A Multi-Modal Multi-Agent Framework for Document Understanding
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent
Summarized on: 2025-08-01 00:55:35
-->

# MDOCAGENT (0⭐)

## 🖼️ Repository Link  
https:// github.com/ aiming-labs/MD ocAgent  

## 🧩 Category  
**Primary category: Planning and Reasoning**  
- Systems that focus on planning and reasoning capabilities  
- **evidence**: Found keyword: "collaborative reasoning"  
- Additional relevant categories: Multi-Agent  

## ✍️ Description  
MDocAgen is a novel **multi-modal multi-agents framework** designed for **document question answering**. It combines **text and image processing** via five specialized agent modules: general, critic, text-based, image-based, and summary agents. This enables **cross-modal collaboration** to enhance understanding of complex documents. The framework has been tested on multiple benchmarks, achieving a **12% performance improvement** over existing solutions. The repository includes detailed instructions for setting up the environment, running retrievals, performing inference, and evaluating results. A diagram (`main_fig.jpg`) illustrates the overall architecture.

## 📘 Paper Source  
- Research paper reference:  
  @article{ han2015mdoca gent,  
    title={ MDocAgen: A Multimodal Multi-Agent Framewor for Document Understandin},  
    author={ Han, Siwe i and Xia , Peng and Zha ng, R uiyi and Su n, T ong and Li , Y un and Zhu , H ongtu and Yao , H uaxiu },  
    journal={ arX iv prepr int arX 25 03 .13 96 4},  
     year={ 2 02 5}  
  }  

## 🔧 Method/ Approach  
MD ocAgen employs a **multi-agent system** where each agent specializes in different aspects of document analysis:  
- General Agent: Overall coordination and task management  
- Critical Agent: Evaluates and refines outputs  
- Text Agent: Processes textual content  
- Image Agent: Handles visual components  
- Summarizing Agent: Produces concise summaries  

The system uses **retrieval mechanisms** (both text and images) to gather relevant information from documents. These retrieved items are then processed by the agents in a **collaboration pipeline**, leading to final answers. The model supports various datasets including MMLB, LDU, PTab, PText, and FETA.

## 💡 How to use  
### Installation Steps  
1. **Clone the repository**  
   ```bash  
   git clone https: //github.com /aim ing-lab /MD ocAg ent.git  
   cd MDocAg ent  
   ```

2 **Set up Conda Environment**  
```bash  
conda create --name mdoca gent python= 3. 1 2  
conda activate mdoca gent  
bash install .sh  
```

### Data Preparation  
1 **Create a data folder**  
    ``` bash  
    mkdir da ta  
    cd da ta   
    ```
2. **Download dataset** from [HuggingFace](https: //huggi ngface.co /datasets /L illianw ei /M docag ent-dataset ) and place in `data`.  
3. **Return to root**  
     ```bash   
     cd .. /  
     ```
4. **Extract data**  
      ```bash    
      python scri pts /extrac t.py --conf ig-nam e <dataset >  # choose from m mlb /ldu /ptab /ptext /f eta  
      ```

### Retrieval  
- For **text retrieval**:  
  ```yaml  
  defaults:  
    - retr ieval : text  
  ```
  ```bash 
  python scrip ts /ret rie ve.py --con fig-n ame <dataset >
  ```

  - For **image retrieval**: set `retrie val: image` in config and rerun the script.

### Inference  
``` bash  
python scrip t s /predic t.py - -conf ig-name <datase t> run -nam e =<run -na me>  
``>`
> Note: `<run -name>` must be unique.

### Evaluation  
1 Add OpenAI key in config/model/open ai.yaml  
2 Run evaluation:  
``` Bash  
python scripts /eval .py --config -name <dataset name> run-nam es=<run -nam es>  
``` 

## 🎓 Citation  
``` bibtex  
@article { han2  0 2   5m d o c ag en t,  
  title = { MDocAge nt: A Mul timo dal Mu lt i -Ag ent Fram ew ork fo r Doc umen t Und erst andi ng },  
  author = { Han, S i wei and X ia, Peng an d Z ha ng, Ru iy i and Su  n, To ng and Li y un and Zh u, Ho n g tu and Ya o, Hua xiu },   
  journ al = { arX i v pr epr in t arX v:  2    5  3 . 1   3  9  6  4 },  
   year = { 2       0   2        5 }  
}  
```