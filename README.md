# 📊 LLM Cloud Benchmark – Latency & Cost Across Context Window Sizes

This project benchmarks cloud-based large language models (LLMs) — GPT-4o-mini, GPT-3.5-turbo-mini, and Claude 3 Haiku — evaluating their **latency** and **cost** across different context window sizes (1k, 2k, 4k, 16k, 32k, 64k tokens).

It also compares performance when the models are called via:
- Direct API requests
- LangChain
- Langfuse workflows (only for GPT-4o-mini)

---

## 🧪 Tech Stack

- Python 3.10+
- Jupyter Notebook
- [OpenAI API](https://platform.openai.com/)
- [Anthropic Claude API](https://console.anthropic.com/)
- [LangChain](https://www.langchain.com/)
- [Langfuse](https://langfuse.com/)
- Pandas, Matplotlib

---

## 🚀 Installation

1. **Clone the repository:**

```bash
git clone https://github.com/evertonaleixo/llm-context-study.git
cd llm-context-study
```

2. **Create a virtual environment:**

```bash
python -m venv venv
```

3. **Activate the virtual environment:**

- **Linux/macOS:**
```bash
source venv/bin/activate
```

- **Windows:**
```powershell
venv\Scripts\activate
```

4. **Install the dependencies:**

```bash
pip install -r requirements.txt
```

---

## 🔐 API Keys Configuration

Create a `.env` file in the project root with your credentials:

```
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
LANGFUSE_PUBLIC_KEY=pk-lf-...
LANGFUSE_SECRET_KEY=sk-lf-...
```

Alternatively, you can set these environment variables interactively inside the notebook using `getpass`.

---

## ▶️ Running the Benchmark

Launch the notebook:

```bash
jupyter notebook benchmark_llm_cloud.ipynb
```

Follow the steps inside the notebook to run tests and collect results.

---

## 📈 Summary Results


Not yet implemented.

---

## 📄 License

This project is licensed under the MIT License. Feel free to use, modify, and contribute.

---
