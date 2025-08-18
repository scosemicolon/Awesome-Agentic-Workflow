<!-- Original Repository Metadata
Repository: chat-widget
URL: https://github.com/watson-virtual-agents/chat-widget
Stars: 25
Language: JavaScript
Description: Use this JavaScript widget with a Watson Virtual Agent. It is framework-free and customizable, and you can embed it in any web site.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 12:37:11
-->

# IBMWatsonVirtualAgentChatWidget (DEprecated) (⭐ 0)

## 🌐 Repository Link  
https:// github.com/waston-virtual-agent/chat-widget  

## 🧩 Category  
**PrimaryCategory: ConversationalAI**  
- Tools and frameworks for building conversational agents and chatbots  
- Integration with cognitive services like IBM Watson  

## ✍️ Description  
This repository provides a lightweight chat widget designed for integration with IBM WatsonVirtual Agent. The widget serves as a frontend interface for interacting with a virtual agent bot, leveraging the Client Bot SDK for communication. It offers a customizable UI and can either be used out-of-the-box or extended by developers using the underlying SDK for full control. The project is marked as deprecated, indicating it may no longer be actively maintained or recommended for new implementations.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔧 Method/ Approach  
The chat widget is implemented as a web component that communicates with a backend Watson VirtualAgent instance through the ClientBotSDK. It includes features such as:  
- A configurable userinterface for chat interactions  
- Support for authentication via API keys (client ID and client secret)  
- Embeddable functionality allowing integration into websites via HTML snippets  
- Dependency on the Client SDK for managing bot communications  

The architecture relies on RESTful API calls to interact with the WatsonVirtualAgent service, enabling real-time conversations between users and bots.

## 💡 How toUse  
To get started, follow the outlined steps:  
1. Obtain API keys from IBM's API Explorer by signing up for a free trial and navigating to the WatsonVirtuaAgent tile.  
2. Retrieve your botID from the API explorer by accessing the Runtime API and testing the "RetrieveBot" endpoint.  
3. Integrate the chat widget into your website by embedding the provided HTML snippet, replacing placeholder values with your API keys and botID.  

Example HTML snippet for embedding:  
```html  
<html>  
<head>  
  <title>IBMWatsonVirtuAgentChat_WidgetSample</title>  
</head>  
<body>  
<div id='ibm_...'></div>  
<script src='chat-widget.js'></script>  
<!-- Initialize widget with your credentials -->  
<script>  
   const widget = new ChatWidget({  
     botId: 'YOUR_BOT_ID',  
     clientId: 'CLIENT_ID',   
     clientSecret: 'SECRET_TOKEN'  
   });  
</script>   
</body>  
```  

Ensure all required dependencies, including the ClientSDK, are properly included in your project.

## ⚙️ Citation  
No citation information was provided in this repository.