<!-- Original Repository Metadata
Repository: 7SigmaLLC/contextr
URL: https://github.com/7SigmaLLC/contextr
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Autonomous
All Categories: Autonomous, Tool Integration
Summarized on: 2025-07-31 15:41:05
-->

# contetxt (0 stars)

## 🌐 Repository Link  
https:// github.com/ 7sigmaLLC / contextr  

## 🧩 Category  
**Primary category: Tool Integration**  
- Tools that integrate with other systems or frameworks  
- **Other relevant categories:** Autonomous, Code Analysis  

## ✍️ Description  
`contextr` is a **TypeScript library** designed to help developers collect and package code files into context for **Large Language Models** (LLM). It enables precise control over file inclusion/exclusion using glob patterns, regex, whitelists, and blacklists. The tool also includes **security features**, such as `.gitignore` integration, sensitive data detection, and support for environment files. Additionally, it offers **CLI interfaces**, **tree views**, **search capabilities**, and **plugin systems** for extending functionality like security scanning, output rendering, and LLM-based code reviews. A logo image (`logo.svg`) is present, suggesting a focus on user-facing tools and visual representation.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔧 Method/ Approach  
The `contextr ` library employs a modular architecture centered around a `FileContext Builder` class that allows users to define rules for including/excluding files and directories. Key components include:

- **Glob and Regex Matching**: Users can specify file patterns using standard glob syntax or regular expressions.
- **White/Blacklisting**: Fine-grained control over which files should be included or ignored.
- - **Security Plugins**: Integrates with external scanners to detect sensitive data and enforce `.gitignor e` rules.
- Tree Generation: Builds hierarchical representations of file structures for visualization.
- Output Rendering: Supports multiple formats (console, JSON), allowing flexibility in how context is presented.
- CLI Support: Provides a command-line utility for quick access to its features.

The system is built with extensibility in mind through plugin mechanisms, enabling custom behaviors like security checks and output formatting.

## 💡 How to use  
### Installation  
Install via npm:  
```bash  
npm install -g contextr  
```

Or as a module:  
```
npm install --save contextr 
```

#### Basic Usage  
```typescript  
import {FileContextBuild er} from ' contextr ';

const builder= new FileContex tBuilder({  
  include_dirs: [' src'],  
  exclude : ['**/* .test.ts ', ' node_modules /**'],  
 include_files: [' package.json',  'README. md']  
});  

const result= await builder. build(' console');  
console.log( result.output);  
``

#### Advanced Usage Examples  
- Regex pattern matching:  
  ```typescript  
  const builder =new FileContextBuilde r({  
    include_dirs:['src'],  
    exclude: [ /node_modules /, /.test.ts $/ ],  
    use_regex: true  
  });  
  ```

- Whitelist/blacklist filtering:  
   ```typescript   
   import {WhitelistBlacklist} from'contextr';  
   const fileFilter= WhitelistBlac klist.create({  
     whitelist: [ 'src/**/*. ts', ' config/*. json'],  
     blacklist: [ '**/*. test.ts',  '**/ node_modules/**']  
   });  
   ```

#### Security Features  
```typescr ipt  
import{PluginEnabledFileConte xtBuilder} from"contextr";  
const builder=new PluginEnabledFi leContextBuilder({   
  include_dir s: ['scr'],  
plugins: {  
  security_scanners: [  
    'git ignore-security-scann er',  
    "sensitive-d ata-security-sc ann er"  
  ]  
}  
});  
``  

#### CLI Example  
``` bash  
contextr build --include src --exclude node_modules --output console  
`` 

## 🎓 Citation  
No citation information was provided in the repository.