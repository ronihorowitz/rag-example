# RAG chatbot over a store policy, with Supabase as the vector store

A complete retrieval-augmented generation (RAG) example for the agents course. A LangGraph chatbot answers customer questions from the 15-page store policy of **Brightloop Electronics**, an invented electronics store, and cites the pages it used. The chunks and their embeddings live in **Supabase** (Postgres with the pgvector extension).

The pipeline is split into two notebooks, as in real systems: index once, answer many times.

| Notebook | Open | What it does |
|---|---|---|
| `1-index-store-policy.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ronihorowitz/rag-example/blob/main/1-index-store-policy.ipynb) | Creates the vector table in Supabase, then download → load → split → embed → save, and a test search. |
| `2-rag-chatbot.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ronihorowitz/rag-example/blob/main/2-rag-chatbot.ipynb) | Connects to the same table and runs a Gradio chatbot whose model searches the policy with a tool. |

## What's in notebook 1 (indexing)

1. **Create the vector table:** runs SQL from Colab with `psycopg`.
   - Enables pgvector.
   - Creates the `policy_chunks` table (`content`, `metadata`, `embedding vector(1536)`) and its HNSW index.
   - Turns on Row Level Security.
   - Creates the search function `match_policy_chunks`.
2. **Download** the PDF from this repository.
3. **Load** it with `PyPDFLoader`: one `Document` per page, with page metadata.
4. **Split** it with `RecursiveCharacterTextSplitter` (1000 characters, 150 overlap).
5. **Embed** with OpenAI's `text-embedding-3-small` (1536 numbers per chunk).
6. **Save** the chunks to Supabase with LangChain's `SupabaseVectorStore`.
7. **Test a search:** the closest chunks for two questions, with their pages and similarity scores.

## What's in notebook 2 (answering)

1. **Connect** to the existing index, using the same embedding model.
2. **The retrieval tool:** `search_store_policy` returns the top 4 chunks, each labelled with its page.
3. **The graph:** a `chatbot` node, a `ToolNode`, `tools_condition` and an in-memory checkpointer. The system message tells the model to answer only from the retrieved passages and cite pages.
4. **Draw the graph** as a Mermaid diagram.
5. **Try it without the interface:** a question that needs more than one rule ("I opened my drone 10 days ago, can I still return it and is there a fee?").
6. **Web chat:** Gradio, with each search shown as a collapsible note listing the query and the pages found.

## Running it

1. Create a free project at [supabase.com](https://supabase.com) and note the database password.
2. Add these Colab secrets (key icon in the left sidebar) and enable notebook access for each:

   | Secret | Where to find it | Used by |
   |---|---|---|
   | `OPENAI_API_KEY` | Your OpenAI account | Both notebooks |
   | `SUPABASE_URL` | Dashboard → **Connect**, `https://<project-ref>.supabase.co` | Both notebooks |
   | `SUPABASE_SERVICE_ROLE_KEY` | **Project Settings → API Keys**, the secret key | Both notebooks |
   | `SUPABASE_DB_URL` | Dashboard → **Connect** → **Session pooler** string, with your password filled in | Notebook 1 |

   Use the session pooler string, not the direct connection: the direct address is IPv6-only and Colab has no IPv6. The secret key and the DB URL give full access to your database. Never print or share them.
3. Run notebook 1 once, then notebook 2.

To open a notebook from GitHub in Colab, use the badges above, or **File → Open notebook → GitHub**, enter `ronihorowitz/rag-example`, and choose the notebook.

## Files

- `1-index-store-policy.ipynb`, `2-rag-chatbot.ipynb`: the Colab notebooks (outputs cleared).
- `data/brightloop-store-policy.pdf`: the policy document (15 pages).
- `data/brightloop-store-policy.html`: its source. To regenerate the PDF, run headless Chrome with `--headless --no-pdf-header-footer --print-to-pdf=<pdf> <html>`.
- `prompts/`: the prompts that build each notebook.
- `AGENTS.md`: guidelines for coding agents working on this repository (`CLAUDE.md` points to it).

Brightloop Electronics, its address, phone numbers and the `brightloop.example` domain are invented for teaching.
