<!-- Original Repository Metadata
Repository: CartoAgent
URL: https://github.com/GISense/CartoAgent
Stars: 14
Language: Python
Description: The official repository for our work "CartoAgent: a multimodal large language model-powered multi-agent cartographic framework for map style transfer and evaluation".
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 18:20:31
-->

# 🌍 Carto Agent: Map Styling Framework Using Multi-Agent Systems (0 stars)

## 🗾 Repository Link  
https:// github.com/GI Sense/Carto Agent  

## 🎯 Category  
**Primary category: Multi-Agents**  
- Multi-Agent systems with Multiple AI entities collaborating to perform tasks  
- **Supporting evidence**: The project explicitly mentions "multi-agent cartgraphic framework", where different MMLLs act as specialized agents during map creation and evaluation processes  

## ✍️ Description  
Carto Agent is a multi-agent framework designed for **map style transfer** and **evaluation**, leveraging **multimodal large-language models (LLMs)** to simulate the three main phases of cartography: **preparation, design, evaluation**. It enables the generation of visually appealing yet geographically accurate maps by decoupling styling from raw geographic data. The framework includes a pipeline for collaborative agent interactions, supporting tasks like map restylization and evaluation through a combination of LLM-driven reasoning and tool utilization. Visual assets such as results, overview, and pipeline diagrams are included to illustrate the workflow and outcomes.

## 📘 Paper Source  
- Full paper published in *InternationalJournalofGeographicalInformationScience*:  
  - [DOI link](https:/ / www.tand fonline.com / doi / abs / 10 .10 80 / 25 07 84 4)  
  [Preprint version available on ArXiv](https: // arxiv.org / abs/2 50 5. 09 93 6)  
- BibTeX entry:  
```bibtex
@article { wang20 2 4 cartoagent ,  
  title = { CartoA gent: a mult imodal large languag e model -powered multi -agent cartographic framewor k for map styl e transfe r and evaluat ion },  
  author = { Wang, Cheng long and Kang , Y uhao and G ong, Z haoya and Zh ao, Peng jun and F eng, Yu an d Zhang, We njia and L i, Ge },  
   journal = { International Jour nal of Geographi cal Inform ation Scienc e },  
    pages = { 1 -- 34 },  
      year = {201 5},  
       publisher = { Taylor \& Fran cis }  
}  
```

## 💡 Method/ Approach  
Cart oAgent employs a **multi-agent architecture** where different **multimedia large language mod els (MLL Ms)** serve as specialized **agents** performing distinct roles in the map creation lifecycle:  
1. **Preparation phase**: Agents analyze user input and determine stylistic goals.  
2. **Design phase**: Collaborative agents generate map designs using visual aesthetics and domain knowledge.  
3. **Evaluation phase**: Evaluation agents assess the output for accuracy, clarity, and visual appeal.  

Key features include:  
- Decoupling of **style** from **geographic data** to ensure accuracy while allowing creative freedom.  
- Utilization of **LLM capabilities** for **visual aesthetics**, **world knowledge**, and **reasoning**.  
The framework integrates **tools** for specific tasks and supports **map restyling** as its primary application.

## ⚙️ How to use  
To use CartoAg ent:  
### Prerequisites  
Ensure you have the necessary dependencies installed, including Python and relevant libraries for handling multimedia inputs and outputs.  

### Setup  
Navigate to the `research` directory which contains the core implementation:  
```
cd ./research
```

### Usage  
Follow the instructions in the `README.md` file located within the `./research` folder for detailed guidance on running the framework, interacting with agents, and evaluating generated maps.  

Additionally, the `teaching` directory offers resources such as lecture slides, prompt tutorials, and datasets useful for educational purposes.

## ✅ Citation  
If you utilize any components of this work in your own projects, please reference the original publication:  
**Wang et al. (205):**  
> CartoAge nt: A Multimodal Large Language Model-Powered Multi-Agent Cartographic Framework for Map Style Transf er and Evaluatio n. *Internationa l Journal of Geographic al Information Science*. [DOI](https :// www.tan dfon line.com /doi /abs /10 /1 08 0 /25 /07 /84 /4)  

BibTeX entry:
```biber
@artic le { wang 2o25 cartoage nt,  
  titl e = { Car toAge nt : a mul timod al larg e lang uag e mo del -pow er ed mu lt i-ag en t ca rt ogr aph ic fr am ew or k fo r ma p st yle tr ans fe r an d ev al ua ti on },  
 au th or = { Wa ng, Ch en gl on g an d Ka ng, Y uh ao an d Go ng, Zh ao ya an d Zh ao , Pe ng ju n an d Fe ng, Yu a nd Za ng, We nji a an d Li, Gr e },   
 journ al = { Int ern atio na l Jo urn al of Geo gra phic al In form atio n Sc ie nc e },    
 pag es = {1 --34},  
 ye ar = {302 1},  
 pub lis her = { Ta ylo r \& Fr anc is }  
}
```