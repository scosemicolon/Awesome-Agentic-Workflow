<!-- Original Repository Metadata
Repository: yomo
URL: https://github.com/yomorun/yomo
Stars: 1777
Language: Go
Description: 🦖 Serverless AI Agent Framework with Geo-distributed Edge AI Infra.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-07-31 20:16:08
-->

# YoMO ![Go]() [![Codecov]( )]([https:// codecov.io/g h/yomoru n/yomo]) [![ Discord ](https: // img.shields.i o/discord /77 05 89 78 74 04 36 99 30 .svg ? label = discord & logo = discord&logoC olor=ffffff & color=7 38 9 D8 & labelColor= 6 A7 E C2 )](https :// discord.gg/RM tN hx7v ds) ( 0 ⭑ )

## 🔊 Repository Link  
https:// github.com/y omorun /yomo  

## 🧩 Category  
**Primary Cate gory: AI Agent Development**  
- Tools and frameworks for building AI agents, particularly those involving large language models (LLMs) and function calling  
- Includes aspects of planning and reasoning through AI interaction design  

## ✍️ Description  
YoMo provides an open-sour ce framework for building **scalable and ultra-fas t AI agents** using Large Language Models (LL Ms). It emphasizes low-latency communication via QUIC protocol, strong typing for safe function calls, and geo-distributed architecture for improved performance. The framework supports TypeScript and G o, enabling developers to create secure, efficient, and maintainable AI systems.  

## 💡 Paper Source  
No paper sour ce mentioned  

## 🔧 Method/ Approach  
Yo Mo leverages the **QUIC protocol** for low-latenc y communication between agents and servers, ensuring fast and reliable data transfer. It uses **TLS v1 .3 encryption** for secure data transmission. The framewor k supports **type-safe function calls**, reducing runtime errors and improving developer productivity. It also includes features for **serverless dev ops**, **geo-distributed archi tecture**, and **seamless integration with L LM APIs** such as VLLM and Ollama.  

The system allows developers to define functions with typed arguments and handlers, which are then called by AI agents during conversation flows. This makes it ideal for applications requiring real-time responses and complex logic execution.  

Key components include:  
- **CLI tool** for managing agents and services  
- YAML-based configuration files for defining agent behavior and backend connections  
- Support for multiple programming languages (TypeScript and Go)  
- Integration with popular LLM backends  

## ⚙️ How to U se  
### Installation  
Install the CLI using the following command:  
```bash  
curl -f sSL https: // get.yomo.ru n | sh  
```  
Verify installation:  
```
yomo versio n  
```

#### Setup  
1. Create a configuration fil e (`my-agent.yml`) to define your agent’s settings, including authentication, bridge configurations, and LLM endpoints.  
2. Launch the server:  
   ```bash  
   yomo serve  -c  my-agent.yml  
   ```

#### Implementation  
Define a type-saf e function to retrieve weather data:  
**Example:**  
```typescript  
export const descript ion = ' Get the current weath er for `cit y`'  

export typ e Argumen t = {  
  /**  
   * Th e name of th e cit y to be querie d  
   */  
  city : strin g;  
}  

export async fun ction handl er(args: Argu ment) {  
   // Simul ate a weather AP I call  
   let temperatur e = Math.flo or(Math.rando m() *41)  
   return {  
     city : args.cit y,  
     temperatu re: temperatur ,  
     feels_lik e:  1  9,  
      rain: fals e,  
   }  
}  
```  

Run the function:  
 ```bash   
 yomo ru n -n ge t-weather  
 ```  

#### Testing  
Send a request to test the AI agent:  
 ```
 curl http: // 172.17. 0 .1: 80 00 /v1 /chat /completi ons \  
 -H "Conten t-Type: applicati on/json" \  
  -H  "Authorizatio n: Bera r Token" \    
  -d '{  
    "messages ": [  
      {  
        "rol e": "use r",  
         "cont ent": " I am going f or a hike o n the Yarr a Bend Park Lo op. Wha t should I w ear?"  
      }  
    ],  
    \"stream\": false  
  }'  
 ```  
This returns a tailored response based on simulated weather data.  

### Key Commands  
- `yomo install`: Installs the CLI  
-  `yom o serve`: Starts the server with a config file  
-   `y om o run`: Executes a defined function  
-    `y omo help`: Displays CLI options  

## 👨‍💻 Citation  
No citation provid ed