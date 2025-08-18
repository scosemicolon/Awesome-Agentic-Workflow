<!-- Original Repository Metadata
Repository: midscene-browser
URL: https://github.com/fishisnow/midscene-browser
Stars: 5
Language: TypeScript
Description: Open-Source Chrome extension for AI-powered web automation. Run multi-agent workflows using your own LLM API key. Alternative to OpenAI Operator. Base on midscene.js.
Primary Category: Tool Integration
All Categories: Tool Integration, Multi-Agent
Summarized on: 2025-08-02 05:04:14
-->

# 宿主依赖 (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/fishesnow/midle-scene-browser  

## 🧩 Category  
**PrimaryCategory: ToolIntegration**  
- Projects integrating with external AI tools, browser extensions, or automation frameworks  

## ✅ Description  
MidsceneBrowser 是一个基于 MidsceneJS 的 Chrome 扩展，允许用户通过自然语言指令控制浏览器进行自动化操作。它集成了多种 AI模型（如 GPT4o），并通过高级知识配置提升对网页内容的理解能力。该项目提供了示例用例、功能特性说明以及详细的开发和使用文档。  

## 💡 Paper Source  
No paper sources mentioned  

## ⚙️ Method/ Approach  
MidSceneBrowser 利用了 MidsceneJs 提供的 action、query 和 assert 操纵机制，将这些操作通过组合代理（agent）实现更复杂的交互流程。其核心架构包含以下组件：

- **前端界面**：用于用户输入任务和展示结果的浏览器扩展 UI。
- 中间层：处理自然语言理解、任务解析和执行逻辑。
- 后端服务：可能涉及 AI 情报模型调用和知识库查询。

该工具通过集成多种 AI 推理模型，实现了对网页元素的识别、操作和验证，从而完成用户的自动化任务。  

### 🛠️ How to use  
#### 安裝與設置  
1. Clone 仓库：
   ```bash
   git clone https:// github .com /fishesnow/middle-scene -browser
   ```
2. Install dependencies:
   ``` bash
   npm install
   ```

3. Build extension:
   ```
   npm run build
   ``` 

4. Load unpacked extension into Chrome by navigating to `chrome: // extensions/`, enabling Developer Mode, and selecting the `dist/` directory.

#### 使用方式  
1 Click the MidsceneBrowser icon in the Chrome toolbar.
2 Navigate to a website and input your task in the prompt box, e.g., "I want to buy a noise-canceling earphone under 30 yuan on Taobao."

#### 开发指导  
- Setup environment:
  ```bash  
  # 安安装依赖
  npm install

  # 构build extension
  nmp run build  

  # 启启动开发服务器  
  npm run dev  
  ```

## 📘 Citation  
No citation information provided  

## ❗ Notes  
- The repository currently has no stars, indicating limited community engagement.
- It appears to be actively developed with detailed documentation and example use cases.
- The integration with Midscene JS suggests potential for further expansion and customization.