<!-- Original Repository Metadata
Repository: 00Julian00/Nova2
URL: https://github.com/00Julian00/Nova2
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-07-31 15:13:14
-->

# NO VA: Next Generation Open- Source Virtual Assistant  (0⭐)

## 🌐 Repository Link  
https:// github.com/ 0 0 Julian00 / Nova2  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- Additionalcategories: AIFrameworks, NLP, SpeechProcessing, MachineLearning  

## ✍️ Description  
NOVA is an open-source AI assistant framework designed to simplify the development of virtual assistants by integrating multiple technologies such as large language models (LLMs), text-to-speech (TTS), voice recognition (via Whisper), and longterm memory systems. It offers a modular and extensible architecture that abstracts complex functionalities while maintaining flexibility for advanced customization. The framework enables rapid prototyping and experimentation with different models and pipelines without requiring extensive code changes.

## 📘 Paper Source  
No paper sourcementioned  

## 🔍 Method/ Approach  
NOVAA utilizes a modular design where different components (e.g., inference engines, transcribers, memory systems) are decoupled and can be swapped or extended. Key features include:  
- **Inference Engines**: Support for LLM execution via wrappers (e,g., Llama CPP).  
- T TS Integration: Text-to-speak synthesis with playback capabilities.  
- Voice Recognition: Continuous transcription using OpenAI's Whisper model, along with speaker identification through voice embeddings.  
 - Retrieval-Augmented Generation (RAG): Enables long-term contextual memory storage and retrieval.  
The system is built with Python and leverages external libraries like `llama_cpp_python`, `whisper`, and `sqlite` for core functionality.  

## 💡 How toUse  
### Installation Steps  
1. Ensure you have an NVIDIA GPU with CUDA and cuDNN 9.x installed.  
2. Install Python 3 .11.x.  
3. Clone repository:  
   ```bash  
   git clone https:// github. com/  0   0Jul ian00/ Nova2  
   cd Nova2   
   ```  
4. Install dependencies:  
    ```bash   
   pip install - r requirements.txt  
   pip instal l llama-c pp-py thon -- extra-index-url h ttps://abet len.github.i o/ ll amac pp-p ython/ whl/c u12 4  
   ```

### Example Usage  
To start a basic chat session with an LL M:  
1.Create a new Python script and add:  
  ```python  
  from nova import *  

  nova = Nova()  
  inference_engine = Inf erenceEngineLlam aCPP()  
   conditioning = L LMConditioning(  
       model=" bartow s i/Qwen 2. 5- 7 B-Instruc t-1 M-GG UF",  
       file=" * Q8 _0.gg uf"  
   )  

  nov a.configur e_llm( inf erence_eng ine, conditioni ng)  
  nova.apply_config_l lm()  

  conversat ion = Conversati on()  

   while True:  
      inp = in put(" User: ")  
      msg = Messag e(autho r="user ", cont ent=inp)  
      conversatio n.add_mess age(msg)  

     respon se = nova.r un_llm(conv ersation)  
     print(f"A I: {res ponse.mes sage}")  

     resp_m essage = Mes sage(a uthor="ass istant", conten t=respo nse.messa ge)  
    conversa tion.add_m essa ge(resp_m essag e)  
   ```
2.Run the script to engage in a dialogue with the AI model.

## ⚙️ Citation  
No citationprovided