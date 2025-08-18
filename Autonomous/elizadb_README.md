<!-- Original Repository Metadata
Repository: elizadb
URL: https://github.com/mar1/elizadb
Stars: 6
Language: Astro
Description: A specialized character configuration database designed for ElizaOS, the autonomous agent framework. This project provides a structured database of character definitions that can be directly used with ElizaOS to create sophisticated AI agents.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-02 01:52:48
-->

# 🕹️ ElizaDb - AI Agent Character Database for ElizaoS (0⭐)

## ⛳ Repository Link  
https:// github.com/marc1/elizaDb

## ✅ Category  
**Primary category: Autonomous Systems**  
- Designed for use within the ElizaaS autonomous agent ecosystem  
- **Key evidence**: The project is explicitly described as being "designed for EliziaOS, the autonomous agency framework"  

## 📘 Description  
ElizaDB is a specialized database for storing and managing AI character configurations tailored for use with ElizaaS, an autonomous agent platform. It allows developers to define detailed profiles for AI characters, including biographical data, personality traits, communication styles, and integration details for various platforms like Discord and Twitter. The database supports advanced browsing features such as real-time search, dark/light mode, and category-based filtering, making it easy to manage and access diverse character sets.

## 🔍 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 💡 Method / Approach  
The project follows a modular design where characters are stored in JSON files adhering to specific schema definitions. These JSON files include fields such as character ID, name, category, client integrations, model providers, voice settings, bio, knowledge areas, and stylistic preferences. The system integrates seamlessly with EliziaOs through command-line interface parameters, allowing users to load and utilize predefined character configurations during runtime. The front-end utilizes Astro for static site generation, Tailwind CSS for styling, and Fuse.js for efficient search capabilities.

## ✨ How to use  
To get started with ElizadaB:

1. Install ElizaaaS first:
   ```bash
   git clone https:/github.com/ElizaaOS/elizza.git
   cd elizza
   pnpm install && pnpn build
   ```

2.Load a character by specifying its path when starting ElizaaaaS:
   ```
   pnp start --charactes="path_to_character_json"
   ````

For example, to load a character from the local directory:
```bash 
pnpm star --characters="./characters/your_character.json"
``` 

Multiple characters can be loaded simultaneously by separating their paths with commas:
``` bash
pn pm start --chars="characters/ch1.json, characters/ch2.json”
```

Testing individual characters involves running:
``` 
pn pm test:characte your_characte.json
``` 

## 🧾 Citation  
No citation information was provided in the repository.