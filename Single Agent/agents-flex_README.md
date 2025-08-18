<!-- Original Repository Metadata
Repository: agents-flex
URL: https://github.com/agents-flex/agents-flex
Stars: 489
Language: Java
Description: Agents-Flex is an elegant LLM Application Framework like LangChain with Java.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 22:22:12
-->

# Agents Flex：一个基于Java的LLM（大語言模型）應用開發框架。(0 ⭕)

## 🌐 Repository Link  
https:// github.com/ agents-flex / agents-flex  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## 💡 Description  
Agents-Flex是一个基于Java构建的大语言模型（LLM）应用开发生态系统。它提供了丰富的功能模块，包括LLM访问、提示模板管理、函数调用、记忆机制、向量存储、文档处理以及多种执行链结构（如顺序链、并行链、循环链）。项目还支持多个主流大语言模（如OpenAI、Qwen、Spark、ChatGLM等），以及图像生成模型的支持。该项目旨在简化LLM在企业级应用中的集成与部署。

## 📘 Paper Source  
No paper sourcementioned  

## 🔍 Method/ Approach  
Agents Flex采用模块化架构设计，允许开发者灵活地组合不同的组件来构建复杂的LLM应用场景。其核心方法包括：

- **LLM集成**：支持多种LLM服务的接入，提供统一的API封装。
- **Prompt工程**：允许用户自定义Prompt模板，并将其用于模型输入。
- 函数调用机制：通过注释定义本地函数，并将这些函数作为可调用工具传递给LLM进行推理。
- 执行链条（Chain）：支持顺序、并发及循环执行模式，增强流程控制能力。
- 文本处理管道：包含加载器、分割器和解析器，适用于不同格式文档的处理。
- 向量化存储：支持嵌入向量的存储与检索，便于实现语义搜索等功能。

## ✅ How toUse  
### 安装与配置  
1. 克隆仓库：
   ```bash
   git clone https:// github .com / agents -flex / agents flex
   ```
2. 添加依赖项至你的Java项目（根据实际构建工具配置）。
3. 根据所选LLM服务商（如 OpenAI、通义Qwen 或讯飞Spark）配置相应的API密钥和参数。

### 使用示例  
#### 单次聊天请求
```java  
@Test  
public voidtestChat() {  
    OpenAIl lmConfig = newOpenAILlm Config();  
    config .setApiKey ("sk-r ts5NF 6n******");  

    L lm = newO penAILlm (config);  
    Stringresponse = ll m.chat ("请问你 叫什么 名字 ");  

    System .out .println (response);  
}  
```

#### 带历史记录的交互
``` java  
public staticvoidmain(String[]args){  
    SparkLLmConfig config= newSparkLlm Config ();  
    confi g.setApp Id ("****");  
    configur.setApiKey ("****" );  
    configure.setApi Secret ("**** ");  

   Llmllm =newSparkL lm(config);  

   HistoriesProm ptprompt =newHistoriesPrompt();  

   System.out .println ("您想 问什么 ?");  
   Scanner scanner= newScanner (System.in);  
   String userI nput=scanner.nextLine();  

  while (us erInput !=null ){  
      prompt.addMes sage (newHumanMessage (userI n put));  

      llm .chatStream (prompt, (contex t,response)->{  
          System.out.printLn (">>> > "+response.getMessage(). getContent());  
      });  

      userInpu t=scanner.nextLine();  
  }  
}   
```

### 函数 调用 示例  
#### 定義函數
```jav a  
publicclassWeatherUtil {  
   @Function Def(name =""get_the_ weather_info",description ="get theweatherinfo")  
   publicstaticStringgetWeatherInfo(  
       @Function Param(name = ""city",description =""the cityname")Stringname  
   ) {  
       //調用第三方 API獲取天氣信息  
       returnname +"的天氣是陰轉多雲。 ";  
   }  
}
```
#### 調用函數  
```java   
public staticvo idmain(String []args){   
    OpenAI LlmConfigconfig =newOpenAIL lmConfig();  
   config.set ApiKey ("sk- rts5N F6n********");  

   OpenAIL lmllm=newOpenAILm (config );  

   FunctionPromptprompt = newFunctionPrompt("今 天北京的天 气怎樣?",WeatherUtil.class);  
  FunctionResultResponseresponse =llm.chat (prompt);  

  Objectresult=response.getFunction Result();  
 System.out println (result);  
//输出："北京的 天气 是陰轉 多雲。 "  
}
```  

## ⚙️ Citation  
No citationprovided