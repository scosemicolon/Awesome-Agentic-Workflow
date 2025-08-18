<!-- Original Repository Metadata
Repository: mq-agentic-ai
URL: https://github.com/ibm-messaging/mq-agentic-ai
Stars: 7
Language: Python
Description: IBM MQ Samples for Agentic Applications for event-driven agents and Distributed Multi-Agent Systems (DMAS).
Primary Category: Multi-Agent
All Categories: Multi-Agent, Single Agent, Hybrid
Summarized on: 2025-08-02 00:37:40
-->

# IBM mq-agentic_ai (0 stars)

## 🌐 Repository Link  
https:// github.com/IBM-Messaging/mQ-agentic-AI

## 💡 Category  
**Primary category:** Multi-Agent  
- Systems involving multiple interacting agents that collaborate to achieve common goals  
- **Other relevant categories:** Single Agent  

## 📘 Description  
This repository presents a proof of concept showcasing how IBM Message Queue (MQ) can be utilized in large language model (LLMs) agential applications and distributed multi-agent architectures. It addresses limitations in current agent communication protocols such as ACP & A2a by offering reliable, durable, and scalable messaging capabilities through IBM MQ's enterprise-grade features. The project includes two main scenarios: agent state update via pub/sub and distributed agent communication using MQ queues. An image is included to illustrate the architecture.

## 🧾 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.

## 🔍 Method / Approach  
The project utilizes IBM MQ to provide asynchronous, durable messaging for agentic systems. Key aspects include:

- **Agent State Management:** Uses MQ publish/subscribe patterns to allow agents to dynamically respond to external events by updating their internal states.
- **Distributed Agent Communication:** Enables agents to communicate reliably across different environments using MQ, supporting resilience against failures and maintaining context through thread IDs in messages.
- Integration with **LangGraph**, an open-source framework for building agentic workflows, to showcase how MQ can act as an asynchronous message broker.

## ✅ How to use  
1. Clone the repository:  
   ```bash
   git clone https:// github .com/IBM -Messaging/mQ -agentic -AI
   ```
2. Navigate to the directory and install dependencies (if applicable).
3. Configure `env,json` files for each agent to specify:
   - `STATE NETWORK` for state updates
   - Inbound/outbound networks for communication
4. Run the agents using the provided scripts or command-line tools.
5. Monitor logs and test the interaction between agents using MQ endpoints.

## ⚙️ Citation  
No citation information was provided in the documentation.