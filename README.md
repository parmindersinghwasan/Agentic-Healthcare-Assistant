# 🏥 Agentic Healthcare Assistant
### Intelligent Healthcare Assistance Using LangGraph, Azure OpenAI, RAG & FAISS

An Agentic AI-powered healthcare assistant developed using **Python, LangGraph, Azure OpenAI, LangChain, FAISS, Hugging Face embeddings, and Streamlit**.

The application demonstrates how autonomous AI agents can coordinate multiple tools, retrieve relevant healthcare information, manage simulated patient records, and execute structured workflows through a conversational interface.

The project combines **LLM reasoning, tool calling, Retrieval-Augmented Generation (RAG), vector memory, and conditional workflow execution**.

---

## 🚀 Key Features

### 🤖 Agentic AI & LangGraph
- LangGraph-based agent orchestration
- Five specialized workflow nodes
- LLM-driven tool selection
- Conditional routing between nodes
- Multi-step tool execution
- Agent-tool execution loops
- Task planning and response summarization

### 🏥 Patient Record Management
- Retrieve patient medical history
- Search patients by name
- Create new patient records
- Update existing patient information
- Retrieve medications, allergies, and laboratory results
- Store clinical notes
- Access predefined doctor information

### 🧠 RAG & Vector Memory
- FAISS vector database
- Hugging Face sentence-transformer embeddings
- Semantic similarity search
- Medical PDF document ingestion
- Patient record retrieval
- Persistent vector storage
- Context-aware AI responses

### 🔌 Tool Calling & API Integration
- Nine healthcare-related tools integrated with LangGraph
- Azure OpenAI for LLM reasoning and tool selection
- SerpAPI integration for optional live medical information searches
- Modular architecture supporting additional external API integrations
- Extensible design for real-time doctor discovery and appointment services

### 💬 Streamlit Interface
- Interactive healthcare chatbot
- Patient ID selection
- Medical PDF uploads
- Conversation history within the active session
- Task plan visualization
- Tool execution result display

---

## 🧩 LangGraph Architecture

The application uses five interconnected nodes:

| Node | Responsibility |
|------|---------------|
| Retrieval | Retrieves relevant information from FAISS |
| Planner | Generates a task plan from the user query |
| Agent | Performs LLM reasoning and selects tools |
| Tools | Executes healthcare-related functions |
| Summarizer | Generates the final user-friendly response |

### Workflow

START → Retrieval → Planner → Agent

Agent → Tools → Agent (when tool execution is required)

Agent → Summarizer → END (when the response is ready)

The workflow uses conditional edges to dynamically route execution between the agent, tools, and summarizer.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| Python | Backend application development |
| LangGraph | Agent orchestration |
| LangChain | LLM and tool integration |
| Azure OpenAI | Large Language Model |
| FAISS | Vector similarity search |
| Hugging Face | Embedding generation |
| RAG | Knowledge retrieval |
| Streamlit | Interactive user interface |
| SerpAPI | Optional external medical search |
| JSON | Patient record storage when enabled |

---

## ⚙️ Integrated AI Tools

The assistant uses nine tools:

| Tool | Function |
|------|----------|
| get_patient_history | Retrieve patient medical history |
| search_patient_by_name | Search registered patients |
| create_patient_record | Create new patient records |
| book_appointment | Simulate specialist appointment booking |
| update_patient_record | Update patient information |
| list_all_patients | Retrieve registered patient lists |
| search_medical_info | Search medical information using SerpAPI |
| get_doctor_info | Retrieve predefined doctor details |
| add_patient_note | Add clinical notes to patient records |

These tools are connected to the language model using LangChain tool calling.

---

## 📚 RAG & Memory Architecture

The application implements Retrieval-Augmented Generation using FAISS and Hugging Face embeddings.

### Embedding Model

sentence-transformers/all-MiniLM-L6-v2

### Knowledge Sources

- Predefined medical documents
- Simulated patient records
- Patient notes
- Uploaded PDF reports

### Retrieval Process

1. Documents are loaded and divided into chunks.
2. Hugging Face converts text into embeddings.
3. FAISS indexes the embeddings.
4. User questions are converted into vectors.
5. Similar documents are retrieved.
6. Retrieved context is provided to Azure OpenAI.

The FAISS index supports local persistence for reuse across application sessions.

---

## 📁 Project Structure

- **app.py** - Streamlit user interface
- **graph.py** - LangGraph workflow orchestration
- **state.py** - Shared graph state
- **tools.py** - Healthcare tools and demonstration data
- **memory.py** - FAISS memory and document retrieval
- **prompts.py** - Agent and planner instructions
- **requirements.txt** - Python dependencies

---

## 💻 Installation & Setup

### 1. Clone the Repository

Clone the repository to your local computer.

### 2. Install Dependencies

Install the required Python packages using:

pip install -r requirements.txt

### 3. Configure Azure OpenAI

Set the following environment variables:

- AZURE_OPENAI_ENDPOINT
- API_KEY
- AZURE_API_VERSION
- AZURE_DEPLOYMENT_NAME

Optional medical search:

- SERPAPI_KEY

Never upload actual API credentials to GitHub.

### 4. Run the Application

streamlit run app.py

---

## 🚀 Future Enhancements

The modular architecture supports further expansion:

1. **Persistent Agent Memory:** Integrate LangGraph checkpointing and PostgreSQL for durable workflow and conversation state.
2. **Advanced Security:** Implement patient authentication, access controls, and patient-specific data retrieval.
3. **Real-Time Healthcare Integration:** Connect authorized doctor-directory and hospital scheduling APIs for verified contact information and appointment availability.

---

## 🎯 Project Highlights

This project demonstrates practical experience in:

- Designing agentic workflows using LangGraph
- Building AI agents with tool-calling capabilities
- Implementing RAG pipelines using FAISS
- Integrating Azure OpenAI with Python applications
- Creating embedding-based semantic retrieval
- Managing graph state and conditional execution
- Developing modular AI applications
- Building interactive Streamlit interfaces

---

## ⚠️ Disclaimer

This project is developed for educational and portfolio demonstration purposes using fictional patient data.

Appointment booking is simulated. Live medical searches require API configuration.

The application is not intended for clinical diagnosis or real-world healthcare decision-making without additional validation and security safeguards.

---

## 👨‍💻 Author

**Parminder Wasan**

Finance Operations Professional | AI & Automation Enthusiast

Combining 12 years of Finance Operations experience with practical skills in Agentic AI, LangGraph, Python, RAG, and intelligent automation.
