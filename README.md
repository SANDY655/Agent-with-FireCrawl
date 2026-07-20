# Research Agent

A small command-line research assistant that connects an Ollama chat model to Firecrawl's MCP server. It is designed to scrape websites, crawl pages, and extract web content from interactive prompts in the terminal.

## What it does

This agent:

- starts a Firecrawl MCP server over stdio using `npx firecrawl-mcp`
- loads the available Firecrawl tools through the MCP session
- wraps those tools in a LangGraph ReAct agent
- lets you chat with the agent from the terminal

The current system prompt tells the agent to use Firecrawl tools to scrape websites, crawl pages, and extract data step by step.

## What it uses

- Python 3.14+
- `uv` for running the project
- Ollama with the `llama3.2` model
- Firecrawl MCP via `npx firecrawl-mcp`
- A `FIRECRAWL_API_KEY` environment variable

Python dependencies are listed in [pyproject.toml](pyproject.toml).

## Setup

1. Install Ollama and make sure it is running locally.
2. Pull the model if you have not already:

```bash
ollama pull llama3.2
```

3. Install Node.js so `npx` is available.
4. Set your Firecrawl API key in a `.env` file at the project root:

```env
FIRECRAWL_API_KEY=your_key_here
```

5. Install the Python dependencies:

```bash
uv sync
```

## Run

Start the agent from the project root with:

```bash
uv run main.py
```

When the agent starts, it prints the available tools and opens an interactive prompt. Type your request and press Enter. Type `quit` to exit.

## Notes

- The agent only keeps the conversation in memory for the current session.
- If Firecrawl or Ollama is unavailable, the process will fail when the agent starts.
- If you change the model or tool server, update the configuration in `main.py`.
