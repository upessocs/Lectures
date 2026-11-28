# **Tutorial: Building Your First MCP Server – Understanding MCP, APIs, Tools and AI Agents**

## **1. Understanding the problem before learning MCP**

Before building an MCP server, it is important to understand why we need another communication layer when we already have REST APIs, HTTP endpoints and webhooks.

Consider a simple real-world scenario.

Suppose you have developed a Python service called **PyRunner**. It can execute Python scripts, install packages, read files and perform data processing.

Now imagine you want to connect this service to:

- ChatGPT
- Claude
- An AI agent built using LangChain
- n8n workflows
- A locally running LLM through Ollama

How would you expose PyRunner's capabilities to all these applications?

One approach is to develop REST APIs.

For example:

| API endpoint    | Function                |
| --------------- | ----------------------- |
| `POST /execute` | Execute Python code     |
| `POST /install` | Install Python packages |
| `GET /files`    | List available files    |
| `GET /status`   | Check service status    |

This works perfectly well for conventional applications. However, AI applications introduce a slightly different problem.

An AI model needs to understand:

1. What capabilities are available?
2. What does each capability do?
3. What parameters does it require?
4. When should it use a particular capability?
5. How should it interpret the result?

A REST API provides endpoints, but it does not automatically provide a standardized way for AI applications to discover and use those endpoints.

This is where MCP becomes useful.

## **2. What is MCP?**

**MCP (Model Context Protocol)** is an open protocol that standardizes communication between AI applications and external tools, resources and services.

Think of MCP as a common interface between AI applications and external capabilities.

For example:

**AI Applications**

ChatGPT · Claude · AI Agents · IDEs

**MCP Protocol**

**Tools**

Execute code

**Resources**

Read files

**Prompts**

Reusable templates

**External Services**

PyRunner · n8n · Databases · File Systems · GitHub

MCP does not replace REST APIs. Instead, it provides a standardized way for AI applications to interact with capabilities that may themselves be implemented using REST APIs, Python functions, databases or other systems.

### **2.1 API versus MCP**

Consider the following comparison.

| Feature               | REST API                           | MCP                                       |
| --------------------- | ---------------------------------- | ----------------------------------------- |
| Communication         | HTTP                               | JSON-RPC 2.0                              |
| Discover capabilities | Usually requires API documentation | Standardized discovery                    |
| Describe parameters   | OpenAPI or documentation           | Tool input schema                         |
| AI integration        | Requires integration logic         | Standardized protocol                     |
| Tool execution        | Application-specific endpoint      | Standardized tool invocation              |
| Reusability           | Depends on implementation          | Shared protocol across compatible clients |

An important distinction:

**MCP does not make an API intelligent. It makes its capabilities discoverable and accessible through a protocol designed for AI applications.**

### **2.2 Why isn't an API enough?**

Suppose you have this REST API:

```
POST /execute
Content-Type: application/json

{
  "code": "print(10 + 20)"
}
```

A conventional application already knows:

- The endpoint URL.
- The HTTP method.
- The expected JSON structure.
- How to process the response.

But an AI model does not inherently know these things.

You would need to build an integration layer that explains the API to the model, translates tool requests into HTTP calls, validates parameters and returns results.

MCP standardizes much of this integration layer.

For example, an MCP client can discover a tool called `execute_python` and its description and input schema without you writing a separate integration for every AI application.

This is particularly useful when you have multiple AI agents and multiple external services.

## **3. Three important concepts in MCP**

MCP provides three major building blocks.

### **A. Tools**

Tools represent executable operations.

Examples:

- Execute Python code.
- Send an email.
- Create a GitHub issue.
- Run an n8n workflow.
- Query a database.
- Restart a Docker container.

Tools are particularly important because they allow an AI application to perform actions.

### **B. Resources**

Resources expose data that an AI application can read.

Examples:

- A project README.
- A configuration file.
- Database records.
- Application logs.
- Documentation.

Think of resources as a standardized way to expose contextual information.

### **C. Prompts**

Prompts are reusable prompt templates exposed by an MCP server.

For example:

- Generate a Python script.
- Analyze application logs.
- Review a Docker Compose configuration.
- Generate a SQL query.

The client can discover these prompt templates and use them as part of its workflow.

| MCP component | Purpose                       | Example           |
| ------------- | ----------------------------- | ----------------- |
| Tools         | Perform actions               | Execute Python    |
| Resources     | Provide context/data          | Read `README.md`  |
| Prompts       | Provide reusable instructions | Debug Python code |

For our first implementation, we will concentrate on tools and resources.

## **4. Understanding MCP architecture**

MCP follows a client-server architecture.

**Host Application**

Example: Claude Desktop or an AI application

**MCP Client**

Manages protocol communication and tool discovery

MCP Server A

Connected

MCP Server B

Connected

**PyRunner MCP**

Python execution

**Database MCP**

Database queries

There are three important terms:

- **Host:** The AI application where the user interacts with the model.
- **Client:** The component inside the host that communicates with MCP servers.
- **Server:** The component that exposes tools, resources and prompts.

An AI host can connect to multiple MCP servers simultaneously.

### **How does a tool call actually work?**

Suppose a user asks:

"Calculate the average of 10, 20 and 30 using Python."

The sequence is:

1. The AI application receives the user's request.
2. The model determines that it needs Python execution.
3. The client has already discovered the available MCP tools.
4. The client sends a tool invocation request to the MCP server.
5. The server executes the corresponding Python function.
6. The server returns the result.
7. The model uses the result to formulate its response.

MCP does not decide independently which tool to execute. The AI model generally makes that decision, while the MCP client manages communication and the server executes the requested operation.

## **5. Practical implementation: Build an MCP server using Python**

We will build a small **Task Manager MCP Server** first.

This is simpler than executing arbitrary Python code, but demonstrates the same architecture that we can later use for PyRunner or n8n.

Our server will expose the following capabilities:

| Tool/resource   | Description                       |
| --------------- | --------------------------------- |
| `add_task`      | Add a task                        |
| `list_tasks`    | Retrieve all tasks                |
| `complete_task` | Mark a task as completed          |
| `task://all`    | Read task data as an MCP resource |

The important objective is to understand how Python functions become discoverable MCP tools.

### **Step 1. Create the project**

We will use `uv` for Python project and dependency management.

```
# Create a new Python project
uv init task-mcp-server

cd task-mcp-server

# Install the MCP SDK and development CLI
uv add "mcp[cli]"
```

The official Python SDK supports creating MCP servers and clients, along with standard transports such as STDIO and Streamable HTTP.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



Project structure:

```
task-mcp-server/
│
├── pyproject.toml
├── uv.lock
├── server.py
└── tasks.json
```

### **Step 2. Write your first MCP server**

Create `server.py`.

```
def add_task(title: str, priority: str = "normal") -> dict:    """    Add a new task to the task manager.    Args:        title: Description of the task.        priority: Task priority (low, normal, high).    """    if not title.strip():        raise ValueError("Task title cannot be empty")    if priority not in ["low", "normal", "high"]:        raise ValueError("Invalid priority")    tasks = load_tasks()    task = {        "id": len(tasks) + 1,        "title": title,        "priority": priority,        "completed": False    }    tasks.append(task)    save_tasks(tasks)    return task# TOOL 2: List all tasks.@mcp.tool()def list_tasks() -> list:    """Return all tasks from the task manager."""    return load_tasks()# TOOL 3: Complete a task.@mcp.tool()def complete_task(task_id: int) -> dict:    """Mark a task as completed using its ID."""    tasks = load_tasks()    for task in tasks:        if task["id"] == task_id:            task["completed"] = True            save_tasks(tasks)            return task    raise ValueError("Task not found")# RESOURCE: Expose task data as readable context.
```

### **Step 3. Understand what just happened**

The most important part is not the Python functions themselves. It is how we registered them.

Consider:

```
@mcp.tool()def add_task(title: str, priority: str = "normal") -> dict:    """Add a new task."""
```

The decorator `@mcp.tool()` registers this function as an MCP tool.

The SDK uses:

- Function name: `add_task`
- Docstring: Tool description
- Type hints: Parameter types
- Default values: Optional parameter information

It automatically generates the input schema that an MCP client can discover.

For example, the resulting tool description is conceptually similar to:

```
{
  "name": "add_task",
  "description": "Add a new task.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "title": {
        "type": "string"
      },
      "priority": {
        "type": "string",
        "default": "normal"
      }
    },
    "required": ["title"]
  }
}
```

You did not manually write this JSON schema. The SDK generated it from your Python function.

This is one of the major advantages of using an MCP SDK.

### **Step 4. Run and test your MCP server**

The MCP SDK provides a development tool called MCP Inspector.

Run:

```
uv run mcp dev server.py
```

It starts the development environment and provides an interface for connecting to your MCP server.

[Securing MCP Servers with Spring AI](https://images.openai.com/static-rsc-4/uHYjP9jv20cw50omgZGgepDnqNEjt1ltovLtGPyrt1jIMPpVUyZl_ezhkcbhxZo8VjLc66fPIP753sUu9Ej2r9fL_ybISOHFFT18hTSq17mFZk7HfraH5Bi6_YDaZ0AkB0j011ggymLsALBs57H5JtHzz6gHeWo8kP2VnJ8m7VI?purpose=inline)

[spring.io](https://spring.io/blog/2025/09/30/spring-ai-mcp-server-security/?utm_source=chatgpt.com)

In the Inspector:

1. Connect to your server.
2. Open the Tools section.
3. Discover `add_task`, `list_tasks` and `complete_task`.
4. Select `add_task`.
5. Supply the parameters.
6. Execute the tool.
7. Call `list_tasks` to verify the result.
8. Open Resources and read `task://all`.

You can now interact with your Python functions through the MCP protocol rather than calling them directly.

The Inspector is particularly useful because it lets you test the server independently of an AI model.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



### **Step 5. Understand STDIO versus HTTP transport**

You may have noticed this:

```
mcp.run()
```

We are using STDIO transport.

There are two important transport options to understand.

| STDIO                                   | Streamable HTTP                                   |
| --------------------------------------- | ------------------------------------------------- |
| Local process communication             | Network communication                             |
| Uses standard input/output              | Uses HTTP                                         |
| Usually launched by an MCP client       | Can run as a standalone service                   |
| Suitable for local desktop integrations | Suitable for remote and multi-client integrations |

**STDIO example:**

An AI application launches your Python MCP server as a subprocess and communicates with it using stdin/stdout.

**HTTP example:**

Your MCP server runs independently and clients connect through an endpoint such as:

```
http://localhost:8000/mcp
```

For a remote PyRunner service or a shared MCP server on your homelab, Streamable HTTP is generally more appropriate.

For development, you can use:

```
uv run mcp run server.py --transport streamable-http
```

The current SDK also provides a direct Python client for connecting to a server over HTTP.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



## **6. Connect an AI application to the MCP server**

So far, we have tested the server using Inspector. Now we need an actual AI application.

There are two ways to use our server:

1. Connect it to an existing MCP-compatible AI host.
2. Develop our own MCP client in Python.

### **Option A: Connect through an MCP-compatible host**

An MCP-compatible host can discover the tools exposed by your server and make them available to its AI model.

For a local STDIO connection, the host needs to know how to launch your server.

Conceptually, its configuration looks like:

```
{
  "mcpServers": {
    "task-manager": {
      "command": "uv",
      "args": [
        "--directory",
        "/absolute/path/task-mcp-server",
        "run",
        "server.py"
      ]
    }
  }
}
```

The exact configuration location depends on the AI application.

Once configured, the model can receive requests such as:

- Add a task to prepare the Django lab.
- Show all pending tasks.
- Mark task 2 as completed.

The model decides which tool to invoke and supplies its arguments.

### **Option B: Develop your own MCP client**

This is useful when developing your own AI agent or integrating MCP into an existing application.

The Python SDK also provides a client implementation.

Conceptually, a client performs three operations:

```
# 1. Connect to an MCP server# 2. Discover available tools# 3. Invoke a selected toolimport asynciofrom mcp import Clientasync def main():    # Connect to the running Streamable HTTP server.    async with Client("http://localhost:8000/mcp") as client:        # Discover the available tools.        tools = await client.list_tools()        for tool in tools:            print(tool.name, tool.description)        # Invoke a tool with its arguments.        result = await client.call_tool(            "add_task",            {                "title": "Prepare MCP tutorial",                "priority": "high"            }        )        print(result.structured_content)asyncio.run(main())
```

This example assumes that the server is running using Streamable HTTP.

Notice that the client does not need to know the internal implementation of `add_task`. It only needs the discovered tool name and its input schema.

This is the key abstraction MCP provides.

## **7. Real-world use case: Integrating MCP with n8n**

Now let's move beyond the Task Manager example.

Suppose you have an n8n instance running on your server. You have already created workflows for:

- Sending emails.
- Collecting student assignments.
- Generating reports.
- Processing uploaded files.
- Running scheduled tasks.
- Interacting with databases.

Traditionally, an AI application would need individual API integrations or custom tool definitions for these operations.

MCP offers another integration approach.

[Integrating MCP Server & MCP Client through an AI Agent in n8n | by Snazal singh | Medium](https://images.openai.com/static-rsc-4/v6ee2HUdRfd3iO4GA1wYpxtw0kr8D4D41DMrqgjjnUo_OVH60Wgd1aSrm9-8J-_xkjx5IPi8smuzxSA2AsARHAPb-Ze92UllqCXFHh0ToEhptbyhRfbNwJfEex1VapF7WKbNeEwXrqbcW7mrjPWZ2-aw0JlYXifR4IhVSIdScUc?purpose=inline)

[medium.com](https://medium.com/%40TechSnazAI/integrating-mcp-server-mcp-client-through-an-ai-agent-in-n8n-f4dabcdcb1ec?utm_source=chatgpt.com)

n8n provides two particularly relevant nodes:

**1. MCP Server Trigger**

This exposes selected n8n workflows as tools that an external MCP client can discover and invoke.

**2. MCP Client Tool**

This allows an n8n AI Agent to connect to an external MCP server and use its tools.

[image](https://www.google.com/s2/favicons?domain=https://docs.n8n.io\&sz=32)

n8n Docs+1

### **Scenario A: Expose n8n workflows to an AI application**

Consider this workflow:

**MCP Server Trigger**

Expose selected workflows

**Send Email**

Email workflow

**Generate Report**

Report workflow

**Collect Assignment**

Assignment workflow

**Database Query**

Database workflow

An external AI application connects to the MCP endpoint.

It discovers the available workflow tools and can invoke them based on user instructions.

For example:

"Generate the pending student assignment report and email it to me."

The AI model can decide to:

1. Invoke the report-generation tool.
2. Obtain the report.
3. Invoke the email tool.
4. Explain the result to the user.

The actual workflow execution remains within n8n.

### **Scenario B: Use an external MCP server inside n8n**

The direction can also be reversed.

Suppose you have created a Python MCP server that exposes PyRunner functionality.

You can connect n8n to that server using its MCP Client Tool node.

**n8n AI Agent**

**MCP Client Tool**

Connects to external MCP server

**PyRunner MCP Server**

Python execution

Package information

This architecture is useful because n8n does not need to understand the internal Python implementation of PyRunner.

It only needs to communicate through MCP.

Official n8n documentation: [n8n built-in nodes and MCP integration](https://docs.n8n.io/workflows/sharing/?utm_source=chatgpt.com).

## **8. How would we convert PyRunner into an MCP server?**

This is where MCP becomes particularly interesting for your own application development.

Imagine PyRunner already exposes these REST APIs:

```
POST /api/execute
POST /api/packages/install
GET  /api/packages
GET  /api/executions/{id}
```

You do not need to rewrite PyRunner.

Instead, build a separate MCP server that acts as an adapter.

**AI Application**

ChatGPT / Claude / Custom Agent

**PyRunner MCP Adapter**

Discovery · Schemas · Tool invocation

**PyRunner REST API**

Existing backend implementation

**Python Execution Environment**

Scripts · Packages · Files · Results

For example, an MCP tool can simply call an existing REST endpoint:

```
import httpxfrom mcp.server import MCPServermcp = MCPServer("PyRunner")@mcp.tool()async def execute_python(code: str) -> dict:    """    Execute Python code using the PyRunner service.    """    # Forward the request to the existing backend API.    async with httpx.AsyncClient(timeout=60) as client:        response = await client.post(            "http://localhost:8000/api/execute",            json={"code": code}        )        response.raise_for_status()        return response.json()if __name__ == "__main__":    mcp.run()
```

Install the HTTP dependency:

```
uv add httpx
```

The MCP adapter is not executing Python itself. It delegates execution to the existing PyRunner backend.

This separation is useful:

- PyRunner remains responsible for execution.
- MCP is responsible for exposing capabilities to AI clients.
- AI applications are responsible for interpreting user requests and selecting tools.

**Important:** Arbitrary Python execution is potentially dangerous. A production PyRunner should use isolated execution environments, resource limits, authentication, timeouts, filesystem restrictions and appropriate user approval. Do not expose an unrestricted execution endpoint to an untrusted AI client.

## **9. MCP security: Things to consider before deployment**

MCP provides a standardized interface, but it does not automatically make the exposed services secure.

Consider these risks:

| Risk                         | Recommended control                           |
| ---------------------------- | --------------------------------------------- |
| Unauthorized tool invocation | Authentication and authorization              |
| Arbitrary code execution     | Sandboxing and resource limits                |
| Accidental file deletion     | Restricted filesystem access                  |
| Sensitive database access    | Read/write permissions and scoped credentials |
| Destructive operations       | User confirmation                             |
| Excessive tool execution     | Timeouts and rate limits                      |

Also remember:

- Do not expose secrets in tool descriptions or resource contents.
- Validate every tool parameter on the server.
- Do not assume that an AI model will always select the correct tool.
- Treat tool results and external data as untrusted input.
- Give each MCP server only the permissions it needs.

MCP is a communication protocol, not a security boundary.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://openai.github.io\&sz=32)

OpenAI Agents SDK+1



## **10. When should you use MCP instead of REST APIs?**

MCP is not necessarily a replacement for REST.

Use REST APIs when:

- You are developing a conventional frontend/backend application.
- You have fixed application-to-application integrations.
- You need predictable business operations.
- You control both the API consumer and provider.

Use MCP when:

- You want AI applications to discover available capabilities.
- Multiple AI agents need access to the same services.
- You want a standard interface for tools and contextual data.
- You are building an ecosystem of reusable AI integrations.

A practical architecture can use both:

**Applications and AI Agents**

**REST API**

Web applications and services

**MCP Server**

AI tool discovery and invocation

**Common Backend Services**

Python · Database · Docker · n8n · PyRunner

This is often the most practical architecture for an existing application.

## **11. Practical exercises**

After completing the tutorial, try these exercises in sequence.

**Exercise 1: Extend the Task Manager**

- Add a `delete_task` tool.
- Add a `search_task` tool.
- Add a resource for completed tasks.
- Add a prompt called `summarize_tasks`.

**Exercise 2: Build a Calculator MCP server**

Expose the following tools:

- `add`
- `subtract`
- `multiply`
- `divide`

Connect it to an MCP-compatible AI application and ask it to solve mathematical problems.

**Exercise 3: Build a PyRunner MCP adapter**

Expose:

- `execute_python`
- `list_installed_packages`
- `get_execution_status`

Use a REST API backend rather than implementing execution directly inside MCP.

**Exercise 4: Integrate MCP with n8n**

Create an n8n workflow that:

1. Receives a student assignment request.
2. Processes the uploaded assignment.
3. Generates a report.
4. Exposes the workflow as an MCP tool.
5. Allows an AI application to invoke it.

**Exercise 5: Build an MCP client**

Write a Python application that:

1. Connects to your MCP server.
2. Lists available tools.
3. Displays tool descriptions and parameters.
4. Accepts tool arguments.
5. Invokes the selected tool.
6. Displays the result.

This will help distinguish between an MCP server and an MCP client.

## **12. Suggested learning sequence**

1. **Understand APIs and HTTP**

   Understand endpoints, HTTP methods, JSON, request/response and webhooks.
2. **Understand AI tool calling**

   Learn how an LLM selects a function, generates arguments and interprets results.
3. **Build an MCP server**

   Implement tools, resources and prompts using Python.
4. **Explore MCP Inspector**

   Test discovery, schemas, tool invocation and resource reading.
5. **Build an MCP client**

   Connect to servers and invoke tools programmatically.
6. **Explore transports**

   Understand STDIO versus Streamable HTTP.
7. **Integrate with n8n and PyRunner**

   Expose existing functionality without rewriting the backend.

## **Official learning resources**

1. [MCP Architecture – Official Documentation](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/docs/2026-07-28/learn/architecture.mdx?utm_source=chatgpt.com): Understand hosts, clients, servers and protocol architecture.
2. [Official Python SDK (v2)](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/index.md?utm_source=chatgpt.com): Build MCP servers and clients.
3. [Python SDK – First Steps](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/get-started/first-steps.md?utm_source=chatgpt.com): Learn tools, resources and prompts.
4. [Python SDK – GitHub Repository](https://github.com/modelcontextprotocol/python-sdk?utm_source=chatgpt.com): Examples and implementation.
5. [n8n Documentation](https://docs.n8n.io/workflows/sharing/?utm_source=chatgpt.com): Explore MCP Server Trigger and MCP Client Tool.

Version note: This tutorial follows the Python MCP SDK v2 documentation available in November 2026. The SDK package version and the negotiated MCP protocol version are different things. If following older v1 tutorials, check their imports and server APIs before combining examples.

**The central concept to remember:** REST APIs expose application functionality. MCP provides a standardized way for AI applications to discover, understand and invoke that functionality. An MCP server is essentially an adapter that makes your existing services accessible through this common protocol.
