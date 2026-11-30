# Medical Chatbot: RAG Q&A over a Medical Encyclopedia

A medical question-answering chatbot built with Retrieval-Augmented Generation (RAG). It retrieves passages from the Gale Encyclopedia of Medicine (Vol. 1, A-B) and asks a language model to answer from those passages in three sentences or fewer. The system prompt tells the model to say it does not know when the answer is not in the retrieved text. That reduces made-up answers but does not guarantee them.

This is a learning project and not a medical tool. Do not use it for medical decisions.

## Example questions

- What is Acromegaly and what causes it?
  
- What are the symptoms and treatment of Acne?
  
- What is the difference between Type 1 and Type 2 Diabetes?

## Architecture

```
PDF (Gale Encyclopedia of Medicine Vol. 1, A-B)

        |
        v

[DirectoryLoader + PyPDFLoader]       load all PDF pages

        |
        v

[filter_to_minimal_docs]              keep only source and page content

        |
        v

[RecursiveCharacterTextSplitter]      chunk_size=500 characters, chunk_overlap=20

        |
        v

[HuggingFace embeddings]              sentence-transformers/all-MiniLM-L6-v2 (384 dimensions)

        |
        v

[Pinecone serverless index]           "medical-chatbot", cosine, AWS us-east-1

        |

 user question (Flask chat UI)

        |
        v

[Similarity retriever]                top 3 chunks (k=3)

        |
        v

[ChatGroq: openai/gpt-oss-20b]        answers from the retrieved context
        |
        v

[Flask chat UI]
```

## Tech stack

| Layer | Technology |

| --- | --- |

| LLM | Groq API, `openai/gpt-oss-20b` |

| Embeddings | `sentence-transformers/all-MiniLM-L6-v2` |

| Vector store | Pinecone serverless (AWS `us-east-1`, cosine, 384 dimensions) |

| RAG framework | LangChain 0.3 |

| Backend | Flask |

| Frontend | HTML, CSS, jQuery (Bootstrap) |

| Knowledge base | Gale Encyclopedia of Medicine Vol. 1 (A-B) |

| Optional launcher | Streamlit (starts Flask and shows the chat UI) |

| Container | Docker (PyTorch 2.5.1, CUDA 12.1 base image) |

## Project structure

```
Medical-Chatbot-with-LLMs-LangChain-Pinecone-Flask--Streamlit/

├── app.py              # Flask app and RAG chain

├── store_index.py      # one-time script: load PDF, embed, upload to Pinecone

├── streamlit.py        # Streamlit launcher, starts Flask and serves the chat UI

├── setup.py

├── requirements.txt

├── Dockerfile

├── src/

│   ├── helper.py       # PDF loader, text splitter, embeddings

│   └── prompt.py       # system prompt

├── data/               # the encyclopedia PDF

├── templates/chat.html # chat UI

├── static/style.css

├── research/trials.ipynb  # experiments

└── screenshots/
```

## Setup

Prerequisites: Python 3.10+, a Pinecone account (free tier works) and a Groq API key.

1. Clone the repository:
   ```bash
   git clone https://github.com/7BeshoyArnest/Medical-Chatbot-with-LLMs-LangChain-Pinecone-Flask--Streamlit.git
   cd Medical-Chatbot-with-LLMs-LangChain-Pinecone-Flask--Streamlit
   ```
2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Create a `.env` file in the project root:
   ```env
   PINECONE_API_KEY=your_pinecone_api_key
   GROQ_API_KEY=your_groq_api_key
   ```
4. Build the Pinecone index once. It loads the PDF, splits it, embeds the chunks and uploads them:
   ```bash
   python store_index.py
   ```
5. Run the app:
   ```bash
   python app.py
   ```
   The app listens on port 5001 by default (set the `PORT` environment variable to change it). Open http://localhost:5001.

Optional: run the Streamlit launcher instead. It starts Flask in the background and shows the chat page. It reads the API keys from Streamlit secrets (`.streamlit/secrets.toml` or the Streamlit Cloud secrets page):
```bash
streamlit run streamlit.py
```

## Docker

```bash
docker build -t medical-chatbot .
docker run -p 5000:5000 \
  -e PORT=5000 \
  -e PINECONE_API_KEY=your_key \
  -e GROQ_API_KEY=your_key \
  medical-chatbot
```

The image exposes port 5000, so pass `PORT=5000` as shown. The index must already exist in Pinecone (step 4 above).

## How it works

1. Indexing (`store_index.py`): the PDF is loaded page by page, metadata is reduced to the source path, and the text is split into chunks of 500 characters with 20 characters of overlap. Each chunk is embedded with `all-MiniLM-L6-v2` and stored in a Pinecone serverless index.
   
2. Retrieval (`app.py`): each question is embedded with the same model and the 3 most similar chunks are fetched by cosine similarity.
   
3. Generation (`app.py`): the chunks go into the system prompt and `ChatGroq` answers in at most three sentences. If the context does not contain the answer, the prompt asks the model to say it does not know.

## Design notes

- `filter_to_minimal_docs` keeps only the source path in each chunk's metadata, which avoids Pinecone upload errors from non-string metadata.
  
- Chunk size 500 / overlap 20 characters keeps most short encyclopedia definitions inside one chunk.
  
- `k=3` keeps the prompt short.
  
- Groq is used for fast inference.

## Limitations

- The knowledge base is one volume (A-B) of the encyclopedia, so most medical topics are not covered.
- No evaluation of answer quality has been run.
