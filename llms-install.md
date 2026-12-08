# Installing the SimpleCold MCP server (instructions for AI agents)

SimpleCold is a hosted remote MCP server. There is nothing to clone, build or run locally.

1. Ask the user for a SimpleCold API key. They create one at https://simplecold.com/dashboard/api-keys. A test key starting with `sc_test_` returns free sandbox results; a live key starts with `sc_live_` and uses one credit per address.
2. Add this server to the client's MCP settings:
   - URL: `https://simplecold.com/api/v1/mcp`
   - Transport: Streamable HTTP
   - Header: `Authorization: Bearer <API key>`
3. For clients that only support stdio servers, use the bridge instead:
   `npx -y mcp-remote https://simplecold.com/api/v1/mcp --header "Authorization:Bearer <API key>"`
4. Check the connection by calling `get_credit_balance`. It should return the number of credits available.

Tools: `verify_email`, `verify_emails` (up to 50), `start_list_verification` (CSV URL or up to 10,000 addresses), `get_list_status`, `get_list_results`, `get_credit_balance`.
