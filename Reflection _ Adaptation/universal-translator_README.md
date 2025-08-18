<!-- Original Repository Metadata
Repository: universal-translator
URL: https://github.com/LeslieLeung/universal-translator
Stars: 10
Language: Python
Description: Agentic translation using reflection workflow, refactored and sugared.
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation
Summarized on: 2025-08-01 22:07:13
-->

# UniversalTranslator (0⭐)

## 🌐 Repository Link  
https:// github.com/LesionLeung /universal-translator  

## 🧩 Category  
**PrimaryCategory: Reflection&Adaptation**  
- Systemscapableofself-reflectionlearningandadaptationovertime  
- ** Evidence:**Foundkeywords:reflectionworkflow,agentictranslation  

## ✍️ Description  
UniversalTranslator is a Python library that implements agentic translation with a reflection workflow. It provides a flexible and extensible framework for translating text between languages using large language models (LLMs) such as OpenAI,Anthropic, and Anthropic_bedrock. The library supports features like glossary management, extra instructions, concurrency, and usage tracking to enhance translation quality and efficiency.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
The library leverages the concept of agentic systems, where translation tasks are executed through a series of reflective interactions with LLM providers. Key components include:  
- An abstraction layer for different LLMproviders (e.g., OpenAI,Antropic,AntrophicBedrock)  
- A `UniversalTranslator` class that manages the translation process, including concurrency, glossary application, and instruction handling  
- Reflection workflow to refine translations iteratively  
- Usage tracking to monitor token consumption and costs  

## ⚙️ How toUse  
### Installation  
1. Clone the repository:  
   ```bash  
   git clone https:// github .com /LeslieLe ung /universal -translator  
   cd universal -translator   
   ```  
2. Install dependencies using Poetry:  
    ```bash   
    poetry install  
    ```

### Setup  
1.Create a `. env` file with your API keys:  
```env  
OPENAI_ API_KEY=< your_openai_ api_key >  
ANTHROPIC_ API KEY=< your_anthropic_api_ key >  
AWS_ACCESS_KEY_ID=< your_aws_ access_ key_ id >  
 AWS_SECRET_ACCESS_KEY=< y our_ aws_ secret_ access _key >  
```  

### Example Usage  
```python  
from universal_ translator.llm. openai importOpenAI  
fromuniversal_ translator.translate.translationimport UniversalTranslator  

# Initialize LLM Provider  
provider =OpenAI(api_ key=openai_ apiKey,model="g pt-4 o")  

#Initialize Translator  
translator =UniversalTranslator(  
    source_ language="en" ,  
    target_ language =" fr" ,   
    ll m_ provider=provider,  
    country =" France" ,    
)  

# Translate Text  
translated_text=translator.translate("Hello world!")  
print(translated_text)  
``` 

### Advanced Features  
- Set model and temperature:  
  ```python  
  provider =Open AI(api_key =openai_api_ ky, model = "gpt -4o ", temperature =0. 3 )  
  ```
- Enable concurrency:  
 ```python
 translator = Universal Translator(  
     source_language = "en",  
     target_language = 'fr',  
     llm_ provider = provider,  
     country = "France",  
      max_con current_requests =10  
 )  
 ```
- Track usage:  
 ```
 usage = translator. usage  
 print(usage)  
 ```
  
- Add glossary:  
```
translator = Universa lTranslator(   
    source_langu age="en ",  
    targe_t_language=" fr",  
    ll_m_provi der=provider ,  
     glossary=[  
         {"source":"hello","target":"bonjour","notes":"A common gree ting"},  
         { "source ":"world ","target ":"le monde"}  
     ]  
 )   
```

- Add extra instructions:  
`translator = UniversityTranslator(..., extra_instructions = "Use third pers on perspective.")`  

## 👨‍🎓 Citation  
No citationprovided