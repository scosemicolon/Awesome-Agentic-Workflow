<!-- Original Repository Metadata
Repository: Adrrei/Multi-Agent-Systems-In-JADE
URL: https://github.com/Adrrei/Multi-Agent-Systems-In-JADE
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning
Summarized on: 2025-07-31 16:42:15
-->

# AMulti Agent AuctionSystem developed inJADE (⭐)

## 🌐 Repository Link  
https:// github.com/ Adrre i/Multi -Agent -Systems -In -JADE  

## 🧩 Category  
**PrimaryCategory: Multi -Agent**  
- Multi -agent systems withmultiple AI entitiesworkingtogether  
- ** Evidence**: Foundkeywords:multi -agent, auction, agents, FIPA protocols  
- Additionalrelevantcategories: Planning &Reasoning  

## ✍️ Description  
This project implements a multi-agent auction system using the JADE framework. It demonstrates various auction mechanisms through autonomous agents that interact via predefined protocols. The system showcases both reverse English and Vickry auction models, utilizing FIPA standards for communication between agents. The structure includes several agent types such as CarrierAgent,CompanyAgent, NegotiationAgents, and specialized versions like Vickrey variants.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method / Approach  
The system employs **FIPA Interaction Protocols**, specifically the **Contract Net Protocol (CNP)** and **Iterated ContractNet Protocol (ICNP)**, to enable communication and negotiation among agents. Agents operate based on **random number generators** and **simple logic**, which can be extended for more complex behaviors. Key components include:  
- `DFHelper` for agent discovery and communication  
- Differentiated agent roles:  
  - `CarrierAgent` and `CompanyAgent` for auction participants  
  – `CarrierNegotiatonAgent`, `CompanyNegotationAgent`, and `EmployeeAgent`for negotiation processes  
- Two auction types implemented:  
   - Reverse English Auction (using ICNP)  
   – Vickrey Auction (standard CNP)  

## ⚙️ How toUse  
Unfortunately, no detailed installation or usage instructions were provided in the README. To run the system, you would typically need:  
1. Java Development Kit (JDK) installed  
2. JADE platform set up and running  
3. Compilation and execution of the provided Java classes  
4. Configuration of agent interactions according to the defined protocols  

For further guidance, refer to the [FIPAspecifications](http:/ /www.fip a.org/spec s/fipa 00 02 9/ SC008 29 H.html) and [JADE documentation](https://jade.tilab.com/) for setting up and deploying multi-agent systems.  

### ⚠️ Note:  
Due to lack of explicit setup instructions, additional exploration may be required to fully utilize the system.  

---  
## 📘 Citation  
No citationprovided