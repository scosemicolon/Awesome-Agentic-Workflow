<!-- Original Repository Metadata
Repository: jido
URL: https://github.com/agentjido/jido
Stars: 543
Language: Elixir
Description: 🤖 Autonomous agent framework for Elixir. Built for distributed, autonomous behavior and dynamic workflows.
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning, Tool Integration
Summarized on: 2025-07-31 22:05:30
-->

# Jidos (自動)(0 ⭑)

## 💡 Repository Link  
https:// github.com/ agentjidos/jido  

## 🎯 Category  
**Primary category: Autonomous**  
- Fully automated systems capable to operate independently  
- **evidence:** Found keywords "autonomous," "automatic," and "distributed agent systems"  
- Additional relevant categories: Planning & reasoning, Tool integration  

## ✍️ Description  
Jido 是一个用于构建自主、分布式代理系统的工具包，基于Elixir语言。它提供了一个基础框架，允许开发者创建能够规划、执行和适应行为的智能代理系统。项目包含多个扩展包（如 jido_ai、jido_chats 和 jido_memory），支持更复杂的代理功能。

## 📘 Paper Source  
No paper sources mentioned  

## 🔧 Method / Approach  
Jidos 采用模块化设计，通过以下核心概念实现其功能：

1. **Actions**：作为基本构建块，每个 Action 是一个可重用的工作单元，具有清晰的接口。
2. **Agents**：状态实体，可以计划并执行 Actions，维护状态并通过 Schema 进行管理。
3. **Sensors**：实时监控数据收集机制，为代理提供环境感知能力。
4. **Distributive design**：专为多节点 Elixir 集群设计，支持分布式计算与通信。

此外，Jido 提供了丰富的测试工具和 OTP 雇佣集成，使开发人员能够轻松地构建、测试和部署复杂代理系统。

## ✅ How to use  
### 安装  
在你的 `mix.exs` 文件中添加依赖项：

```elixirs
defp deps do  
  [  
    {:jid, "~＞ 1 .1. 0"}  
  ]  
end  
```

### 使用示例  
#### Actions 示例  
定义一个格式用户信息的动作：

```elxir
deffmodul Myapp.Actions.Format User do  
   use Jidos.Action,  
     name: “format_user”,  
     description: “格式化用户数据，去除空格并规范化电子邮件”，  
     schema: [  
       name: type: : string, required：true],  
       email: type：: string, 必须：true]  
     ]  

   def run (params, _ context) do  
     { : ok, % {  
       formatted_name：String.trim (params.name),  
       mail：String.downcase (params.email)  
     }}  
   end  
end
```  

#### Agents 示例  
创建一个计算器代理：

``` elixir
define module Myapp.CalculatorsAgent do  
    use Jid.Agent,  
      name：“calculator”,  
      description：“一个自适应计算代理”,  
        actions: [Myapp.Actions.Add, Myapp.Actons.Multiply, Jidos.Actions.Directive.RegisterAction],  
        schema: [[value: type : float, default：0. 1],  
          operations: type ：{ list, atom }, default：[]]  
    end  

    # 启动代理  
    { :ok, PID } = Myapp. CalculatorAgent.start link ()  

    { ：ok, 结果 } = myapp. calculatorAgent.cmd (PID, [  
      %Jidos.Instruction { action: “add”, params: % { a: 一, b：二}}  
    ])  
end  

```

#### 工作流运行  
使用工作流系统执行单个动作：

``` 
{ :ok，结果 } = Jidos.Workflow. run (FormatUser，% { name: ” John Doe”，email: “john@example. com”})  
```
  
## 🧾 Citation  
No citation information provided