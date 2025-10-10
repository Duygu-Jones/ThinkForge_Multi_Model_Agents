# 🤖 GAIA Multi-Modal AI Agent

https://huggingface.co/spaces/DuyguJones/ThinkForge_GAIA/tree/main

A sophisticated AI agent built to tackle the GAIA benchmark challenge - capable of multi-step reasoning, tool orchestration, and handling various data modalities. This project demonstrates advanced agent architecture using LangGraph, and custom tools.

## 🌟 What is GAIA?

GAIA (General AI Assistant) is a benchmark designed to evaluate AI assistants on real-world tasks requiring:
- Complex multi-step reasoning
- Multi-modal understanding (text, images, documents)
- Web browsing and real-time information retrieval
- Proficient tool usage and orchestration

### Why GAIA Matters

While humans achieve ~92% success rate on GAIA tasks, even GPT-4 with plugins only achieves ~15%. This significant gap highlights current AI limitations and provides a rigorous benchmark for evaluating progress toward truly general-purpose AI assistants.

## 🎯 Project Goals & Objectives

This project aims to:
- Build an autonomous agent capable of solving complex GAIA benchmark tasks
- Demonstrate effective tool orchestration and multi-step reasoning
- Implement state-of-the-art agent architectures using LangGraph
- Create reusable tools for various AI applications
- Provide insights into building production-ready AI agents

## 🛠️ Tech stack:
- Vector DB: Supabase with pgvector
- Search: Tavily API, Wikipedia, Arxiv
- LLM: Qwen (+ groq, openai, deepseek)
- Embeddings: HuggingFace all-mpnet-base-v2
- Agent Framework: LangGraph, LangChain, LangSmith (monitoring)
- Techniques: Chain of Thought, Tool Coordination
- Multi-modal processing (image/audio/documents)
- Deployment: Hugging Face Spaces/Gradio

## 📚 Custom Tools Developed:
- SearchTools: Web search, Wiki search, ArXiv search, similarity search
- MathTools: Basic arithmetic, modulus, power, square root operations
- CodeTools: Multi-language executor (Python, Bash, SQL, C, Java)
- DocsTools: File reader, downloader, dataframe analyzer, OCR extractor
- ImageTools: Image analysis, transformation, drawing, generation

## 🎯 Key capabilities developed:
- Multi-step reasoning & complex query understanding
- Web browsing & real-time information retrieval
- Image analysis & OCR extraction
- Audio transcription & processing & YouTube video analysis
- Multi-modal file handling (PDF, Excel, CSV)
- Code execution (Python, Bash, SQL, C, Java)
- Database queries & vector similarity search
- Mathematical calculations
- Wikipedia & ArXiv paper search
- Document summarization & data extraction
- Chain of Thought reasoning implementation
- Local testing & evaluation scripts for GAIA benchmarks

## 🚀 Key Takeaways

From this project, you'll learn:
- building real world AI agents
- sharpening prompt engineering & tool calling skills,
- simply seeing how far you can push today’s open source LLM stack
to dive in, experiment, and share your learnings.

*Main goal wasn't about earning a certificate, but understanding real-world agent requirements and developing my skills through open source contributions and challenging projects.*

## 📦 Project Structure

```
├── agents/
│   ├── __init__.py
│   └── agent.py          # Main agent logic with LangGraph
├── tools/
│   ├── __init__.py
│   ├── searchtools.py    # Web, Wiki, ArXiv search
│   ├── mathtools.py      # Mathematical operations
│   ├── codetools.py      # Multi-language code execution
│   ├── docstools.py      # Document processing & OCR
│   └── imagetools.py     # Image analysis & manipulation
├── data/
│   └── metadata.jsonl    # GAIA test questions
├── app.py                # Gradio interface
├── system_prompt.txt     # Agent system instructions
├── test_agent.py         # Local testing script
├── requirements.txt      # Dependencies
└── .env                  # API keys (not in repo)
└── .venv                 # Python environment
```

You can try the agent in action on my [Hugging Face Space](hhttps://huggingface.co/spaces/DuyguJones/ThinkForge_GAIA/tree/main) - no installation required!

## 🚀 Getting Started

### 1. Environment Setup
Create a `.env` file in the project root and add your API keys:

```env
GROQ_API_KEY=your_groq_api_key
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
SUPABASE_URL=your_supabase_url
SUPABASE_SERVICE_KEY=your_supabase_key
HUGGINGFACEHUB_API_TOKEN=your_hf_token
```

### 2. Dependencies Installation
Install required packages:

```bash
pip install -r requirements.txt
```

### 3. Running the Application
- Launch the Gradio interface:
```bash
python app.py
```
- Open your browser at `http://localhost:7860`

### 4. Testing the Agent
```bash
python test_agent.py
```

## 🙏 Acknowledgments

- GAIA benchmark creators for the challenge framework
- Hugging Face for hosting and infrastructure
- OpenAI, Anthropic, and other model providers
- The open-source AI community

*Huge thanks to the Hugging Face team for an incredibly hands-on program!
Many thanks to all the great people behind this course: Thomas Simonini, Sergio Paniego Blanco, Joffrey THOMAS, Ben Burtenshaw and many more! Thanks also to the wonderful community on Discord.*


## 🌱 About Me

I'm Duygu Jones, a Data Scientist with a passion for LLMs and AI applications.

♻️ Connect with me:
- **LinkedIn**: [linkedin.com/in/duygujones](https://linkedin.com/in/duygujones)
- **Kaggle**: [kaggle.com/duygujones](https://kaggle.com/duygujones)
- **GitHub**: [github.com/Duygu-Jones](https://github.com/Duygu-Jones)
- **Medium**: [medium.com/@duygujones](https://medium.com/@duygujones)
- **HuggingFace**: [huggingface.co/DuyguJones](https://huggingface.co/DuyguJones)

💫 If you find this repository helpful, please give it a ⭐ star!

## 📜 License

This repository is licensed under the MIT License. See the LICENSE file for details.

---
**Note**: This is an educational project built as part of the Hugging Face AI Agents Course Unit 4 Use Case.