# Course guidelines

This repository contains a RAG (retrieval-augmented generation) example for an agents course: a LangGraph chatbot that answers questions from the store policy of an invented electronics store, Brightloop Electronics. The goal is to show students a realistic RAG pipeline with every component: a real-looking PDF, loading, splitting, an embedding model, a vector store in Supabase (Postgres with pgvector), retrieval as a tool, and answers that cite their pages. Students open the notebooks in Google Colab straight from this GitHub repository.

- Keep the examples simple, clear, and focused on the mechanism being taught: load, split, embed, store, retrieve, answer.
- There are two notebooks, because real systems index once and answer many times:
  - `1-index-store-policy.ipynb` creates the vector table and search function in Supabase, then downloads the PDF, splits it, embeds the chunks and saves them.
  - `2-rag-chatbot.ipynb` connects to the same table and runs the chatbot.
- Always generate the code as Google Colab-compatible Jupyter notebooks (`.ipynb`), with all code inline and outputs cleared. Include any setup and dependency installation needed to run them in Colab. Do not add Python helper files or scripts.
- The two notebooks must agree on the embedding model (`text-embedding-3-small`), its dimension (1536), the schema (`rag_example`), the table (`policy_chunks`) and the search function (`match_policy_chunks`). Change them together.
- The policy's definitions (Section 1.2) go in the chatbot's system prompt, because other sections rely on them without repeating them.
  - Notebook 1 takes them from the PDF itself, never from a hand-written copy, and saves them as the `definitions` row of `rag_example.policy_sections`.
  - Notebook 2 loads that row into the system prompt.
  - Keep only short, always-relevant text there; everything else is retrieved.
- The Supabase project is shared by all course examples, so everything this example creates lives in its own schema, `rag_example`, never in `public`.
  - Both notebooks create the Supabase client with `ClientOptions(schema="rag_example")`.
  - The schema must be added by hand to the project's exposed schemas (Project Settings > Data API). Notebook 1 explains this and checks it.
- The setup SQL runs from notebook 1 over a direct Postgres connection (`psycopg` and the session pooler string, because Colab has no IPv6), never from the Supabase SQL editor. Keep every statement safe to re-run.
- Read secrets from Colab secrets:
  - notebook 1 needs `OPENAI_API_KEY`, `SUPABASE_URL`, `SUPABASE_KEY` and `SUPABASE_DB_URI`;
  - notebook 2 needs `OPENAI_API_KEY`, `SUPABASE_URL`, `SUPABASE_KEY` and `LANGSMITH_API_KEY`.

  Never print or commit keys or the DB URI (it contains the database password). The repository is public.
- The store, its domain (`brightloop.example`), its address and its phone numbers are invented. Keep them that way: never use a real company's name or details.
- The policy's source is `data/brightloop-store-policy.html`, printed to `data/brightloop-store-policy.pdf` with headless Chrome (`--print-to-pdf --no-pdf-header-footer`). When you edit the policy, edit the HTML, regenerate the PDF, and check that the chatbot's example questions are still answered by it.
- Show what happens at each step: the pages and chunks with their metadata, a sample embedding, the row count in Supabase, the retrieved chunks with their pages and scores, and each search as a collapsible note in the chat.
- Notebook 2 is traced with LangSmith, as in the course's observability repo:
  - Set `LANGSMITH_TRACING=true` and `LANGSMITH_PROJECT=rag-example` as environment variables, with no change to the chatbot's code.
  - The tool searches through `vector_store.as_retriever()`, so the retrieved chunks appear as their own step in the trace.
  - After a run, explain in markdown what to look for in the LangSmith UI.
  - Tracing basics only: no `@traceable`, feedback, datasets or evaluation unless asked.
- Keep the structure of the course's Gradio chatbot: an explicit `StateGraph`, an in-memory checkpointer, `gr.ChatInterface`, and `request.session_hash` as the `thread_id`.
- Draw the graph right after building it, as a Mermaid diagram: `display(Image(graph.get_graph().draw_mermaid_png()))`, with a short markdown cell before it. It is rendered by mermaid.ink, so it needs internet access.
- Launch Gradio with `demo.launch(share=False)`. In Colab, Gradio's default public share link (gradio.live) can make the launch cell hang forever without showing the app; `share=False` shows it through Colab's own connection.
- Keep `prompts/1-index-store-policy.txt` and `prompts/2-rag-chatbot.txt` in step with their notebooks: when a notebook changes, update its prompt.
- Always commit completed code changes and push them to the remote GitHub repository.
