# AI Chatbot – GenAI Application

An AI-powered chatbot application built using **FastAPI, LangGraph, Streamlit, and Large Language Models (LLMs)**. This application allows users to interact with AI agents, customize system prompts, select different AI models, and enable web search capabilities.

## 🚀 Features

- **Multiple LLM Providers:** Supports Groq and OpenAI.
- **Model Selection:** Choose from available AI models.
- **Custom System Prompts:** Define the behavior and personality of your AI agent.
- **Web Search Integration:** Enable web search for information retrieval.
- **LangGraph Agent:** Uses LangGraph to create AI agents with tool-calling capabilities.
- **FastAPI Backend:** Handles API requests and AI agent execution.
- **Streamlit Frontend:** Provides a simple and interactive user interface.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| FastAPI | Backend API development |
| LangGraph | AI agent workflow management |
| LangChain | LLM and tool integration |
| Streamlit | Interactive frontend |
| Groq | LLM provider |
| OpenAI | LLM provider |
| DuckDuckGo Search | Web search integration |

## 📁 Project Structure

```text
AI-Chatbot-GENAI-Application/
│
├── ai_agent.py
├── backend.py
├── frontend.py
├── Pipfile
├── Pipfile.lock
├── requirements.txt
├── Readme.md
├── .gitignore
└── AI Chatbot–GenAI Application (Production Ready).pdf
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/ayush61900/AI-Chatbot-GENAI-Application.git
```

### 2. Navigate to the Project Directory

```bash
cd AI-Chatbot-GENAI-Application
```

### 3. Create a Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

Using requirements.txt:

```bash
pip install -r requirements.txt
```

Alternatively, using Pipenv:

```bash
pip install pipenv
pipenv install
pipenv shell
```

### 5. Configure Environment Variables

Create a `.env` file in the root directory.

Add your API keys:

```env
GROQ_API_KEY=your_groq_api_key
OPENAI_API_KEY=your_openai_api_key
```

Get your API keys:

- Groq: https://console.groq.com/keys
- OpenAI: https://platform.openai.com/api-keys

**Important:** Never upload your `.env` file or expose API keys on GitHub.

## ▶️ Running the Application

The application uses two separate processes.

### Start the FastAPI Backend

Open the first terminal:

```bash
python backend.py
```

Backend API:

```text
http://127.0.0.1:9999
```

### Start the Streamlit Frontend

Open a second terminal:

```bash
streamlit run frontend.py
```

The application will open in your browser.

## 💡 How to Use

1. Start the FastAPI backend and Streamlit frontend.
2. Select your preferred LLM provider (Groq or OpenAI).
3. Choose an available AI model.
4. Enter a custom system prompt to define your AI agent.
5. Enable web search if required.
6. Enter your query.
7. Click **Ask Agent!** to receive the AI-generated response.

## 🔐 Security

- API keys are stored in environment variables.
- `.env` is excluded using `.gitignore`.
- Never commit credentials, tokens, or private configuration files.

## 🎯 Future Improvements

- Chat history and conversation management.
- Support for additional LLM providers.
- File upload and document-based question answering.
- Improved user interface and response streaming.
- User authentication and session management.
- Deployment using cloud platforms.

## 👨‍💻 Author

**Ayush Padwekar**

GitHub: https://github.com/ayush61900

---

⭐ If you find this project useful, consider giving it a star!

**Built with Python, FastAPI, LangGraph, and Generative AI.**