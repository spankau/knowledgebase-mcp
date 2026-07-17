# knowledgebase-mcp

## Security assessment

Assessed `https://github.com/PaulTheSecond/knowledgebase-mcp/tree/master` for critical security concerns without cloning it.

### Critical finding

- **Unauthenticated arbitrary file indexing and disclosure**
  - The target repository exposes an unauthenticated `POST /sync` endpoint that accepts attacker-controlled `repo_path` values.
  - The supplied path is resolved and recursively indexed without confinement to an approved base directory.
  - Indexed file contents are stored and later exposed through MCP `knowledge_get_chunk` retrieval, creating a path from an unauthenticated request to sensitive file disclosure.

### Evidence from the target repository

- `knowledge_mcp/main.py` wires `repo_path` from the HTTP request directly into background sync work.
- `knowledge_mcp/indexer.py` resolves and walks the provided path, reading file contents for indexing.
- `knowledge_mcp/db.py` stores chunk content verbatim.
- `knowledge_mcp/server.py` returns raw `chunk content` from the database.
- `Dockerfile` and `docker-compose.yml` expose the sync server on port `8000`.

### Recommended remediation for the target repository

- Require authentication and authorization for `/sync`.
- Reject any `repo_path` outside a strict allowed repository root such as `/repos`.
- Avoid exposing the sync trigger on `0.0.0.0` by default.
