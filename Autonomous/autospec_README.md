<!-- Original Repository Metadata
Repository: autospec
URL: https://github.com/zachblume/autospec
Stars: 56
Language: TypeScript
Description: Autospec is an open-source AI agent that takes a web app URL and autonomously QAs it, and saves its passing specs as E2E test code
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 06:34:13
-->

# autospect (0 stars)

## 🌐 Repository Link  
https:// github.com/zackblume /autospec  

## 🧩 Category  
**Primary category: Single-Agent System**  
- Systems that operate through a single intelligent agent capable of performing tasks autonomously  
- Tools focused on automation, testing, and QA processes using AI agents  

## ✍️ Description  
Autospect is an open-source end-to_end (e_2_e) test-generation tool for web-based applications. It leverages vision and natural language processing (NLP) models to automatically explore and create commonsense-based test specifications. The system mimics human judgment by evaluating the UI output post-interaction to detect behavioral issues rather than relying solely on predefined regression checks. This enables immediate testing of new features without requiring extensive preconfiguration.

## 📘 Paper Source  
No paper sources or academic references are mentioned in the documentation.

## 🔧 Method/ Approach  
Autopspect operates by utilizing large language models (LLMs) such as GPT-4, Gemini, and Claude to generate test scenarios. These models analyze the UI of a web application, simulate user interactions, and produce test cases that reflect common user expectations. The generated tests are then executed using tools like Playwright to validate the behavior of the application. Key aspects include:

- **Vision Models**: For analyzing UI elements and their states.
- **Text Models**: To generate test descriptions and reasoning.
- A modular architecture that supports multiple LLMs via configurable API keys.
- Test execution and result logging with visual artifacts (HTML, PNG, video).

## 🛠️ How to use  
To get started with Autospect, follow these steps:

1. **Install the CLI Tool**:
   ```bash
   npm install -g autospeca
   ```

2. **Run Tests on a Web Application**:
    ```bash 
    npx auto specai -- url https:// todomvc. com /examples/react/dist/
    ```
    Replace the URL with the target web application. Provide your API key either via command line flags or environment variables.

3. **Environment Setup**:
     - Copy and configure the `.env` file:
        ```bash  
        mv .env. example .env  
        nano .env 
        ```
     - Set your API keys for supported models (GPT-3.5, Gemini Flash, etc.).

4. **Re-run Specific Tests**:
      After generating tests, you can rerun them using:
      ```bash   
      npx playwrighttest
      ```
      Ensure the `playwright.config.js` includes the `trajectory` directory in the `testDir`.

5. **Example Command with Options**:
       ```bash    
       npx autospcai --url http://example.com --model gpt-3-5 --spec-limit 5
       ```

## 🖋️ Citation  
No citation information or academic attribution details are provided in the repository.