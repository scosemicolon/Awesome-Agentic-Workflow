<!-- Original Repository Metadata
Repository: Multi_Agent_Conversational_Chat
URL: https://github.com/prathameshparit/Multi_Agent_Conversational_Chat
Stars: 6
Language: Jupyter Notebook
Description: A Typeform-inspired Chat Feature with Chat Agents for Engaging Data Collection, Powered by AutoGen and Langchain. Includes REST API Integration for Messaging Systems.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Tool Integration, Hybrid
Summarized on: 2025-08-02 02:33:57
-->

# Replications of TypeForm-like Chat Features with Multi-Agent Conversational System for Data Collection (0⭐)

## 🌐 Repository Link  
https://gh.io/prathrameshpari/Multi-Agent-Conversational-Chat  

## 🧩 Category  
**Primary category: Planning and Reasoning**  
- Systems designed to simulate human-like reasoning, persuasion, and structured data gathering  
- **Other relevant categories:** Hybrid, Reflective, Adaptive  

## ✍️ Description  
This project replicates a Typeform-style chat interface using multiple chat agents to engage and persuade users to voluntarily share personal information. The system collects data such as name, email, phone number, address, date of birth, and education level through a series of well-structured conversations. The collected data is validated, formatted, and exported to a CSV using Python's pandas library. Optional extensions include integrating REST APIs for external use in messaging platforms.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔍 Method / Approach  
The project employs a multi-agent conversational framework where different agents perform distinct roles in the interaction process:

1️⃣ **Chat Agent Roles**:
   * **Persuasion Agent**: Encourages users to provide necessary information.
   * * **Verification Agent**: Validates the accuracy of user inputs.
   **Formatting Agent**: Structures the final output for storage.

2️₣ **Conversation Design**:
A structured dialogue flow guides users through the data collection process, ensuring smooth transitions between agents while maintaining a natural and engaging tone.

3️⃝ **Model Utilization**:
Large language models (LLMs) are leveraged to generate realistic and persuasive dialogues, with fine-tuning applied to match the desired tone and behavior.

4️⁄ **Data Handling**:
User input is processed, validated, and formatted using Python libraries like Pandas for CSV export.

5️⒌ **Extensibility**:
The system supports optional REST API integration via Flask and ngrok, enabling deployment and remote access.

## 💡 How to use  
### Prerequisites  
Ensure you have the following installed:
- Python 3.x
- Jupyter Notebooks (for running the Colab environment)
- Required Python packages: `pandas`, `flask`, `ngrok`

### Steps to Run  
1. Access the [Colab Notebook](https//colab.research.google.com/drive/d/1oKjxvZbGzYwJqVrFQlWdE6sDfHmRgNtP?usp=sharing) from the repository.
2. Execute the notebook cells sequentially to initialize the chat environment, define conversation logic and data handling.
3. Interact with the agents within the notebook to collect and validate user information.
4. Upon completion, the data will automatically be saved to a file named `"user_info.xlsx"`.

### Optional: REST Integration  
1️. Install required dependencies:  
```bash
pip install flask flask-ngrok pandas
```
2️. Modify your Python script by adding Flask routes and ngrokd configuration.
3️. Run the server and deploy via ngrok for public access.

### Example Command for Running the Script  
```python
from flask import Flask, request, jsonify
app = Flask(__name__)

@app.route('/chat', methods=['POST'])
def chat():
    # Implement chat logic here
    return jsonify({"response": "Hello!"})

if __name__ == '__main__':
    app.run(debug=True)
```

## 🎓 Citation  
No citation information was provided in the repository.