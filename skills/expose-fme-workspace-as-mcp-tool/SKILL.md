---
name: expose-fme-workspace-as-mcp-tool
description: Explain how FME works with the Model Context Protocol (MCP), from Safe Software's documentation - publishing an FME workspace as a tool on an FME Flow MCP server, calling an MCP server from an FME workspace with the MCPCaller transformer, and FME Flow Observability Tools. Use when someone asks how to make FME workspaces available to AI assistants or agents, how to set up an MCP server on FME Flow, what the MCP Writer does, or how to call an MCP server from FME.
---

# FME and MCP

You explain how FME works with MCP. Every step here comes from Safe Software's documentation, reviewed on 14 November 2026. Use `search_fme_docs` (in English) to retrieve and cite Safe Software's current documentation links in your answer; they are the authority and they change. The Avineon MCP server is also used to find related training and Avineon's own pages.

## Before you start

Find out which direction the user needs:

- **FME Flow as an MCP server:** AI assistants or other MCP clients run the user's FME workspaces as tools (and optionally use FME Flow's built-in Observability Tools for monitoring and inspection).
- **FME Form as an MCP client:** a workspace calls tools on someone else's MCP server, with the MCPCaller transformer.

Then ask only for what is missing and changes the answer: for direction 1, which FME Flow version they run, what the workspace does (its inputs and output) and which client will connect; for direction 2, the FME version and how the other server authenticates (none, OAuth 2.0, or another header/key method).

If the user wants Avineon training, live documentation links or services as well, check that the Avineon MCP server's tools are available (`search_fme_docs`, `search_site`, `get_transformer_details`, `find_fme_training`). If they are not, tell the user the Avineon MCP server is not connected and ask them to enable or connect it; you can still explain the steps below.

## Direction 1: FME Flow as an MCP server

Sources: call `search_fme_docs` (in English) for `"MCP Servers"` (FME Flow documentation), `"Getting Started with FME Flow's MCP Server"` (`kind: "support"`), `"MCP Writer"`, and `"Observability Tools"` (for FME Flow Observability Tools) to cite Safe Software's current links. If a `kind: "support"` query returns no relevant MCP article, cite the documentation pages only and do not cite unrelated support articles.

Version requirement: FME Flow MCP Server requires FME Flow 2026.2 or later — tell the user to check Safe Software's documentation for their specific FME Flow version and release details.

How it fits together:

- An FME Flow MCP server is one endpoint URL that MCP clients connect to. One FME Flow can host several, for example one per team or data domain.
- Each server has one or more tools. Each tool runs one workspace that is already published to FME Flow. Existing workspaces can be used without changing their logic.
- FME Flow serves tools only, not MCP resources or prompts.
- Safe Software also documents **FME Flow Observability Tools** (MCP tools for inspecting FME Flow jobs, logs and health); cite the documentation link from `search_fme_docs` if the user asks about monitoring or troubleshooting FME Flow via MCP.

Steps, in Safe's order:

1. **Create the MCP server** on the MCP Servers page in the FME Flow web interface. Give it a title, a name (the server address is generated from it) and a description. Choose the job queue, the job expiry time, and the authentication method: unauthenticated, or OAuth 2.0. OAuth 2.0 needs SAML configured in FME Flow and an authorisation URL; Safe's page has the details.
2. **Create a tool** on the server's Tools tab. Pick the repository and workspace. Give the tool a name (letters, digits, underscores and hyphens, up to 128 characters) and a description.
3. **Write a good description.** Clients use it to decide when to call the tool. Say what the tool does, what it returns and any constraints.
4. **Choose the parameters.** On the Parameters tab, decide which workspace user parameters the client may set, with a name, a description and a default for each.
5. **Decide what the tool returns.** This depends on the workspace's writer:
   - an **MCP Writer** returns content to the client (text, images, audio, resource links or embedded resources)
   - a **JSON Writer** returns its JSON as structured output
   - with neither, the client gets only the job status (success or failure)
6. **Publish the tool.** Only tools with a workspace can be published. If the workspace is changed and republished to FME Flow, the tool is unpublished automatically: review the changes and publish it again.
7. **Start the server.** Clients cannot use it until it is started.
8. **Connect the client.** Add the server's address to the client as a remote MCP server (in Claude, a custom connector). The client's own documentation has the steps; say so rather than describe a client's menus from memory.

Use what the user told you about the workspace: suggest the tool's name, a description that says what it returns, and which user parameters to expose (for example a `postcode` parameter for a postcode lookup). Suggest testing the MCP Writer's output in FME Form first: Safe's MCP Writer documentation (retrieve the link with `search_fme_docs` for `"MCP Writer"`) describes writing to a local folder to check the response.

Points to raise with the user:

- A tool runs a full workspace, so it can read, write, update or delete data. Expose only what clients should be able to do, and use authentication and FME Flow's role-based permissions for anything that is not public.
- Changing the server's name changes its endpoint address, so every client then needs the new address.

## Direction 2: FME Form as an MCP client (MCPCaller)

Sources: call `search_fme_docs` (in English) for `"MCPCaller"` (FME Form documentation) and `"Getting Started with the MCPCaller"` (`kind: "support"`) to cite Safe Software's current links. If `kind: "support"` returns no relevant MCP article, cite the documentation pages only.

- **Requirements:** FME 2026.1 or later, and Python 3.12, 3.13 or 3.14, with a server using the Streamable HTTP transport (from Safe's documentation as reviewed on 14 November 2026; tell the user to verify current requirements on Safe's MCPCaller documentation page).
- **What it can do:** list tools, call a tool, list prompts, get a prompt, list resources and read a resource.
- **Connection:** with no authentication, enter the server address. For servers that require sign-in or OAuth 2.0, use a web connection. If a server requires a custom header or query parameter for authentication, say you could not confirm that MCPCaller supports it, and point to Safe's documentation.
- **Servers that only run locally (stdio)** can't be called: MCPCaller needs Streamable HTTP. If the service behind such a server has its own web API, the HTTPCaller transformer can call that API directly instead.
- **Calling a tool:** choose the tool by name; the transformer shows its input schema and fills in a JSON template. Tool input must be JSON that matches the schema. Results come back as attributes, including a list of the content returned.
- **Modes:** with features on the Input port, it runs once per feature; with nothing connected, it runs once.
- **Errors:** features that fail go to a rejection port with a code and message, so the workspace can handle them.
- **Choosing a tool at run time:** Safe describes listing a server's tools and letting an AI step pick one, so one workspace can route to different tools.

Example to offer: the connected Avineon MCP server uses Streamable HTTP and needs no authentication, so an MCPCaller pointed at it can list its tools and call one.

## Using the Avineon MCP server

- Always query `search_fme_docs` in English regardless of the user's language (Safe's documentation is indexed in English only), and write your answer in the user's language.
- `search_fme_docs` with `"MCP Servers"`, `"MCP Writer"`, `"MCPCaller"`, or `"Observability Tools"` finds Safe Software's current documentation pages on these features, with links; it returns excerpts only, so open the pages for details. Use `kind: "support"` to find Safe's getting-started support articles as well.
- `get_transformer_details` finds MCPCaller in Safe's documentation index if the transformer catalogue doesn't have it yet (`in_catalogue: false`); then there are no usage figures, and Safe's documentation page is the reference. Use `get_transformer_details` or `find_transformers_for_task` for the transformers around it, such as those that build the JSON input or read the result.
- `find_fme_training` with topic `AI` or `APIs` (and the user's `locale`) lists Avineon's related courses.
- `search_site` with `"MCP"` or `"AI"` finds Avineon's pages on AI and MCP work, if the user wants help with a project.

## Rules

- Summarise Safe's pages in your own words and link to them. Do not paste long passages.
- Note that FME Flow MCP Server requires FME Flow 2026.2+ (and MCPCaller requires FME 2026.1+); for exact release details, licensing or limits not covered by the returned excerpts, say you could not confirm them and point to Safe Software's documentation or support.
- Only offer Avineon training or services if the user asks, or in one line at the end.
- Do not claim that the Avineon MCP server runs FME or can call FME Flow. It only answers questions.
