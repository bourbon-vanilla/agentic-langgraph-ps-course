# LangGraph Agent Quick Start

This folder contains a LangGraph agent configured in `langgraph.json`.

## Start the local host

From this directory, run:

```bash
langgraph dev
```

The CLI will start a local server and print a URL (typically `http://localhost:2024`).

## UI

You can try your agent in the ui. Simply call [agentchat.vercel.app/](https://agentchat.vercel.app/). A dialog will be presented to connect to your `http://localhost:2024`. Simply confirm the default values.

Read more in the [langchain doc pages](https://docs.langchain.com/oss/python/langchain/ui).

## Required setup

1. Copy `.env.template` to `.env` and fill in the required values.
2. Make sure your Python environment has the project dependencies installed
   `uv sync`
3. In the Langfuse project settings, create an API key pair and set
   `LANGFUSE_PUBLIC_KEY` and `LANGFUSE_SECRET_KEY` in `.env`.
4. Keep `LANGFUSE_BASE_URL=http://langfuse-server:3000` when this process can
   resolve the Langfuse container on the shared Docker network.
5. Start the API from this directory:

```bash
langgraph dev --host 0.0.0.0 --port 2024
```

Every graph run, model call, and tool call is sent to the Langfuse project
associated with the configured key pair.

## Chat UI

Configure `services/chat-ui/.env` with:

```dotenv
CHAT_UI_PORT=3011
```

`NEXT_PUBLIC_API_URL` is used by the browser, so it remains `localhost` even
though the UI runs in Docker. The local `langgraph dev` server does not require
an auth scheme or LangSmith API key.

If you want to expose the API on a different host/port:

```bash
langgraph dev --host 0.0.0.0 --port 8000
```

## Notes

- The graph entrypoint is defined in `langgraph.json` and points to `src/agent.py:agent`.
- Press `Ctrl+C` in the terminal to stop the server.
