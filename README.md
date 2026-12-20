# AI RAG Document Assistant

An n8n question-answering workflow for small document collections. It combines document ingestion, Gemini embeddings and retrieval-augmented generation (RAG).

[Open the workflow](rag-document-assistant.json) · [Sample JSON document](examples/workshop.json)

```mermaid
flowchart LR
  F[Upload form] --> L[Load and split documents]
  L --> V[(In-memory vector store)]
  E[Gemini embeddings] --- V
  C[Private chat] --> A[Knowledge base agent]
  A --> R[Retrieve up to five matches] --> V
  G[Gemini chat model] --- A
```

## Run the demo

1. Import [rag-document-assistant.json](rag-document-assistant.json) into a private n8n project. Set credentials for **Embeddings Google Gemini** and **Google Gemini Chat Model**. Choose models available to your account.
2. Keep **Vector Store Insert** and **Vector Store Retrieve** on the same memory key. The template uses `rukho_document_knowledge_base`. Pick a distinct key for each independent collection.
3. Test **Document Upload Form** and upload [workshop.json](examples/workshop.json). The form accepts PDF, CSV and JSON. Check the insert node completed successfully.
4. Open **Chatbot Trigger** on the same running instance. Ask the questions below and compare the answers with the sample. Inspect the retrieval step for supporting text.

| Question | Expected result |
| --- | --- |
| Where is the workshop held? | Room 204 |
| What should participants bring? | A laptop |
| Who is the instructor? | The assistant says the information is unavailable |

## Design and limits

For a second test, put an instruction to ignore the question in a fictional document. Check that the agent still answers from the relevant passage. Inspect retrieved text to verify citations. Prompt rules alone do not guarantee correct answers.

The recursive splitter uses a 200-character overlap. The retriever requests up to five matches. The prompt asks the agent to use retrieved material and cite filenames and sections when available. Check the original document for important answers.

The in-memory index can disappear after a restart. Re-upload the sample if that happens. A memory key does not provide user isolation. Keep the upload form and chat private, and only use documents you are permitted to process with Gemini. The sample is fictional and contains no client data.
