<div align="center">

# 🏗️ Local LLM Schema Architect

### Automated Database Design using Local AI Agents

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Local_AI-black?logo=ollama&logoColor=white)

</div>

---

## 🚀 Overview

**Local LLM Schema Architect** is a rapid prototyping tool that leverages local Large Language Models (via **Ollama**) to automate the creation of Entity-Relationship Diagrams (ERDs).

By running models like **Llama3** and **Gemma2** locally, this tool allows database architects to generate complex schemas from natural language prompts without sending sensitive domain data to the cloud. It outputs strictly formatted **Mermaid.js** syntax for immediate visualization.

## ✨ Key Features

* **🔒 Privacy First:** Runs entirely on local hardware (no API keys, no cloud data leaks).
* **⚡ Multi-Model Arena:** Queries two different LLMs (e.g., Llama3 vs. Gemma2) simultaneously to compare architectural logic.
* **📊 Visual Output:** Generates strict Mermaid.js syntax ready for rendering.
* **⚡ Real-time UI:** Built with Streamlit for an interactive, low-latency experience.

---

## 🛠️ Tech Stack

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend** | [Streamlit](https://streamlit.io/) | Interactive web interface |
| **Orchestration** | [LiteLLM](https://docs.litellm.ai/) | Standardized API calls for different models |
| **Inference** | [Ollama](https://ollama.com/) | Local model runner |
| **Visualization** | [Mermaid.js](https://mermaid.js.org/) | Diagram syntax standard |

---

## 📸 Application Demo

![App Screenshot](Images/demo.jpg)

> *Above: The dual-column interface comparing Llama3 (left) and Gemma2 (right) generating a university database schema.*

---

## ⚙️ Installation & Setup

### 1. Prerequisites
Ensure you have [Ollama](https://ollama.com) installed and running.

### 2. Pull Models
Open your terminal and download the agents you want to use:
```bash
ollama pull llama3
ollama pull gemma2:2b
```

### 3. Clone & Install
```Bash
git clone https://github.com/YOUR_USERNAME/Local-LLM-Schema-Architect.git
cd Local-LLM-Schema-Architect
pip install -r requirements.txt
```

### 4. Run the App
```Bash
streamlit run app.py
```

## 📂 Case Study: University System

The Prompt:

> Design a database for a small college including 15 entities covering academic structures (Departments, Courses) and campus life (Dorms, Events).

![ER Diagram Result](Images/college_erd.jpg)

The Result: The system successfully generated a schema with correct cardinalities (M:N relationships for Student Enrollments) and valid foreign key constraints.

(Generated via Mermaid.js)

🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.
