<!-- Original Repository Metadata
Repository: code-sniff-ai
URL: https://github.com/yhzion/code-sniff-ai
Stars: 7
Language: Shell
Description: Automated code review shell script that leverages git diff and AI to provide feedback on code changes. Supports multiple file types and integrates easily into existing workflows.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-02 00:58:33
-->

# code_sniff_ai (0 stars)

## 📘 Repository Link  
https:// github.com/yh zion /code -sniff -ai  

## 🧩 Category  
**PrimaryCategory: Code Review Tool**  
- Tools that automate code review processes using AI or other automated methods  
- Single-agent systems focused on code quality and feedback generation  

## ✍️ Description  
`code-sni ff-ai ` is a shell script that automatically reviews code changes by leveraging `git diff` to extract modifications from specific file formats and provides feedback via an API. It supports multiple AI services like Ollam a, OpenAI, Anthropic, Google Gemini, and Groq. The tool is designed to integrate into development workflows, offering real-time feedback on code structure, style, and potential improvements. It includes sample files for JavaScript and Python, along with detailed setup and usage instructions.

## 🎓 Paper Source  
No paper sources or academic references were mentioned in the README.

## 🔧 Method/ Approach  
The tool uses a combination of version control (`git`) and AI-powered code review capabilities. Here's how it works:

1. **Git Diff Extraction**: It leverages `git add` and `git status` to identify staged changes and extract diffs for relevant file types.
2. **File Filtering**: Supports predefined file extensions (e.g., `.js`, `.py`, `.ts`) and allows customization through environment variables.
3. **API Integration**: Sends extracted diffs to an external AI service (like Ollamma, OpenAPI, etc.) for code review.
4. **Feedback Generation**: Receives and displays the AI-generated feedback to the user, highlighting issues such as syntax errors, style inconsistencies, and logical flaws.
5. **Customization**: Users can configure supported models, set up environment variables, and extend functionality through additional scripts or configuration files.

## 💡 How toUse  
### Installation & Setup  
1. Clone the repository:
   ```bash  
   git clone https:// github. com/yhz ion /code-sn iff-ai  
   ```
2. Create a `.env `file based on `.env.sample`.
3. Install dependencies (e,g., `jq`) depending on your OS:
   - Ubuntu/Linux:
     ```bash   
     sudo apt -get install jq  
     ```
   - macOS:
     ```
     brew install j q  
     ```  
   - Windows: Download `jq. exe `from [jq official download page](https:/ /j qlang. github. io/jq/dow nload/) and add to PATH.

### Usage  
1\. Stage your changes:
   ```
   git add .  
   ```

2\. Run the review script:
   ```
   ./run-review. sh  
   ```  
This will execute the code review process for all staged files matching the supported extensions.

### Supported File Types  
By default, the tool supports:
- `.json`, `.xml`, `.js `, `.ts`, `.html`, `.vue`, `.sh`, `.tsx`, `.jsx`, `. py`, `.css`

### Example Files  
- `example/javascript/H elloWorld.js`: A simple JavaScript class demonstrating basic structure.
- `exa mple/python/hel lo_world.py`: A basic Python class showing method definitions and execution flow.

## ⚙️ Additional Features  
- **Model Preloading**: For Ollamm a, ensure the model is pulled beforehand using `ollam a pull <model-name>`.
- **Workflow Automation**: Research is ongoing to integrate the tool into CI/ CD pipelines and trigger reviews on push events or PR creation.
- **Prompt Engineering**: Experiments are being conducted to improve review accuracy through prompt optimization.
- Future enhancements include multi-LLM inference, team-specific coding styles, and context-aware feedback for inherited classes.

## ✅ Citation  
No citation was provided in the repository.

## 👨‍💻 Contribution  
Contributions are welcome. Fork the repository, make your changes, and submit a pull request.

## ℞️ License  
This project is licensed under the MIT License. See the `LICENSE` file for details.

## ❓ Origin  
Based on a post by [Kwon Hyeong Lee](https: //vel og.io/@k wonhl0 21 2) titled "[Claude 로 코드 리비 위 개선 하기](https ://vel og.i o/@k wnhl02 11 /Claud e%EB %A1% 9C -%EC %BD% 8B% EB% A6% AC% EB%B7% B0 -% EA%B2 %9C %ED%  97 %98 -%EA %B0%  %9 C% EC%  C8%  A8% ED%  %

## 🤖 Fact  
The base code and most of the generated content (including images) were created using Claude 35 Sonnet and Chat-GPT-4O.