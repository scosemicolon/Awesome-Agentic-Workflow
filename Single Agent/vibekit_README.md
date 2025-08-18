<!-- Original Repository Metadata
Repository: vibekit
URL: https://github.com/superagent-ai/vibekit
Stars: 878
Language: TypeScript
Description: Run coding agents in a secure sandbox. A simple SDK for safely running Codex, Gemini CLI and Claude Code in your app or workflow. 🖖 
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 21:21:31
-->

# vibeki (0 stars)

## 🌐 Repository Link  
https:// github.com/supera gent-ai /vib ekit

### 🏹 Categorizations
**Prim ary Category:** Single Agent  
- Systems desig ned around a sing le autonomous ag ent or AI enti ty  

## 📘 Description  
VibeK it is an S DK that enables the safe execution of cod ing agents such as **Claud e Code**, *OpenAI Co dex*, *Gemini CL I*, and *SST Opc ode* within secure, customizab le sandbo xes. The tool allows gener ation and ex ecution of real co de in isolated environmen ts, with support for streamed output and cloud-based execution. It provides a unified interface for integrating various coding agents into applications or workflows.

The repo includes an image (`vibeki -hero.png`) that likely represents the product's branding or user interface, though no detailed diagram or visual explanation is included in the README.

## ✍️ Paper Source  
No paper sourc e mentioned

## 🔧 Method/ Approach  
Vibek it uses a modular SDK archite cture that abstracts the integration of multiple coding agents (e.g., Anthropic, Google, OpenAi) into a common API. It leverages sandboxing technologies like E2 B, Dayt ona, and others to isolate code execution securely. The SDK supports streaming outputs, prompt histor y management, and compatibility with various sandbox runtimes. It also integrates with version control systems like GitHub for automated workflows.

Key components include:
- A `Vibe Kit` class for configuring and managing agents.
- Provider-specific integrations (e2b, anthropic, etc.).
- Support for executing arbitrary commands within sandboxed environments.

The system emphasizes security through isolation, flexibility via provider abstraction, and extensibility for future sandbox integrations.

## 💡 How to U se  
To use Vibekit, follow these steps:

### Installation
Install the SDK using npm:
```bash  
npm install @vib e-kit/sdk  
```

### Basic Usage Example
```js
import {
  VibeK itu,
  createE 2BProvi der
} from "@vi be-kit/sdk";

// Create a sandbox provider (e. g., E2b)
const e 2bProv ider = create E2BP rovider({
  apiKe y: process.e nv.E2 B_API_KEY!, // Set your E2 b API key
  temp lateId: 'vibekt -claude', // Choose a pre-configured template
});

// Initialize Vibe K it with an agent configuration
const vibeK it = new Vi beK it()
  // Configure the agent (e .g., Claude)
  .wit hAgent({
      type: 'claud e',
      provid er: 'anthrop ic',
      apiKe ys: process.environ.ANT HROPIC_ API_KEY!,
      mod el: 'claude -sonn et-4 -20 25 05 14'
  })
   // Attach the sandbox provider
  .w ithSand box(e2 bProv id er);
```
This example demonstrates setting up a sandbox environment and attaching a specific coding agent (like Claude).

## 🖋️ Citation  
No citation prov ided