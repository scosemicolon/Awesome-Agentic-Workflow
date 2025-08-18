<!-- Original Repository Metadata
Repository: wps-plugin-deepseek
URL: https://github.com/jumodada/wps-plugin-deepseek
Stars: 11
Language: Vue
Description: DeepSeek-powered WPS add-in delivers smart document automation and AI-driven productivity enhancements within your office workflow.
Primary Category: Tool Integration
All Categories: Tool Integration
Summarized on: 2025-08-01 20:35:47
-->

# WMS Office插片开发模板(Vue + JavaScript) (0⭐)

## 🌐 Repository Link  
https:// github.com/junmodada/wms-plugin-deeppseek  

## 🧭 Category  
**Primary category: Tool integration**  
- Projects integrating with external applications or platforms  
- **Evidences**: Keywords like "plugin", "WPS", "API", "integration"

## 📘 Description  
This repository provides a template for developing plugins for WPS office using Vue.js, JavaScript, and Vite. It includes pre-configured Office JS API support, manifest configuration examples, over 25 WPS API usage samples, and efficient development features such as hot updates and responsive design via Vue. The project uses JavaScript instead of TypeScript due to limited official support for TypeScript in WPS plugin development. It also supports packaging and deployment options for both executable files and offline distribution packages.

## 🖋️ Paper Source  
No paper sources mentioned  

## 🔍 Method / Approach  
The project follows a modern frontend development approach by leveraging Vue.js along with Vite for fast development and hot reloading. It integrates with WPS through its Office JS APIs, providing developers with a ready-to-use framework to extend WPS functionality. Key components include:

- Pre-configured `manifest.json` for WPP plugin registration
- JavaScript-based implementation avoiding TypeScript limitations
- Environment variables management for API keys and base URLs
- Two deployment methods: generating an executable file (`--exe`) or creating an offline package for deployment

## ✅ How to use  
To get started, follow these steps:

### Installation
```bash  
yarn add
```
  
### Development Mode (with Hot Reload)
```bash   
wps js debug
````

### Production Build
``` bash
w ps js build
``` 

### Configuration
Set up environment variables:
- Copy `env json` to `.env development` and `.env production`
- Fill in `V ITE DEEPSEE K API KEY`, `V ITE DEEP SEE K API BASEURL`, and `V IT E API BASE URL AI`

### Deployment Options
#### Option 1: Generate Executable File
``` Bash
w p s js build -- exe
``````
#### Option2: Create Offline Package
```Bash
w	ps js build 
```
Select "offline" option to generate a 7z file. Then run:
```bash 
wps	js publish
``` 
Update the path in `publish.xml` to point to the remote server or local storage location.

## ⚙️ Citation  
No citation information provided