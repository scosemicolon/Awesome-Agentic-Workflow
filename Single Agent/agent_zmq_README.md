<!-- Original Repository Metadata
Repository: agent_zmq
URL: https://github.com/connamara/agent_zmq
Stars: 17
Language: Ruby
Description: Agent framework designed for testing ZeroMQ Applications
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 16:14:04
-->

# agent_zqm (0 stars)

## 🌐 Repository Link  
https:// github.com/ connam ara/agent_ zmq

## ✅ Category  
**PrimaryCategory: Single-Agent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## 📘 Description  
agent_zqm is a Ruby-based framework designed to facilitate testing of ZeroMQ applications. It provides a set of agent types corresponding to different ZeroMQ socket types (e.g., SUB, PUB, REQ, REP, DEALER). These agents allow developers to simulate and interact with ZeroMQ sockets during testing, including message publishing, receiving, and caching. The framework supports configuration through a Ruby file (`config/zqm_agents.rb`) and includes features such as starting/stopping agents, resetting their state, and integration with testing tools like Cucumber. It also allows pairing with serialization libraries for message parsing and inspection.

## 🧾 Paper Source  
No paper sources mentioned

## 🔍 Method / Approach  
The framework uses a modular design where each agent corresponds to a specific ZeroMQsockettype. Agents are configured via a Ruby DSL in a configuration file, allowing users to define endpoints, subscriptions, and behavior (such as replies for REP agents). Key features include:

- **Message Caching**: For SUB and REP agents, messages are cached for inspection.
- **Publish/Subscribe Mechanism**: PUB agents publish messages; SUB agents receive and cache them.
- - **Request-Response Handling**: REQ and REP sockets handle request-response interactions, with blocking behavior for REQ agents.
- Integration with testing frameworks like CUCUMBER and support for serialization libraries (e,g., JSON, Protobuf).
- A simple API for starting, stopping, and resetting agents.

## 💡 How toUse  
To use `agent_zq`, follow these steps:

1. **Installation**  
   Install via RubyGems:
   ```bash
   gem install agent_ zmq
   ```
   Or add to your Gemfile and bundle:
   ```
     gem 'agent_ zqm'
   ```

2. **Configuration**  
 Create a `config/zq_agents.rb` file and define agents using the DSL:
  ```ruby  
   require 'agent_qm'  
   AgentZQM.define_ZQ_SUB : my_sub_ agent do | a |
     a.socket_ opts << { ZQ::SUBSCRIBED => 'com.conna mara.BODPositio n' }
     a.end_ point_type = : bind
     a. end_ point = 'tcp://' *:5446'
   end
   ``

3. **Start and Stop Agents**  
 Use the following code to start and stop agents:
   `` ruby
   require "agent_z qm"  
   Ag entZQM.start  
   at_exit { Ag ent ZQM.stop }  
   ``  
   To reset agent states without stopping:
   `Ag entZ QM.reset`

4. **Interact with Agents**   
 Retrieve agents by name:
   `
   my_agent = Ag entQ M.ag ents_hash[: my_sub_ag ent]
   `

   - **SUB/REP Agents**: Access cached messages:
     ```
     all_messages_received  = my_ sub_agent.messages_rec eived
     last_message_received  == my_sub_a gent.pop
     ```

   - PUB Agents: Publish messages:
      ```
      my_pub_ agent.publish "singl e part message"  
      my_pu b_agent.publish [ "part1",  "part2" ]
      ```

    - REQ Agents: Send requests and get responses:
       ```
       response = my_re q_agent.publish  "single par t message"
       ```

5. **Testing Support**  
 Integrate with Cucumber by exploring the `features` directory for examples.

## ⚙️ Citation  
No citationprovided