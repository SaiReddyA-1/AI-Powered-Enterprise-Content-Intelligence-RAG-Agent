# Security

Enterprise Content Intelligence is a portfolio project designed to run locally. Documents are processed on your own machine; only the text needed to answer a question is sent to the LLM provider. The security model and its limits are stated openly below.

## Model

- **Data stays local.** Ingestion, OCR, classification, embeddings (BAAI/bge-large-en-v1.5) and the vector index (OpenSearch) all run in local containers. Nothing is uploaded except the retrieved chunks and the question sent to the LLM for the final answer.
- **Secrets in the environment only.** The Groq API key is read from `.env`, which is git-ignored. `.env.example` holds placeholders, never real keys.
- **Grounded answers.** Every answer cites the source file and page, so a user can verify it instead of trusting the model.
- **Content-hash deduplication.** Each document's SHA-256 is its id, so the same content is not ingested twice and a changed file is detected.
- **Failure isolation.** One bad file does not stop a batch; failures are recorded in the manifest with the error.

## Known limits (local demo defaults)

- **OpenSearch runs with its security plugin disabled** (`DISABLE_SECURITY_PLUGIN=true` in `docker-compose.yml`) and listens on a local port. Fine on a developer machine; a real deployment must enable the security plugin (TLS and authentication) or use a managed service such as Amazon OpenSearch Service with fine-grained access control.
- **The Streamlit UI has no login.** Anyone who can reach its port can query the documents. Keep it bound to localhost, or put it behind an authenticating proxy (for example SSO on an ALB) before sharing it.
- **Retrieved text goes to the LLM provider.** For documents that must never leave your environment, switch the generator to a model hosted inside your own cloud account (the README describes an Amazon Bedrock path).
- **No document-level access control.** Every indexed document is searchable by every user of the instance. Multi-tenant use needs per-user or per-group filters on the index.

## Reporting

Open a GitHub issue, or use GitHub's private vulnerability reporting on this repository if it is enabled. Please do not include real credentials or sensitive documents in reports.
