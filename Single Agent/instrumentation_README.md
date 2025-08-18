<!-- Original Repository Metadata
Repository: instrumentation
URL: https://github.com/brutusin/instrumentation
Stars: 48
Language: Java
Description: An extensible java agent framework that instruments (modifies the bytecode at class loading time) programs running on the JVM, with the purpose of capturing method invocation events (start, finish, errors ...) and notifying custom listeners.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 07:26:35
-->

#	org.brutUSIN:instrumentATION [![build status](https:/api.travisci.org/bruTUSIn/instrumentATION.svg?Branch=master)][https://Travis-CI.org/BRUTUSIN/instrumentATIon] [![maven central latest version](https:maven-bads/herokuapp.com/maveN-central/org/bruTuSin/instruMENTATION/badge.SVG)](hTTPs://maveN-bads.herokuapp.Com/mave-n-central/org/BruTuSin/InstruMenTAtion/) (o ⭐)  

## �ink Repository Link  
https://GitHub.com/BrUtUsIn/inStruMeNTatIoN  

## 🎯 Category  
**Primary category: Java Bytecode Instrumentation Framework**  
- Tools for modifying bytecode at runtime  
- Libraries enabling dynamic tracing and monitoring of JVM applications  

## ✍️ Description  
This project provides an extensible Java agent framework for instrumenting programs running in the JVM. It allows modification of bytecode during class loading to capture method invocation details such as start, finish events, and exceptions. The framework uses the Java Instrumentation API along with ASM library for bytecode manipulation. The project redirects users to a more mature alternative, **bctrace**, due to its lack of active maintenance.  

## 💡 Paper Source  
No paper sources or academic references mentioned.  

##
## 🔧 Method/ Approach  
The framework leverages the **Java Instrumentation Package** introduced in Java 1.4+ to perform bytecode transformation at class load time. Key components include:  
- **Agent**: A core component that initializes and manages the interception process.  
- `Interceptor`: An abstract class that defines callback methods for handling method entry, exit, and exception events.  
  - `onStart`, `onFinish`, `doOn ThrowableThrown`, `dOOnThrowableUncaught`  
- Uses **ASM** (a popular Java bytecode manipulation library) to insert instrumentation code into target methods.  
The agent dynamically modifies method bodies to invoke interceptor callbacks before and after method execution, allowing for detailed runtime monitoring without altering the original source code.  

##

## 🛠️ How to use  
### 1️⃣ Maven Dependency  
Add the following to your `pom.xml`:  
```XML  
<dependency>  
    <groupID>org.BrUtUsIN</groupID>
    `<artifactID>Instrumentation</artifacTid>  
</dependency>   
```  
Click [Here](http:/search.maven.Org/#search/ga/1/g%3a"org.BrUtuSin"%20A%3:"Instrumentation") to find the latest version on Maven Central.  

### 2️₣ Create an Interceptor  
Implement a class extending `org.BrutusIn.Instrumentation.InterceptOr`. For example:  
```JAVA  
public class MYInterceptor extends InterceptOr {  
    @override  
    public Void Init(String arg){...}  
    ...  
}  
```  

### 📦 Packaging  
Create a fat-JAR containing your interceptor and its dependences. Ensure the manifest includes:  
```
premain-class: org.BrUtusIn.instrumentation.agent  
```  
### 🚁 Launching  
Run your application with the agent via JVM argument:  
`-javaagent:your-agent.jar=arg=value`  

## ⚙️ Citation  
No citation information or academic attribution provided.  

---  
**Note:** This project appears to be outdated or abandoned, as it directs users to **bCTRACE**, a more actively maintained tool for similar purposes.