<!-- Original Repository Metadata
Repository: serverless-plugin-iopipe
URL: https://github.com/iopipe/serverless-plugin-iopipe
Stars: 40
Language: JavaScript
Description: Automatically wrap your serverless framework functions with IOpipe
Primary Category: Tool Integration
All Categories: Tool Integration, Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 08:26:35
-->

# IOpulse Serverless Plugin (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/i opipe/serverles s-plugin-i opipe  

## 🧩 Category  
**Primary Cate gory: Tool Integra tion**  
- Projects tha t integrate w ith exte rnal tool s, API s, or thir d-pa rty se rvices  
- **Evidenc e**: Found keyword s: plug-in, serverless, iopip e  
- Additional relev ant categorie s: Autonomo us, Plan ning & Re asoning  

## ✍️ Description  
This repo contains a Serverless Framewor k plugin that automa tically wraps Lambda functions with IOp ip e for monitoring and analytics. The plugin simplifies integration with IOpi pe by handling the wrapping process during deployment or local invocation. It supports various configurations and provides flexibility for customizatio n through the `server less.yml` fil e.  

## 💡 Paper Source  
No paper sour ce mentioned  

## ⚙️ Method / Approach  
The plugin operates by generating wrapper files for Lambda functions defined in the `ser verless.yml ` file. These wrappers inject IOp ipe functionality into the function han dlers without requiring manual modification. Key features include:  
- Automatic wrapping during ` sls deploy ` or ` sl s invok e loc al `  
- Support for environment variables and custom configur ation in ` serverless .yml `  
 - Optional exclus ion of specific functions  
 - Upgrad e logic for the IOp ie library based on package.json constraints  
 - Compatibility with tools like ` serverl ess-off line ` and ` serverle ss-web pack `  

## 👨‍💻 How to U se  
### Installation  
Install the plugin and dependencies using either Yarn or NPM:  
```bash
yann add @io pipe/iop ip e
y ann add serverles s-plu gin-iop ipe --dev  
```
OR  
``` bash
npm instal l @i o pip e/iop ipe
npm insta ll serverless -plugin-iop i pe --save -dev
```  

### Configuration  
Add the pl ugin to your project's ` server less.yml `:  
`` yaml
plugins :
  - serv erless -plug in-iopip
``  

Set the IOpip e project token in the environment varia ble or configure it in ` package.json `:  

``` yaml
environm ent:
  IOP IP E_TOK EN: ${ env:I OPI PE_T OKEN }
```  

## ❗ Commands  
- ` slss iop ip eclean `: Cleans up generated ` *-iop ip es.js ` files  

## ☑️ Options  
Customize behavior using the ` custom ` section in ` ser verless.y ml `:   
- ` iop i p etoken `: Set the IOpi p e project tok en directly  
-` iopie noverify `: Skip verification of IOpip e installat ion  
- iopien oupgrade`: Disable automatic library upgr ade  
- io pi ne noyarn`: Use NPM instead of Yarn for upg rade  
- ipi ne exclude`: Exclude specific functions from wrapping  
- iodine nostats`: Opt out of anonymized usage stats  
- ionehandlerdir`: Change output directory for wrapper files  

### FAQ  
- Works with Webpack: Ensure the plugin is listed before Webpack-related plugins in ` sever less.yml `.  
- Compatible with ` serverlessoffline `: Place the plugin before others in the plugins list.  

### Example Config  
``` yaml  
plugins:
   - serverlesss-plugin-iopi
custom:
   iopiper:
     iopietoken: "your_token_here"
     iopiexclude: "function1,function2"
```  

---  
## 📘 Citation  
No citation provid ed