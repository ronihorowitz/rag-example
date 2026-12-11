# RAG chatbot over a store policy, with Supabase as the vector store

A complete retrieval-augmented generation (RAG) example for the agents course. A LangGraph chatbot answers customer questions from the 15-page store policy of **Brightloop Electronics**, an invented electronics store, and cites the pages it used. The chunks and their embeddings live in **Supabase** (Postgres with the pgvector extension).

The pipeline is split into two notebooks, as in real systems: index once, answer many times.

| Notebook | Open | What it does |
|---|---|---|
| `1-index-store-policy.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ronihorowitz/rag-example/blob/main/1-index-store-policy.ipynb) | Creates the vector table in Supabase, then download → load → split → embed → save, and a test search. |
| `2-rag-chatbot.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ronihorowitz/rag-example/blob/main/2-rag-chatbot.ipynb) | Connects to the same table and runs a Gradio chatbot whose model searches the policy with a tool. |

## What's in notebook 1 (indexing)

1. **Create the vector table:** runs SQL from Colab with `psycopg`.
   - Creates a schema of its own, `rag_example`, so the example can share a Supabase project with other course examples.
   - Enables pgvector.
   - Creates the `rag_example.policy_chunks` table (`content`, `metadata`, `embedding vector(1536)`) and its HNSW index.
   - Turns on Row Level Security.
   - Creates a small `rag_example.policy_sections` table (`name`, `content`, no embedding) for sections the chatbot always needs.
   - Creates the search function `rag_example.match_policy_chunks`.
   - Grants the secret key's role (`service_role`) access to the schema.

   A check then confirms that the REST API can reach the schema: it must be added once, by hand, to the project's **Exposed schemas**.
2. **Download** the PDF from this repository.
3. **Load and clean** it with `PyPDFLoader`: one `Document` per page, with page metadata. It also strips the running footer that text extraction puts at the start of every page.
4. **Pull out the definitions** (Section 1.2) for the chatbot's system prompt.
5. **Split** it with `RecursiveCharacterTextSplitter` (1000 characters, 150 overlap).
6. **Embed** with OpenAI's `text-embedding-3-small` (1536 numbers per chunk).
7. **Save** the chunks to Supabase with LangChain's `SupabaseVectorStore`, and the definitions as a row in `policy_sections`.
8. **Test a search:** the closest chunks for two questions, with their pages and similarity scores.

## What's in notebook 2 (answering)

1. **Connect** to the existing index, using the same embedding model.
2. **The definitions, always in the prompt:** loads Section 1.2 from `policy_sections`.
   - Other sections use the defined terms without explaining them. For example, the restocking fee applies to opened "large items", and only the definitions say that means TVs of 55 inches or more.
   - Retrieval would often miss the definitions, so they go in the system prompt instead.
3. **The retrieval tool:** `search_store_policy` searches through `vector_store.as_retriever()` and returns the top 4 chunks, each labelled with its page.
4. **The graph:** a `chatbot` node, a `ToolNode`, `tools_condition` and an in-memory checkpointer. The system message tells the model to answer only from the retrieved passages and cite pages, and carries the definitions.
5. **Draw the graph** as a Mermaid diagram.
6. **Try it without the interface:** a question that needs more than one rule ("I opened my drone 10 days ago, can I still return it and is there a fee?").
7. **Look at the trace** in LangSmith: what the model received (the system prompt with the definitions), the search query it wrote, and the retriever step listing the chunks returned and their pages. It also explains how to tell a retrieval problem from a generation problem.
8. **Web chat:** Gradio, with each search shown as a collapsible note listing the query and the pages found. The examples include "I opened a 50-inch TV. Is there a restocking fee if I return it?", which needs the definitions. Each chat session appears in LangSmith's **Threads** tab.

Notebook 2 is traced with **LangSmith** (project `rag-example`), set up the same way as in the course's observability notebook: environment variables only, no change to the chatbot's code.

## Running it

1. Use an existing Supabase project (all course examples can share one) or create a free one at [supabase.com](https://supabase.com). You need its database password.
2. Add these Colab secrets (key icon in the left sidebar) and enable notebook access for each:

   | Secret | Where to find it | Used by |
   |---|---|---|
   | `OPENAI_API_KEY` | Your OpenAI account | Both notebooks |
   | `SUPABASE_URL` | Dashboard → **Connect**, `https://<project-ref>.supabase.co` | Both notebooks |
   | `SUPABASE_KEY` | **Project Settings → API Keys**, the secret key | Both notebooks |
   | `SUPABASE_DB_URI` | Dashboard → **Connect** → **Session pooler** string, with your password filled in | Notebook 1 |
   | `LANGSMITH_API_KEY` | [smith.langchain.com](https://smith.langchain.com) → **Settings → API Keys** (free) | Notebook 2 |

   Use the session pooler string, not the direct connection: the direct address is IPv6-only and Colab has no IPv6. The secret key and the DB URI give full access to your database. Never print or share them.
3. Run notebook 1. After its first step creates the `rag_example` schema, add `rag_example` under **Project Settings → Data API → Exposed schemas**, keeping the schemas already there, and click **Save** (at the bottom of that settings box; scroll down if you don't see it). SQL can't change that setting, and the REST API only serves the schemas listed there.
4. Finish notebook 1, then run notebook 2 as often as you like.

Everything lives in the `rag_example` schema. To remove the example from the project, run `drop schema rag_example cascade` and take `rag_example` out of the exposed schemas.

To open a notebook from GitHub in Colab, use the badges above, or **File → Open notebook → GitHub**, enter `ronihorowitz/rag-example`, and choose the notebook.

## Files

- `1-index-store-policy.ipynb`, `2-rag-chatbot.ipynb`: the Colab notebooks (outputs cleared).
- `data/brightloop-store-policy.pdf`: the policy document (15 pages).
- `data/brightloop-store-policy.html`: its source. To regenerate the PDF, run headless Chrome with `--headless --no-pdf-header-footer --print-to-pdf=<pdf> <html>`.
- `prompts/`: the prompts that build each notebook.
- `AGENTS.md`: guidelines for coding agents working on this repository (`CLAUDE.md` points to it).

Brightloop Electronics, its address, phone numbers and the `brightloop.example` domain are invented for teaching.
