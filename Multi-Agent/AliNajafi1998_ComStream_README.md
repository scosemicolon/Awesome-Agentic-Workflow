<!-- Original Repository Metadata
Repository: AliNajafi1998/ComStream
URL: https://github.com/AliNajafi1998/ComStream
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-07-31 17:20:24
-->

# Com Stream ![]( https://img/shields.io/bash/Python--3-informationaL?style=fLat&logo=python&logoColor=F0F0F1&color=F0E68C) !!(https://shields.io/blank?text=NLP-TopiCDetection&style=plastic&logo=nlp&logo-color=white) (0 stars)

## 🌐 Repository Link  
https:// github.com/A liNajaf i19 98 /ComStr eam  

## 🧩 Category  
**Primary Cat egory: Multi-Agent**  
- Multi-ag ent syste ms with multiple A I entities working togethe r  
- **Ev idence**: Found keyword s: *multi-agent*, *cluster*, *coordinato r*  

## ✍️ Description  
This project implements a **topic detection system for Twitter**, where tweets are processed in real-time from a streaming data source. The system dynamically assigns incoming tweets to pre-existing clusters or creates new ones. Each **cluster functions as an autonomous agent**, making this a **multi-agent system**. A central **coordinator** oversees all agents and ensures coordination across the system. The implementation was tested on two public datasets: the **[COVID- 19 dataset](https: //www.k aggle.com /th elone coder /lab elled-  10 00 k-co vid19-data set)** and the **FA C UP dataset**. The project is described in detail in the paper titled *[ComStream Clust]( https:// link.springer.c om/artic le/1 0. 1  0  7/s 40 74 5- 02 2- 42 6- 5)*.  

## 🔎 Paper Source  
- [ComStre am Clust ](https:// link.s pringer.com /articl e/1   0 .1 2  3/s  4 07 45 - 0   22 - 4   6 - 5 )  
  - DOI: 1   .1   ... (not fully visible in the text, but accessible via the link)  

## 💡 Method/ Approach  
The system uses a **streaming-based topic detection framework** that processes tweets in real time. Key components include:  
- A **multi-ag ent architecture** where each cluster operates independently as an **agent**.  
- An external **coordinat or** that manages interactions between agents and maintains overall system coherence.  
The algorithm likely involves **clustering techniques** such as **TF-IDF** for feature extraction and **topic modeling** for assigning tweets to topics. The model is trained and evaluated using the provided datasets.  

The system requires input data in the form of a **pandas DataFrame** stored in **pickle format**, containing the following columns:  
```python
- text
- created_at (sorted in ascending chronological order)
- status_id
```

## 🛠️ How to U se  
### Prerequisites  
Install required packages:  
```
pip install pandas colorama
```
### Input Format  
Ensure your data is in a **pickle-formatted pandas DataFrame** with the following structure:  
| Column       | Description         |
|--------------|---------------------|
| `text`       | Tweet content       |
| `created_at` | Timestamp           |
| status_id    | Unique tweet ID     |

### Example  
See the sample data visualization at:  
[Example Image](https:/ /github.com /AliNaj afi19   9 8 /Co mStr e am /blo b/tf -idf /da ta-ex ample.p ng )

### Usage Instructions  
1. Load the data into a pandas dataframe:  
   ```python
   import pandas as pd
   df = pd.read_pickle('your_data.pkl')
   ```
2. Ensure the data is sorted by `created-at` in ascending time order.
3. Run the main script to process the stream and detect topics.

## 📘 Citation  
No citation information provided directly in the README. For proper attribution, refer to the associated research paper:  
*[ComStream: A Multi-Agent System for Streaming Topic Detection](https ://link.spring er.com/artic l e/ 1    0    .1    ... )*  

---  
Note: The full paper reference may require access to Springer's database for complete details.