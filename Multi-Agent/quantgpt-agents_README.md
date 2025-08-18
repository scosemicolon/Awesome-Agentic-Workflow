<!-- Original Repository Metadata
Repository: quantgpt-agents
URL: https://github.com/zhangzhejian/quantgpt-agents
Stars: 26
Language: Jupyter Notebook
Description: A Stock Price prediction system using LLM and Multi-agent-system
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 11:58:38
-->

# Quant-GPT Agents (初始化開發中,歡迎感興趣的聯繫我加入)(0 ⌛)

## 🖥️ Repository Link  
https:// github.com/z hangzhe jian/quant gpt -agents  

## 🧩 Category  
**PrimaryCategory: Multi-Agent System**  
- Systems that utilize multiple autonomous agents working together to solve complex tasks  
- Includes coordination between agents, role-based behavior, and decision-making processes  

## ✍️ Description  
Quant-GPT Agens 是一个基于大型语言模型（LLM）和多智能代理系统的量化股票交易分析与预测项目。该项目旨在通过构建多个智能代理来模拟股票市场的交易行为，并利用新闻、技术指标以及市场动态来生成买卖决策。最终目标是通过虚拟市场的模拟，预测未来的价格走势。

项目包含流程图、多智能体系结构设计以及具体的Prompt模板，用于指导每个代理的行为逻辑。此外，还提供了示例数据，包括股票基本面信息、技术指標（如Bollinger Bands、MACD）及相关新闻内容，以供训练或测试代理使用。

## 📘 Paper Source  
No paper sources mentioned  

## 🔧 Method/ Approach  
该系统采用以下方法和技术：

1. **Multi-Agent Architecture**: 使用多个智能体（Agent）模拟不同的投资者角色，例如资深交易员、价值投资者等。
2. **Prompt Engineering**: 每个Agent通过定制化的Prompt进行引导，使其能够根据给定的信息做出买卖决策。
3. **Data Integration**: 整合股票基本面数据、技术分析指标（如均线、布林带、MAC D）以及实时新闻事件，形成综合判断依据。
4. **Virtual Market Simulation**: 基于生成的买卖单进行虚拟市场模拟，计算下一轮的价格趋势，从而实现对股价的预测。
5. **Behavioral Modeling**: 智能体具有投资风格、风险偏好、贪婪度等属性，影响其决策逻辑。

## 💡 How toUse  
1. 安装依赖项（需自行确认具体依赖库）。
2 配置Agent的角色和参数（如投资风格，风险容忍度等）。
3 提供股票的基本面信息、历史价格数据、成交量及相关新闻。
4 启动Agent并运行模拟交易过程。
5 观察输出结果，包括买卖建议及预测价格。

示例Prompt格式如下：
```python  
prompt = """  
**Background:** Chinese Stock Trade Market...  
**Role:** Senior Trader  
**Investment Style:** Value Investing  
**Risk Tolerance:** 7  
**Greed:** 8  
**Aggressiveness:** 6  
**Stock Fundamentals:** ...  
**Technical Indicators:** ...   
**News:** ...    
"""  
```

## 🎓 Citation  
No citationprovided  

---  
**Note:** The project appears to be in early development stages, with limited documentation and no formal publication. It may require further refinement before being suitable for production use.