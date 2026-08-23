# QA Bot — RAG-based PDF Question Answering App

A simple web app that answers questions about a PDF document. Upload a PDF, ask a question in plain English, and the bot retrieves the most relevant passages and generates an answer using an IBM watsonx.ai large language model.

Built with **LangChain**, **IBM watsonx.ai**, **ChromaDB**, and a **Gradio** front end.

## How it works (LangChain + RAG)

The app follows a standard Retrieval-Augmented Generation (RAG) pipeline, implemented entirely with LangChain components:

1. **Document loading** — `PyPDFLoader` (from `langchain_community`) reads the uploaded PDF and converts it into LangChain `Document` objects.
2. **Text splitting** — `RecursiveCharacterTextSplitter` breaks the document into overlapping ~1000-character chunks so they fit within the LLM's context window while preserving surrounding context.
3. **Embedding** — `WatsonxEmbeddings` (from `langchain_ibm`) converts each text chunk into a vector embedding using an IBM watsonx.ai embedding model.
4. **Vector storage** — The embeddings are stored in a `Chroma` vector database (`Chroma.from_documents`), enabling fast similarity search.
5. **Retrieval** — The vector store is exposed as a retriever (`vectordb.as_retriever()`), which finds the chunks most relevant to a user's query.
6. **Generation** — LangChain's `RetrievalQA` chain combines the retrieved chunks with the user's question and passes them to an IBM watsonx.ai LLM to generate a final answer ("stuff" chain type — all retrieved context is stuffed into a single prompt).
7. **Interface** — A `gradio.Interface` ties it all together: upload a PDF, type a question, get an answer.

## File structure

```
QA Bot/
├── qabot.py                 # Main app — designed to run in the IBM Skills Network lab environment
├── qabot_SkillsNetwork       # Standalone variant — run anywhere with your own watsonx.ai API key
├── my_env/                  # Local Python virtual environment (not committed)
└── .gradio/                 # Gradio runtime cache (not committed)
```

### `qabot.py` — Skills Network lab version

- Intended to run **inside the IBM Skills Network lab environment**, which automatically supplies watsonx.ai credentials and pre-installs pinned dependency versions — no manual API key setup required.
- Uses `WatsonxLLM` for generation and the `ibm/slate-125m-english-rtrvr` embedding model.
- Launches with `share=True`, producing a temporary public Gradio link (useful for the lab's peer-graded assignment).

### `qabot_SkillsNetwork` — standalone version

- A general-purpose variant meant to run **outside the lab**, on your own machine or environment.
- Uses `ChatWatsonx` for generation and the `ibm/granite-embedding-278m-multilingual` embedding model.
- **Requires your own IBM Cloud API key and watsonx.ai project ID**, since credentials aren't auto-injected outside the Skills Network sandbox.
- Runs locally only (no `share=True`).

Both files implement the same functions: `get_llm()`, `document_loader()`, `text_splitter()`, `watsonx_embedding()`, `vector_database()`, `retriever()`, and `retriever_qa()`.

## Requirements

```
gradio==4.44.0
ibm-watsonx-ai==1.1.2
langchain==0.2.11
langchain-community==0.2.10
langchain-ibm==0.1.11
chromadb==0.4.24
pypdf==4.3.1
pydantic==2.9.1
huggingface_hub==0.23.0
```

Install with:

```bash
pip install gradio==4.44.0 ibm-watsonx-ai==1.1.2 langchain==0.2.11 \
    langchain-community==0.2.10 langchain-ibm==0.1.11 chromadb==0.4.24 \
    pypdf==4.3.1 pydantic==2.9.1 huggingface_hub==0.23.0
```

## Setup & usage

**In the IBM Skills Network lab environment:**

```bash
python3.11 qabot.py
```

Credentials and the `project_id` are supplied automatically by the lab environment.

**Running standalone (`qabot_SkillsNetwork`):**

1. Set up an [IBM watsonx.ai](https://www.ibm.com/products/watsonx-ai) account and create a project.
2. Provide your IBM Cloud API key and project ID (e.g. as environment variables, or by editing the credentials in the script).
3. Run the app:

   ```bash
   python qabot_SkillsNetwork
   ```

Then open the local URL Gradio prints in your browser, upload a PDF, and ask a question — for example:

```
What is this paper talking about?
```
