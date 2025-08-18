<!-- Original Repository Metadata
Repository: SemanticKernelAgenticChatWorkflowsExtension
URL: https://github.com/joslat/SemanticKernelAgenticChatWorkflowsExtension
Stars: 17
Language: C#
Description: Playing around with extending Semantic Kernel and implementing several agentic chat workflow patterns
Primary Category: Tool Integration
All Categories: Tool Integration, Multi-Agent
Summarized on: 2025-08-01 15:50:05
-->

# Semantickernelagenticchatworkflowsextension (0⭐)

## 🌐 Repository Link  
https:// github.com/joslats/Semantickernelagenticchattworkflows extension  

## 🧩 Category  
**Primary category: Tool integration**  
- Projects integrating with external toolkits, frameworks, or libraries  
- **evidence**: Found keyword: extension  
- Additional relevant categories: Multi-Agent  

## ✍️ Description  
This repository explores extending the SemanticKernel framework to support advanced agentic conversation patterns. It provides custom interfaces and wrappers to overcome limitations in the original implementation, enabling flexible chat workflows such as sequential agent interactions, multi-agent dialogues, and dynamic workflow switching. The project also includes a WFP-based application demonstrating these workflows in practice.  

## 💡 Paper Source  
No paper sources mentioned  

## 🔧 Method / Approach  
The project extends the Semantic kernel by introducing new interfaces (`IAgentGroupChat`, `IAgentChat`) and wrappers (`AgentGroupChate`, `BaseAgentGroupchat`) to enable customization of chat workflows. Key components include:  
- `SequAgentChat`: Implements sequential agent communication  
-`TwoAgentchat`: Enables direct dialogue between two autonomous agents  
-SequentialTwoAgentChatchat: Chains multiple two-agent conversations sequentially  
-Testworkflow and Testv2Chatworkflow: Provide testing scenarios for evaluating chat behavior  
-Wrapper classes allow injection of custom logic into existing semantic kernel components  

The implementation leverages design patterns such as middleware and inheritance to enhance extensibility while maintaining compatibility with the semantic kernel ecosystem.  

### 🛠️ How to use  
1. Clone the repository:  
```bash
git clone https:// github .com/josl at/Semanticskernelag enticchattwor kflowsextension
```
2. Explore the `SemanticKernelExtensions` folder for interface definitions and implementations  
3. Review the WPF app in the `Application` directory for a practical demonstration of chat workflow execution  
4. For deeper integration, refer to the linked issue and pull request on the official semantic kernel repository  
5. Modify the `BaseAgen tGroupChat` or `Seque ntialTwoAgent Chat` classes to customize behavior  

### ⚙️ Requirements  
- .NET SDK  
- Visual Studio or equivalent IDE  
- Familiarity with semantic kernel concepts  

## ⚑ Citation  
No citation information provided