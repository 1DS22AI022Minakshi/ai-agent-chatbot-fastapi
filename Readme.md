
# AI Agent Chatbot with FastAPI and Streamlit

A powerful AI chatbot integrating **OpenAI**, **Groq**, and **Tavily** APIs.  
The project features a **FastAPI backend** for AI logic and a **Streamlit frontend** for user interaction.

---

## Project Structure

```
ai-agent-chatbot-with-fastapi/
├── ai_agent.py        # Main AI agent logic (OpenAI, Groq, Tavily)
├── backend.py         # FastAPI backend server
├── frontend.py        # Streamlit frontend UI
├── store_index.py     # Build/update vector/store indexes
├── requirements.txt   # Python dependencies
├── .gitignore         # Ignores venv, .env, etc.
└── .env               # API keys (not tracked)
```

---

## Setup Instructions

### 1. Clone the repository
```bash
git clone https://github.com/1DS22AI022Minakshi/ai-agent-chatbot-fastapi.git
cd ai-agent-chatbot-with-fastapi
```

### 2. Create a virtual environment
```bash
python -m venv venv
.\venv\Scripts\Activate.ps1  # Windows PowerShell
# or
source venv/bin/activate        # macOS/Linux
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
pip install python-dotenv
```

### 4. Configure API Keys
Create a `.env` file in the root:

```
OPENAI_API_KEY=your_openai_key_here
GROQ_API_KEY=your_groq_key_here
TAVILY_API_KEY=your_tavily_key_here
```

*Important: `.env` is in `.gitignore` to keep keys secure.*

---

## Running the Project

### Option 1: Separate terminals
1. Start backend:
```bash
python backend.py
```
2. Start frontend:
```bash
streamlit run frontend.py
```

### Option 2: Using run.ps1 (one command)
```powershell
.\run.ps1
```
This launches both backend and frontend automatically with environment variables loaded.

---

## Usage
1. Open your browser:
   - Frontend: `http://localhost:8501`
   - Backend: `http://127.0.0.1:9999`  
2. Interact with the AI agent through the Streamlit frontend.

---

## Notes
- Ensure API keys are valid.
- Backend must be running for the frontend to function.
- API keys are securely loaded from `.env` or environment variables.

---

## Dependencies
- Python 3.10+
- FastAPI
- Streamlit
- python-dotenv
- langchain, langchain_groq, langchain_openai
