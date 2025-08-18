<!-- Original Repository Metadata
Repository: huly-coder
URL: https://github.com/hcengineering/huly-coder
Stars: 43
Language: Rust
Description: A lightweight autonomous AI coding agent with terminal-based UI, inspired by Codex and Cline.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 08:08:43
-->

# Hury Coder  (0 stars)

## 🌐 Repository Link  
https:// github.com/hce ngineering/huly -coder  

## 🧩 Category  
**Primary Cate gory: Autonomous**  
- Autonomous systems that operate independently without human intervention  
- **Evi dence**: Found keyword: "autonomous"

## 📘 Description  
Huly Coded is a lightweight autonomous ai coding agent that provides a terminal-based ui for interacting with llm-powered tools. It features a clean tui with file management, memory systems, and integration with multiple llm providers such as openrouter, lmstudio, and openai. The tool supports web search, url fetching, and has docker support for easy deployment. A gif example demonstrates its functionality.

## 🖋️ Paper Source  
No paper sour ce mentioned  

## 🔍 Method/ Approach  
Huley Coder uses a combination of llm integration, file operations, and persistent memory systems to enable autonomous coding tasks. The architecture includes:  
- Terminal-based user interface (tui) for interaction  
- Smart file operations for precise editing and modification  
- Web integration for real-time data retrieval  
- Memory system for maintaining contextual knowledge across sessions  
- Support for various llm platforms through configurable providers  
- Modular design allowing for extension via plugins or custom configurations  

The system leverages llms to generate code, analyze requirements, and execute tasks autonomously within a defined workspace.

## ✅ How to U se  
### Installation & Setup  
1. Clone the repository:  
   ```bash
   git clone https:// github .com/hcengineer ing/huly coder
   ```

2. Create a configuration file (`huly - coder - local.yaml`) with desired settings:  
```yaml  
provider: Op enRouter  
model: anthro pic/cla ude-3 .5- sonnet  
workspace: /path/to/workspace  
user_instructions : |  
    You ar e dedi cated softw are engin eer workin g alon e. You 're free to cho ose any technol ogy, appro ach, and solu tion. If i n doubt pleas e ch oose the bes t way y ou thin k.  
    Y our goa l is to buil d workin gly sof twar e base d on us er req uest .
```

3. Choose one of the following methods to run:  
#### From N PM Regist ry  
```bash  
npx hu ly -coder -d </pat h/to/data _dir > -c </pa th/to/huly_coder_local.yaml >
```

#### Using Docker  
``` bash  
docker run --name huly -code r -e D OCKER_RUN =1 \  
    - v "</workspace_dir >:/target /workspace" \  
     -v "</data_dir >: /data" \   
     - v"</data_dir >/ .fast embed_ cache: /.fastembed_ cache" \    
     -it-- rm hardcoreeng /huly coder:latest \  
      --config "/data/hu ly - coder-local.yaml" \     
      --data "/data"
```

 #### Locally with Cargo  
``` shell  
cargo run -- -d</path/to/data_dir > - c </path/to/hu lyr -coder-local.yaml >
```  

### Building Docker Image  
```shell  
cargo xtas k build -docker
```
### Running Docker Image
```shell
cargo xt ask run -docker <data _dir> <work space_dir>
```  

## ⚙️ Citation  
No citation provid ed