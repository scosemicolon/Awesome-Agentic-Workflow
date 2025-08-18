<!-- Original Repository Metadata
Repository: Nova2
URL: https://github.com/00Julian00/Nova2
Stars: 36
Language: Python
Description: An AI assistant building framework in python
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 09:25:20
-->

# NO VA: Next Generation Open Source Virtual Assistant  (0⭐)

## 🌐 Repository Link  
https:// github.com/ 0 0Jul ian00 / Nova2  

## 🧩 Category  
**Primary Cat egory: Planning and Reasoning**  
- Systems focusing on planning and reasoning capabilities, particularly in the context of AI assistants and their interaction with users through natural language processing and memory systems

## ✍️ Description  
Nova2 is a Python framework designed for building advanced AI assistants. It integrates multiple technologies such as large language models (LLMs), text-to-speech (TTS), voice recognition via Whisper, and a long-term-memory system. The framework simplifies complex tasks like inference execution, audio processing, and speaker identification, enabling developers to create functional AI assistants quickly with minimal coding effort.

## 📘 Paper Source  
No paper sour ce mentioned  

## 🔧 Method/ Approach  
Nova employs a modular architecture that abstracts the complexity of integrating various AI components. Key features include:

- **Inference Engines**: Support for different LLM execution methods, such as Llama CPP, allowing flexibility in model selection and deployment.
- **Text-to-Speec h (T TS)**: Integration with TTS systems to convert generated text into audio output.
- ***Transcriber***: Utilizes OpenAI's Whisper model for real-time voice-to-text conversion and speaker embedding generation.
- *Long-Term Memory*: Implements a retrieval-augenmented-generation (RAG) pipeline to store and retrieve important information for the AI assistant.
- *"Context System"*: Manages short-term memory, organizing and saving contextual data for the model to enhance its responses.

The framework emphasizes ease of use while providing sufficient customization options for advanced users.

## 💡 How to U se  
To get started with Nova2, follow these steps:

1. Ensure you have an NVIDIA GPU with CUDA and cuDNN 9 .1. 0 installed.
2 Install Python 3 .11.x.
3. Clone and navigate into the repository directory:
   ```
   git clone https:// github .com / 0oJulianoo / Nova 2
   cd Nova2
  ```
4. Install dependencies:
   ```bash
   pip install - r requirements.txt
   ```
5. Install `llama -cpp -python` separately:
   ```
   pip instal l llama -cpp-python -- extra -index-url https :// abet len .github .io / ll amacpp -python / whl / cu12 4
   ```

**Troubleshooting:** On Linux with Conda, resolve potential errors related to `libportaudi o.so. 2` by running:
```
conda install -- c conda -forge libstdcx x-ng
```

**Example Usage:**
```python
from nov a import *

nova = Nov a()
inference_eng ine = Infe renceEng ineLlama CPP()
conditioni ng = L LMConditi oning(model=" bartow s i/Qwen 2. 5- 7 B -Instruc t-1 M -GG UF", file=" * Q8 _0 .gg uf")
nova.conf igure_ll m(inferenc e_engine, condition ing)
nova.ap ply_config_ll m()

conversa tion = Conversat ion()

while True :
    inp  = input (" User: ")
    msg  = Message(auth or="user ", content= inp )
    conversat ion.add_mess age(msg )

    respon se = nova.r un_llm( conversat io n)
    print (f" AI: {respo nse.messa ge}")
    resp_m essage = Messag e(author="ass istant", content=res ponse.mes sage)
    conversa tion.add_m essa ge(resp_m essag e)
```

## 🎯 Citation  
No citation provid ed