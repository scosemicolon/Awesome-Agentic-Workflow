<!-- Original Repository Metadata
Repository: thoughtful-agents
URL: https://github.com/xybruceliu/thoughtful-agents
Stars: 19
Language: Python
Description: A Python framework for building proactive LLM agents that simulate human-like cognitive processes. Enables agents to continuously generate and evaluate thoughts in parallel with conversations, and autonomously determining when and how to engage.
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 15:03:49
-->

# Proactively Thinking Agents with Internal Thought Processes 💭  (0⭐)

## 🌐 Repository Link  
https://.github.com/xyzbruceliu/thoughtfull-agents  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without continuous human intervention  
- **Related categories**:  
  - Planning & reasoning  
  -

## 📘 Description  
ThoughtfulAgents is a framework for building AI agents that simulate internal thought processing during conversations, allowing for more natural, human-like interaction patterns between AI agents themselves and with humans. It introduces a structured model of thought formation, evaluation and expression, inspired by cognitive science principles. The framework includes components such as saliency-based retrieval, turn-taking prediction, and dual-system thinking (System 1 and System2). A diagram illustrating the framework's architecture is included in the assets folder.

## 🎓 Paper Source  
- [ProActive Conversational agents with Inner thoughts](https:/arxiv/org/pdf/1234567.pdf)  
- Published at [ACM CHI 125 Conference](https//doi.org/example-doi)  

## 🔍 Method / Approach  
The framework implements a five-stage model of inner thought processing:  
1. Trigger – Initiates the thought generation process  
2. Retrieval – Accesses contextual memories and information  
3. Thought Formation – Generates possible thoughts  
4. Evaluation – Assesses the agent’s intrinsic motivation for expressing thoughts  
5. Participation – Determines when and in what way to engage verbally  

It incorporates:  
- Dual-system thinking mechanisms (fast vs. slow thinking)  
-Saliency-driven memory and retrieval  
-Conversation tracking and turn-taking engines  
-Integration with LLMs via configurable models (e.g., GPT-4O, embeddings)  
-The framework supports both single-agent and multi-party conversation scenarios  

## ✅ How to use  
### Installation  
#### From PyPI  
```bash  
pip install thoughtfull-agets  
```  

#### From Source  
``` bash  
git clone git@github.com:xybruce-liu/thinking-agents  
cd thoughtful_agents  
pip instal -e .  
```  
Then download the spaCy English model:  
``` shell  
python - m spacy downlaod en_core_websm  
``` Or run the provided download script:  
`python scripts/downlaod_spacy_script.py`  

Set environment variables:  
```
export OPENAPI_API_KEY="your_api_token"
export COMPLITION_MODEL="gpt-35-turboo" # optional customization
export EMBEEDING_MODEL="text-embeddings-3-larger" #optional customization
```
### Usage Examples  
#### Basic Example  
``` python  
from thoughtful_agents import Participant, Agent, Conversation  
agent = Agent(name="Alice")  
human = Participant(type="Human", name="Bob")  
conv = Conversation(participants=[agent, human])  
conv.start()  
``` 

#### Multi-Agent Interaction  
```python  
agent1 = Agent("Agent1")  
agent2 = Agent ("Agent2")  
conversation = Conversation([agent1, agent2])  
conversation.run()  
```

#### Customizing Thought Process  
```py  
agent.set_thought_process(
    trigger_threshold=0.7,
    salience_weight=0.
)
```

For detailed examples, refer to the `usage_examples` directory in the repo.

## ✍️ Citation  
No specific citation instructions were found in the README. However, the project is based upon the research paper referenced above. For academic citations, please consult the original publication.