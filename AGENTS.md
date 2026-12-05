# AGENTS.md

Postman collection for the Adavori platform API, kept in step with https://adavori.com/llms.txt.

- Requests read `{{base_url}}` and `{{api_key}}` from the selected environment.
- Test against the sandbox environment; production environments stay in Postman, not in
  this repository.
- Model calls and the payments-ops MCP server go through the internal gateway at
  https://ops-ai.adavori.com (OpenAI-compatible `/v1`, MCP at `/mcp`). Its keys come from the ops
  team.
