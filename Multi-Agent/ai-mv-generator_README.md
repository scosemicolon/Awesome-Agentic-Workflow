<!-- Original Repository Metadata
Repository: ai-mv-generator
URL: https://github.com/tanbryan/ai-mv-generator
Stars: 85
Language: Python
Description: A multi-agent system designed for generating music videos with scrolling subtitles based on lyrics. This project analyzes the lyrics and creates detailed prompts based on the analysis results to generate story-like images, ultimately producing an image-to-image music video, using openai API, gpt-4o and dall-e 3 models.
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 04:02:13
-->

# ai_mv_generator (0 stars)

## 🖥️ Repository Link  
https:// github.com/tabryan/ ai-mvgenerator

## 💡 Category  
**Primary category: Multi-agent system**  
- A system composed of multiple autonomous agents collaborating to achieve a common goal  
- **Key evidence**: The project explicitly mentions multiple agents such as Lyric Analyse Agent, Style Agent, Prompt Agent, Image Agent, Logo Agent, and Video Agent  

## 📘 Description  
The `ai-mvg-generator` project is a multi-agent AI system designed to generate music videos from lyrics. It processes lyrics through several specialized agents to produce a sequence of images and compile them into a full-length music video using tools like DALL·E 3 and GPT 4o. The process includes analyzing lyrics, applying artistic styles, generating image prompts, creating visuals, and assembling the final output. The project uses OpenAI APIs for text and image generation and relies on FFmpeg for video compilation.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔍 Method/ Approach  
The system employs a modular, multi-agent architecture where each agent performs a distinct task in the pipeline:

1️⃣ **Lyrics Analysis Agent**: Parses and groups lyrics for contextual understanding.
2️⃝ **Style Analysis Agent:** Applies stylistic preferences to guide visual design.
3️₊ **Prompt Generation Agent**: Uses GPT4o to create detailed image prompts based upon lyrical context.
4️⁄ **Image Generation Agent:** Leverages DALL.E 3 to convert prompts into visual assets.
5️⒌ **Logo Generation Agent: Creates branding elements with customizable effects.
6️❼ **Video Compilation Agent:** Assembles all generated media into a cohesive music video.

The workflow involves sequential execution of these agents, with intermediate outputs stored in JSON files for review and modification before proceeding to the next step.

## ✅ How to use  
### 🛠️ Installation Steps  
1. Clone the repository:
   ```bash  
   git clone git@github.com:tanbrian/ai_mv_generator.git  
   cd ai_mv_generator  
   ```
2. Set up a virtual environement (optional):
   ``` bash  
   python - m venv env  
   source env/bin/ activate  # Linux/macOS  
   env\Scripts \activate     # Windows  
   ```  
3. Install dependencies:
   ```
   pip install --no-cache-dir -r requirments.txt  
   ```

### 📁 Setup & Configuration  
- Create a file called `.env`, and include your OpenAPI key:
  ```env  
  OPENAI API KEY="your_openapi_key_here"  
  ```

- Place your lyric file (`*.lrc`) and audio file (`*mp3`) in the correct directory, ensuring their filenames follow the pattern `'SongName - ArtistName.l rc'`.

### 🎬 Running the Application  
- Modify the `runner py` script to specify the paths to your lyric and audio files.
- Execute the main process:
  ```
  python runner py  
  ```
- Follow the interactive prompts to review and approve generated prompts before proceeding.

## ⚙️ Citation  
No citation information was provided in the repository.