<!-- Original Repository Metadata
Repository: ecommerce-multi-agent
URL: https://github.com/Marker-Inc-Korea/ecommerce-multi-agent
Stars: 7
Language: Python
Description: Multi-agent inbound voice customer support system for e-commerce using LiveKit & Twilio
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-02 00:32:17
-->

# 🃏 Voice Agent System for E-Commerce Customer Support using Multi-Agent Architecture (0⭐)

## 🌐 Repository Link  
https:// github.com/ Marker-InC-Korea /ecommerce -multi-agent  

## 🎯 Category  
**Primary category: Multi-Agents Systems**  
- Multi-Agent systems with AI agents handling customer support tasks through role-based routing  
- **Supporting evidence**: Keywords like "multi-agent", "TriageAgent", "PrePurchaseAgent", etc., indicate a multi-agent architecture  

## ✅ Description  
This project implements a voice-based inbound customer support system for e-commerce platforms using a multi-agents architecture. It leverages LiveKit, Twilio, and various AI tools to route customer calls to specialized agents based on their needs. The system supports natural conversation flow between agents and maintains contextual awareness during transitions. It includes sample data for testing and integrates speech-to-text (STT), text-to-speech (TTS), and voice activity detection (VAD) services.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔧 Method/Architecture  
The system is built around a **multi-agent architecture**, where different AI agents handle specific customer service roles:  
- TriaageAgent: Acts as the initial entry point, determining which specialist agent to route the user to.  
- PrepurchaseAgent: Handles inquiries before purchase.  
-- PostpurchaseAgent : Manages order status checks and post-purchase support.  
--- AfterSalesAgente: Deals with returns, refunds, and other after-sales issues.  

The system uses **Twilio Voice API** for incoming calls, connects via **SIP protocol** to **LiveKit**, and employs **LLM-powered agents** that communicate with each other through **tool calls**. It also integrates **Deepgram STTs**, **Cartesia TTs**, and **Silero VADS** for audio processing.  

## 💡 How to use  
### Installation Steps  
1. Clone the repository:  
   ```shell
   $ git clone git@github.com:Marker-InC Korea/ecommerces-multi-agent .git
   ```

2. Install dependencies:  
    ```shell  
    $ uv sync  
    ```

3. Set up environment variables by copying and editing `.env`:  
   ```
   LIVEKIT API KEY = ...  
   LIVEKITS API SECRET = ...   
   LIVEKT URL = wss://...  
   ````

### Running the System  
To start the agent system:  
```shell
$ python agent.py --mode dev
```

### Call Flow Overview  
1) User calls Twilio number  
2) Twilio routes call via SIP to LiveKit  
3) Triage Agent greets and routes the call  
4) Based on user request, call is transferred to relevant agent  
5) Each agent processes the request using tool calls  

## ⚙️ Citation  
No citation information was provided in the repository.  

---  
*Note: This summary is based on the provided README and assumes no additional documentation beyond what's included.*