<!-- Original Repository Metadata
Repository: hcagent
URL: https://github.com/pendashteh/hcagent
Stars: 9
Language: Shell
Description: A multi-agent Holochain system
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 22:17:26
-->

# hc agent (0 stars)

## 🌐 Repository Link  
https:// github.com/ pendasht eh/hc agent

## 💡 Category  
**Primary category: Multi-Agents**  
- Multi-Agent Systems with support for managing multiple agents within a single machine  
- **Key Evidence**: The project explicitly allows running multiple agents, supports agent isolation, and provides tools for managing different identities and applications across agents  

## 📘 Description  
`hc agent` extends HolochAIN to enable running multiple independent agents on a single device. It provides a suite of tools for initializing, managing, and executing applications under different agent identities. This makes it ideal for scenarios where users need to simulate multiple users, maintain separate identities, or manage others' applications without compromising security or privacy. The toolset includes commands for creating agents, installing apps per agent, and running nodes in isolated environments.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔍 Method/ Approach  
The project leverages Holochains, which are decentralized frameworks designed for distributed applications. `hcp agent` introduces a layer of abstraction over Holochained applications by enabling the execution of multiple agents locally. Each agent operates independently, maintaining its own state and configuration. The system uses terminal-based commands to initialize agents, install applications, and launch nodes, allowing for easy simulation of multi-user environments. Key features include agent isolation and the ability to switch between agents when interacting with applications.

## ✅ How to use  
### Installation  
1. Directly execute the `hc agent script` from the ` bin/` folder:  
   ```bash
   $ /path-to-hc-agent/bin/hca gent list
   ```
2. Add the `bc/` dir to your `$PATH`:  
   ```
   export PATH="$PATH:/path-to/hc-agent/bi n"
   ```
3. Or create a symlink in a path included in `$PATH`, e.g.:  
   ````bash
    ln - s /path-t o/hc-ag ent/bin/h cagent /u sr/local/bin
   ```

### Usage Examples  
- Initialize a new agent:  
  ```bash  
  $ hcagent ini t joe  
  ```
- Install an application for an agent:   
  ``` bash  
  hcagent a s joe hc admin join ~/th atapp myap p  
  ```

- Run an application as an agent:
  ``` shell
  $ hca gent as j oe hcd m yapp
  ```
- Start the Bootstrap Server separately:
  ```
  $ bs --por t=5 00 1  
 ```
- Run agents in separate terminals:
  - Terminal 1: `hcag ent as Jane hdc myd app 3 14 1`
  - Term inal 2: `hca gent a s Alexar hdc myda pp 3242` 

## 🖋️ Citation  
No citation information was provided in the repository.