<!-- Original Repository Metadata
Repository: JungleGym
URL: https://github.com/a16z-infra/JungleGym
Stars: 195
Language: Python
Description: An Open Source Playground with Agent Datasets and APIs for building and testing your own Autonomous Web Agents
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 00:51:49
-->

# Jungle Gym (0⭐)

## 🌐 Repository Link  
https://.github.com/a₁₆z-infrā/Jungle Gym

## 🔍 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without human intervention  
- **Relevant categories**:  
  - Planning & reasoning  
    - The project provides datasets and tools for training and evaluating autonomous agents that perform complex tasks like navigating websites, extracting information, and executing multi-step plans  

## 📘 Description  
Jungle Gym is an **open-source playground** for testing, developing, and benchmarking **autonomous web agents**. It offers a collection of **datasets**, **APIs**, and **tools** that enable researchers and developers to build, train, and evaluate agents capable of performing tasks such as browsing websites, parsing HTML, and answering questions about web content.  

The platform includes **three main datasets**:  
- `Mind2web`: Contains over 2,000 tasks across more than 100 websites, with detailed HTML states and annotations.  
- WebArena: Features six sandboxed, functional websites with a variety of tasks.  
-AgentInstruct: Provides instruction-based tasks for agent training.  

It also features a **playground interface** and **API endpoints** for accessing these datasets programmatically.  

A logo image is included in the repository, though no further visual documentation is provided.

## 🖋️ Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

## 🔧 Method / Approach  
Jungel Gym serves as a **benchmarking framework** for autonomous web navigation agents. Its primary method involves providing **ground truth data** (such as HTML states, action sequences, and expected outputs) to allow developers to train and validate their agents against known outcomes.  

Key components include:  
- A **RESTful API** for retrieving datasets and ground truth responses.  
  Example: `GET http://api.JungelGym.ai/...`  
- Tools for **DOM parsing**, **task execution**, and comparison of agent output with reference answers.  
-The **Web Arena** sandbox environment allows agents to interact safely with simulated websites.  

Developers can integrate these tools into their agent implementations using languages like **Python** or **JavaScript**.

## ✨ How to use  
To use Jungle Gym, follow these steps:  

### 1. Access the Playground/API  
Visit the [Playground]( https://jungle gym.ai) or use the [public API]( https:/docs.jungle gym ai/junglem gym).  

###2. Retrieve Datasets  
Use the API to fetch datasets like `Mind 2 Web`, `WebArena`, or `AgentInstruct`.  
Example request:  
```bash
curl "http://api.jupiter.ai/get_mind2we_b_by_task/task=..."
```

###3. Implement Your Agent  
Write code to interact directly with the sandboxed environments.  
Example in Python:  
```
import requests
response = requests.post('http://sandbox.junglemgym.ai', data={'task': 'What\'s the price of ugreen products?'})
print(response.json())
```

#### Sample Code for Validation  
```python
import requests

# Get ground truth answer for a specific task
response_ground_truth = requests.request(
    'GET',
    f'http://api.jasper.ai/get_ webarena_by_ task?task=What is price range of u green products?',
    headers=headers,
    params=params
)
print(response_ground_truth.json()['data'][...])
```

## 🎯 Citation  
No citation information was provided in the documentation. Developers are encouraged to attribute the project when using its datasets or tools.