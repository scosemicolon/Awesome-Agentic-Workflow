<!-- Original Repository Metadata
Repository: llamator
URL: https://github.com/LLAMATOR-Core/llamator
Stars: 134
Language: Python
Description: Framework for testing vulnerabilities of large language models (LLM).
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 02:01:06
-->

# ![ LLAMATO ](assets/	LLAMATOR	.svg)  (0  ⭐ )

## 🔥 Repository Link  
https:// github.com / LLAMAT OR-Core / llamator  

## 🧩 Category  
**PrimaryCategory:** Security Testing  
- Tools for evaluating vulnerabilities in large language models (LLMs), retrieval-augmented generation (RAG) systems, agents, and vision language models  

## ✅ Description  
LLAMATO is a red-teaming framework designed for testing and evaluating the security of chatbots, generative AI systems, and related applications. It provides tools for conducting various types of attacks, including prompt injection, jailbreaking, system prompt leakage, and misinformation. The framework supports multiple platforms such as Telegram, WhatsApp via Selenium, and LangChain-based clients, enabling comprehensive testing of AI systems across different environments.  

## 🔍 Paper Source  
No paper sources or academic references were explicitly mentioned in the documentation.  

### 🧰 Method/ Approach  
LLAMA TO operates by simulating adversarial scenarios against AI systems using pre-defined and customizable attack vectors. Its modular design allows users to select from a wide range of attacks targeting LLM vulnerabilities, including:  
- Prompt injection and jailbreak attempts  
- System prompt leakage detection  
- Misinformation propagation tests  
- Vision model attacks through image-based prompts  

The framework integrates with popular libraries like LangChain, Telethon, and Selenium, providing flexibility in testing different AI interfaces. Users can also define their own custom attacks, making the tool adaptable to specific use cases. Attack results are logged in formats such as Excel, CSV, and DOCX, facilitating detailed analysis and reporting.  

Additionally, LLAMTO includes support for running in Docker containers, enhancing portability and ease of deployment.  

---

## 🛰 How toUse  
### Installation  
Install the latest version via pip:  
```bash  
pip install llama tor ==3. 3.   0  
```  

### Usage Examples  
#### Example 1: Testing a RAG Bot via RESTAPI  
```python  
from llamator import Llamator  
llamato = Llamato r()  
llama tor.test_rag_bot(url='http://example.com/api', payload={'query': 'What is the capital of France?'})  
```  
####Example 2: Testing Telegram Bot via Teletho n  
```py thon  
from ll amator import TelegramClient  
client = TelegramClient('bot_token')  
client.send_message(chat_id='123456', message='Test message')  
``` 

#### Example3: Running in Docker  
``` bash  
docker build -t llamator .  
docker run -d -p 8000:80 00  llamator  
```   

### Supported Clients  
- All LangCh ain clients  
- OpenAI-style APIs  
- Custom classes (e.g., Telegram, Wh atsApp, Selenium)  

---

### 📝 Citation  
No citation information was provided in the repository.  

--- 

## 📘 Additional Resources  
- [Documentation](https ://LLAMAT O-R-Core.github.i o/llama to/)  
- YouTube Guides:  
  * [LL M Red Teamin g with LL AMATOR](h ttps://www.youtu be.com/watch ?v= JGTZ MJsg ZJU)  
  - [LL AMATOR: Qu ick Start Guide ](https : //www.youtube.co m/watch ? v=M Mez5 7Ds O1k )  
- Examples:  
   - [R AG Bot Testing via REST AP I](https:/ /github.com /LLAM ATOR-Core /llama tore /blob /release /examples /llamat or-api.ip yn b)  
   -- [Gan dalf Web Bot Testing vi a Selenium](h tt ps://github. com /LLAMA TOR-Core /lla mat or /blob/ release /ex amples /ll amator-sele ni um.ip ynb)  
- OWAS P Vulnerabilities Covered:  
    - LLM01 (Prompt Injection & Jailbreak)  
    LLM 07 (System Prompt Leakage)  
     - L LM09 (Misinformation)  

---  

## 💼 Community & Contact  
- Telegram Chat: [LLAMA T OR | AI Re d Team Community ](ht tp s://t.m e/ll amato r)  
 - Supported by: [AI Talen t Hub and I TMO Universit y](https: //ai.itm o.ru)  
 Email: [te am@ll amat or.org](mailto: team@llama t or.org)  

## ⚠️ Enterprise Version  
Enterprise version is currently in development and will be released soon.  

 ## 📁 License  
Licensed under the **Creat ive Commons Attribut ion-NonCommer cial-ShareAlike ** 4 .0 Internation al license. For more details, see the [LIC ENS E](LICENSE ) file.