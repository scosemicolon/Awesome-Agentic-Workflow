<!-- Original Repository Metadata
Repository: eywa
URL: https://github.com/farizrahman4u/eywa
Stars: 27
Language: Python
Description: Open source framework for building conversational agents [WIP]
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation
Summarized on: 2025-08-01 11:49:40
-->

# Ey wa - Framework For ConversationalAgents (0⭐)

## 🌐 Repository Link  
https:// github.com/f arizrah man4u /eywa  

## 🧩 Category  
**PrimaryCategory: Natural Language Processing (NLP)**  
- **SecondaryCategories**: Machine Learning, Chatbot Development, Text Classification, Information Extraction  

## ✍️ Description  
Eywa provides a lightweight framework for developing and deploying **conversational agents** (chatbots) using traditional NLP techniques rather than deep learning models. It emphasizes **interpretability**, **debuggability**, and **efficiency** through the use of **word embeddings combined with heuristic-based methods**. The framework includes tools for intent classification, entity extraction, and pattern matching, making it suitable for applications requiring quick deployment and minimal computational resources.

## 📘 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

## 🔍 Method/ Approach  
Ey wa employs a combination of **traditional NLP approaches** such as:

- **Intent Classification**: Utilizes a simple classifier that leverages word embeddings and heuristic rules to classify text into predefined intents.
- **Entity Extraction**: Extracts specific entities (e.g., locations, dates) from text using rule-based patterns and mapping between input sentences and labeled outputs.
- Pattern Matching: Employs regex-like syntax to define patterns and match new inputs against these templates, enabling flexible and interpretable rule creation.

The framework avoids complex deep learning architectures, prioritizing **simplicity**, **speed**, and ease of debugging over high accuracy or scalability.

## 💡 How toUse  
### Installation  
Install via pip:  
```bash
pip install eyea
```

Or install from source:  
```
 git clone https: //github.com /farizrahma n4u/e ywa .git  
 cd eywa  
 python setup.py instal l
```
  
### Usage Examples  
#### Intent Classifier  
```python  
from ey wa.nlu im port Classifier  

x_hot el = [' book a hotel ', ' need a nice plac e to stay ', ' any motels nea r by ']  
x_weath er = [' what is the weath er like ', ' is it hot outsid e ']  

clf = Classifi er()  
clf.fit (x_hot e l, 'hot el ')  
clf.f it (x_w eather, 'weath er ')  

print(cl f.predict (' will it rain toda y '))  # Output: 'weather'  
print(cl fl.predict (' find a place t o stay ')) # Output:'hotel'
```  

#### Entity Extractor  
```pyth on  
from e ywa.n lu import EntityExtrac tor  

x = [ 'what i s the weather i n toky o', 'wh at is the w eather', 'w hat is the whe ther like in ko chi']  
y = [ {'intent ': 'weather ', 'place ': 'tok yo'}, {'inten t': 'weat her ', 'pl ace ': 'her e'}, {'in tent': 'w eather ', 'pla ce ': 'ko chi'} ]  

ex = Entit yExtr actor ()  
ex.fit ( x, y )  

x_test ='what is th e weather in lon don like'  
pr int(ex.predict (x_test ))  
```  

### Pattern Matching  
``` pyth on
from e ya.nlu imp ort Pattern  

p = Patter n('[fruit : apple , banana ] is my favou rite fruit ')  # creates variabl e [fruit ] with sam ple val ues {apple , banana }  

p(' i like grapes ')  #
{'fruit ' : 'gra pes '}
```

## 🖋️ Citation  
No citation information was provided in the repository.