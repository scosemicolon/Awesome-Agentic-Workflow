<!-- Original Repository Metadata
Repository: ms-agent
URL: https://github.com/modelscope/ms-agent
Stars: 3308
Language: Python
Description: MS-Agent: Lightweight Framework for Empowering Agents with Autonomous Exploration
Primary Category: Autonomous
All Categories: Autonomous, Multi-Agent
Summarized on: 2025-07-31 19:41:24
-->

# Configure TCP server (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/model scope/ms-agent  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Systems that operate independently without human intervention  
- ** Evidence:** Found keywords like "autonomous exploration", "agent chat with tool-callings", and "multi-agent"  
- Additional relevant categories: **Multi-Agents**, **CodeGeneration**, **RAGFlow**, **DataScienceAssistant**  

## 💡 Description  
MS-Agent 是一个轻量级框架，旨在通过自主探索能力增强智能体（agents）。它提供了一个灵活且可扩展的架构，允许开发者创建能够执行复杂任务的智能体，例如代码生成、数据分析和通用工具调用，并支持 MCP（Model Calling protocol）协议。项目包含多个功能模块，如多智能体交互、深度研究、代码生成以及基于 RAG 的知识检索系统。README 中还包含了与 MCP Playground 和 Agentic Insight 相关的链接。

## 📘 Paper Source  
- [Arxiv Paper](https:/ /arxiv. org/abs /23 09 .00 98 6): 论文链接  
-  [Cod exGraph Paper]( https://arx iv.org/ abs/2 40 8. 03 91 0): Code Graph 工具相关论文  
- Mobile-Agent V2 Paper: [arxiv link](https ://arxiv .org /abs / 24 06 .01  01   4)  

 ## 🔬Method/Appro ach  
MS-Agent 基于 **MCP 协议** 构建，支持智能体之间的通信和协作。其核心方法包括：  
- 使用 **Agent-based Architecture** 实现多智能体重构与交互  
- 支持 **Code generation** 任务，结合模型输出与工具调用来完成代码生成  
- 提供 **Rag Flow** 模块，实现混合策略的知识检索  
- 引入 **Callback Mechanism** 来增强智能代理的交互体验  
- 包含 **Parallel Tool Calling** 功能以提高效率  

## ✅ How toUse  
1. 安装依赖：  
```bash
pip install modelscope-agent
```

2. 启动 MCP Server：  
根据文档配置服务器端口及运行环境，参考 [MCS Server Docs](https: //github.com /modelscope /modelscope-agent /blob /main /model scope_agent_servers /README.md )

3. 运行示例：  
使用 `run.py` 或其他示例脚本启动智能体并进行任务测试  
```python
from modelscope_agent import Agent
agent = Agent()
agent.run("Generate Python code for sorting list")
```

4. 查看文档：  
访问 [ReadTheDocs](https:///modelscope -agent.readthedoc s.io /en /latest / ) 获取详细 API 文档  

## ⚙️ Citation  
No citation information was explicitly provided in the README. However, if you use this framework in academic work, consider citing the associated research papers listed above.  

---  
Note: The repository appears to have limited activity (0 stars), but it contains significant features and potential for multi-agent systems and autonomous exploration.