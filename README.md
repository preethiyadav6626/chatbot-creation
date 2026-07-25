# 🤖 LangGraph Chatbot with Ollama (Llama 3.1)

A simple AI chatbot built using **LangGraph**, **LangChain**, and **Ollama**. This project demonstrates how to create a graph-based conversational AI workflow using the **Llama 3.1** large language model running locally.

---

## 📖 Description

This project demonstrates the fundamentals of building an AI chatbot using **LangGraph** and **LangChain**. The chatbot processes user input through a **StateGraph**, sends the request to the **Llama 3.1** model via **Ollama**, and returns an AI-generated response.

The application runs entirely on your local machine, making it a great starting point for learning **Generative AI**, **LLMs**, and **graph-based AI workflows**.

---

## 🚀 Features

- 🤖 AI chatbot powered by Llama 3.1
- 🔗 Built using LangGraph and LangChain
- 💻 Runs locally with Ollama
- 🧠 Graph-based workflow using StateGraph
- 💬 Interactive command-line interface
- 📦 Beginner-friendly Generative AI project
- ⚡ Easily extendable with memory, RAG, and tools

---

## 🛠️ Technologies Used

- Python 3
- LangGraph
- LangChain
- LangChain-Ollama
- Ollama
- Llama 3.1

---

## 📂 Project Structure

```text
langgraph-chatbot/
│
├── chatbot.py          # Main chatbot application
├── README.md           # Project documentation
└── requirements.txt    # Project dependencies (Optional)
```

---

## ⚙️ How It Works

1. The user enters a message in the terminal.
2. The message is stored in the chatbot's state.
3. LangGraph sends the state to the chatbot node.
4. The chatbot invokes the Llama 3.1 model through Ollama.
5. The model generates a response.
6. The response is added to the conversation history.
7. The chatbot displays the response to the user.
8. The conversation continues until the user types `exit`, `quit`, or `q`.

---

## ▶️ Installation

### Clone the repository

```bash
git clone https://github.com/your-username/langgraph-chatbot.git
cd langgraph-chatbot
```

### Install dependencies

```bash
pip install --upgrade langchain langchain-community langgraph
pip install langchain-ollama
```

### Install Ollama

Download Ollama from:

https://ollama.com/download

### Pull the Llama 3.1 model

```bash
ollama pull llama3.1
```

### Start Ollama

```bash
ollama serve
```

### Run the chatbot

```bash
python chatbot.py
```

---

## 💬 Example

```text
User: Hello!

Assistant:
Hello! How can I help you today?
```

---

## 📚 Concepts Covered

- LangGraph
- StateGraph
- LangChain
- Ollama
- Local Large Language Models (LLMs)
- AI Chatbots
- Conversation State Management
- Graph-Based Workflows

---

## 🎯 Learning Outcomes

- Build a chatbot using LangGraph
- Understand graph-based AI workflows
- Integrate Ollama with LangChain
- Run Llama 3.1 locally
- Manage conversation state
- Learn the basics of Generative AI applications

---

## 🔮 Future Improvements

- Add conversation memory
- Integrate Retrieval-Augmented Generation (RAG)
- Connect external tools and APIs
- Add web search functionality
- Build a Streamlit or Gradio web interface
- Support PDF question answering
- Add voice input and speech output
- Implement multi-agent workflows

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork this repository, improve the project, and submit a pull request.

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 👩‍💻 Author

**Preethi Yadav**

If you found this project helpful, consider giving it a ⭐ on GitHub!
