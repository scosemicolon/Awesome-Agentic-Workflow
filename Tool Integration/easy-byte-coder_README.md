<!-- Original Repository Metadata
Repository: easy-byte-coder
URL: https://github.com/ymm-tech/easy-byte-coder
Stars: 139
Language: Java
Description: Easy-byte-coder is a non-invasive bytecode injection framework based on JVM. Java application developers can implement bytecode injection quickly, without caring about the underlying instrument principle and implementation details. Easy-byte-coder provides AOP ability in the form of plugin. Static waving (Agent) and dynamic waving (Attach) make plugin development easy.
Primary Category: Tool Integration
All Categories: Tool Integration
Summarized on: 2025-08-01 01:54:13
-->

# Easy<byte>-coder (0⭐)

## 🌐 Repository Link  
https:// github.com/ymm-tech/ease-byte-cod

## ✅ Category  
**PrimaryCategory: ToolIntegration**  
- Projects integrating with externaltools, APIs or third-partyservices  
- ** Evidence:** Found keywords:"plugin", "Agent", "Attach", "bytecode injection"

## 📘 Description  
Easy-byte coder is a JVM-based bytecode injectionframework designed to enableJava application developers to perform bytecode manipulation through plugins without needing to understand the underlying instrumentation principles. It supports both static (Agent) and dynamic (Attach) modes for plugin development. The framework allows modification of method behaviors via pointcuts such as `Before`, `After`, `Catch`, `Body`, and `LocalVariables`. It also features class isolation, resource management, and SPI-based plugin loading. The project includes documentation in Chinese and a WIKI manual, along with screenshots illustrating the injection process.

## 🧾 Paper Source  
No paper sources mentioned.

## 🔍 Method / Approach  
Easy<byte>-Coder operates using a combination of **JVM bytecode manipulation**, **Aspect-Oriented Programming (AOP)**, and **SPI (Service Provider Interface)** for plugin loading.

- **Bytecode Injection**: Uses JVM's instrument API to inject bytecode into running processes (Attach mode) or at startup (Agent mode).
- **Pointcut Mechanism**: Developers define pointcuts (e.g., `Before` or `After`) to specify where modifications occur within methods.
- **Class Isolation**: Different class loaders ensure separation between application classesand Easy-byte-Coder’s own classes.
- *Resource Management*: Provides access to application-specific class loaders via `ResourceObjectPool`.
- **Plugin Architecture**: Leverages Java SPI to dynamically load plugins, abstracting away the complexity of bytecode manipulation.

## 💡 How toUse  
### Installation & Setup  
Ensure `JAVA_HOME` is set for Attach mode. For Agent mode, no special configuration is required.

#### Attach Mode  
```bash
java - Xbootclasspath /a:$JAVA_ HOME/lib/tools .jar -jarbootstrap.jar
```  
Then select the target process to attach to.

#### Agent Mode  
Start the JVM with the `-javaagent` flag:  
```shell
-javaagent :/Users/x ujie/work/ ymm/jar /agent.jar =plugins= systemtime.jar 
```

### Usage Examples  
- Inject custom logic before a method executes:  
  ```java
  @Before("execution(* com.example.MyClass.myMethod())")
  public void myAdvice() {
      // Custom logic here
  }
  ```

- Uninstall injected changes via HTTP request:  
   ```
   http://1 27 .0 .0. 1: 80 89 /server ?uninstall 
   ```

## 🖋️ Citation  
No citationprovided.