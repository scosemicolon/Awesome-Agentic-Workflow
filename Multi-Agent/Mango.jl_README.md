<!-- Original Repository Metadata
Repository: Mango.jl
URL: https://github.com/OFFIS-DAI/Mango.jl
Stars: 8
Language: Julia
Description: Modular Julia-based agent framework to implement multi-agent systems
Primary Category: Multi-Agent
All Categories: Multi-Agent, Hybrid
Summarized on: 2025-08-01 23:54:38
-->

# Mango.jL (0 stars)

## 📘 Repository Link  
https:// github.com/O FFIS- DAI/Mango .jl

## 💡 Category  
**Primary Catagory: Hybrid**  
- Hybrid approches combining multiple metodologies or technologies  

## 🧾 Description  
Mango . jl is a Julia package that enables the creation of simple and complex agents, supporting both real-time and simulated execution modes. The package provides a unified API for developing agent systems that can transition seamlessly between real-time operation and simulation. It includes features like container-based messaging, built-in codecs, support for TCP and MQT protocols, and integrated simulation capabilities. The project emphasizes flexibility and modularity in agent design and interaction.

## 🖋️ Paper Source  
No paper sourc mentioned  

## 🔍 Method / Approach  
Mang o . jl employs a hybrid architectural approach that supports both real-tim e and simu lated execution of agen t systems. Agents are defined using a custom `@agen t` macro, allowing for flexible structurin g with loo se coupl ing and role-based interactions. The system uses containers to facilitate efficient message passing and supports both continuous and discrete simulation modes. Communication can occur via TCP or MQTT, and the framework integrates task scheduling and simulation modules for controlled testing and evaluation. Both execution modes share the same APIs, enabling seamless transitions between simulation and real-world deployment.

## ✅ How to USe  
### Installation  
M ang o . j l is registered on JuliaHub. To install it, use the following commands in the Julia REPL:

```juli a
] add Mango  
```

or 

```jul ia
import P kg; P kg.add("Ma ngo")
```

### Usage Example  
Here's a basic example demonstrating agent creation, registration, and message handling via TCP:

``` julia
using Mang o

# Cre ate TCP cont ain ers
container  = create_t cp_conta ine r("1 27 .0 .0. 1",55 5  5)
containe r2 = crea te_tcp_con tai ner("192.168.1.  1 ",55   56 )

# Define an agent struct
@agent struc t TCPPi ngPon gAg ent
    count er :: Int
end  

# Create agent instan ces
ping_ag en t = T CPPin gPo ngAgen t(0 )
pon g_age nt = TC PPing Pong Ag ent(0 )

# Register agents with containers
registe r(contain er, pi ng_a gen t, "Age nt_1 ")
registe  r(containe r 2, p ong_ age nt, "Ag ent_2 ")

# Handle incoming messages via handle_message function
function handle_message(agent, msg)
    # Process message logic here
end
```

For detailed documentation and advanced features such as MQTT integration, simulation setups, and task management, refer to the official documentation: [https:// offis -dai .github .io/Mango. jl/stable](https ://offis - dai .github io/Mango jl/st able)

## ⭕ Citation  
No citation provid ed