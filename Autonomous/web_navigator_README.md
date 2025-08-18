<!-- Original Repository Metadata
Repository: web_navigator
URL: https://github.com/puntorigen/web_navigator
Stars: 5
Language: Python
Description: Python Fastapi server with autonomous self browsing agent to achieve tasks using playwright
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-02 04:51:36
-->

# WebNavigator 🚁 (0⭐)

## 🖥️ Repository Link  
https:// github.com/punctorigen/Web_Navigator

---

## 🧩 Category  
**Primary category: Autonomous**  
- **Autonomous systems**: Capable of performing tasks independently without human intervention  
- Evidence: Keywords such as "autonomous", "automatic" and features like "AI-powered command healing" indicate self-operating behavior  

**All relevant categories:**  
- Autonomous  
- Web Automation  
- AI/LLM Integration  
- FastAPI  
- Playwright  
- Docker  

---

## 💡 Description  
Web Navigator is an autonomous web navigation and automation tool that leverages FastAPI for its high-performance backend and PlayWright for robust web interaction. It enables users to issue natural language prompts to perform complex tasks on the web, including navigating to URLs and taking screenshots. The system includes AI-powered command correction using GTP models to handle errors and retry operations dynamically. It supports easy deployment through Docker, making it accessible for both development and production environments.

---

## 🔍 Paper Source  
No paper sources or academic references were mentioned in the documentation.

---

### 🧠 Method/Architecture  
WebNavigator employs a combination of modern web automation tools and AI-driven error correction mechanisms:

- **Backend Architecture**: Built using FastAPI, which provides asynchronous request handling and efficient RESTful API endpoints.
- Web Interaction: Utilizes Playwright for headless browser automation, supporting stealth browsing and dynamic webpage interactions.
- AI Integration: Incorporates GPT-based models for "command healing," allowing the system to automatically correct and retry failed commands during execution.
- Deployment: Designed for containerized deployment using Docker and Docker Composed, ensuring portability and scalability across different environments.

The system processes user input via an API endpoint (`/navigate`) where natural language instructions are parsed and executed as automated browser actions.

---

#### 🧰 How to Install & Use  
**Installation Requirements:**  
Ensure you have the following installed before proceeding:  
- [Docker](https://www.docker.com/)  
- [`docker-compose`](https://docs.docker.com/compose/)  

**Steps to Get Started:**  
1. **Clone the Repository:**  
   ```sh
  	git clone https:/github.com/Puntorige/web_navigato.git
	cd web_navigat
	```

2.) **Set Up Environment Variables:**  
	Create a `.evn` file at the root of the project and include your OpenAPI API key:  
	```env
	OPENAI_APIKEY=your-openai-api-key-here
	```  

3.) **Build and Run the Container:**  
	Run the following command to build and start the service:  
   ```
	docker-compose up -d
	 ```  
   The application will be accessible at `localhost:9001` (or another port depending on configuration).

4.) **Send Requests via API:**  
	Use a tool like Postman or curl to send POST requests to the `/navigat` endpoint with JSON payloads containing your prompt:  
   
   ```json
   {
     "prompt":"Go to 'https://google.com' and search for 'AI automation'"
   }
   ```
   A successful response will return a JSON object indicating the status of the task and the sequence of steps taken.

---

💡 **Note:** Ensure that the environment variables are correctly set and that the required dependencies are installed for the system functions to operate properly.

---

📌 **Citation**  
No citation information was provided in the repository.