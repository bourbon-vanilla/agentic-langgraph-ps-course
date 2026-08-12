# Implementation Plan: MkDocs Material AI-Assistant Integration (oauth2-proxy & SSE Streaming)

This document provides a chronological, step-by-step implementation guide for integrating a LangChain/LangGraph-based AI assistant into an existing **Material for MkDocs** site protected by **Microsoft Entra ID** via **Traefik** and **oauth2-proxy**. It leverages native Material CSS variables and icons to support automatic light/dark mode syncing.

---

## Architecture & Theme Integration Overview

* **Frontend:** MkDocs utilizing the `material` theme. The assistant dynamically inherits theme palettes and switches effortlessly during dark mode toggles.
* **Icons:** Replaces textual indicators with native Material SVG symbols (e.g., `md-icon`).
* **Backend:** LangChain / LangGraph API running on FastAPI behind an independent Traefik instance.
* **Authentication:** Seamless SSO through the `X-Auth-Request-Email` header injected by `oauth2-proxy`.
* **Communication:** Cross-Origin Resource Sharing (CORS) via HTTP POST with Server-Sent Events (SSE) streaming.

---

## Phase 1: Backend Implementation (FastAPI & LangChain)

*Goal: Build a streaming-compatible API that handles CORS requests and reads identity metadata forwarded by oauth2-proxy.*

### Final Backend Implementation (`main.py`):

```python
from fastapi import FastAPI, Header, HTTPException, status
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import StreamingResponse
from typing import Optional
import asyncio
import json

app = FastAPI()

# Configure your specific MkDocs origin
ALLOWED_ORIGINS = [
    "https://your-docs-domain.com",
    "http://localhost:8000" # For local development
]

app.add_middleware(
    CORSMiddleware,
    allow_origins=ALLOWED_ORIGINS,
    allow_credentials=True, # Critical for session-based cross-origin communication
    allow_methods=["GET", "POST", "OPTIONS"],
    allow_headers=["*"],
)

async def langgraph_stream_generator(user_message: str, thread_key: str):
    try:
        # --- PLACE YOUR LANGCHAIN / LANGGRAPH LOGIC HERE ---
        # config = {"configurable": {"thread_id": thread_key}}
        # async for chunk in graph.astream({"messages": [("user", user_message)]}, config):
        #     if "messages" in chunk:
        #         content = chunk["messages"][-1].content
        #         yield f"data: {json.dumps({'text': content})}\\n\\n"
        
        # Simulated stream for infrastructure validation:
        simulated_reply = f"Streaming response for thread validation ({thread_key}): "
        for word in simulated_reply.split(" "):
            yield f"data: {json.dumps({'text': word + ' '})}\\n\\n"
            await asyncio.sleep(0.15)
            
    except Exception as e:
        yield f"data: {json.dumps({'error': str(e)})}\\n\\n"

@app.post("/chat/stream")
async def chat_stream_endpoint(
    payload: dict,
    x_auth_request_email: Optional[str] = Header(None)
):
    if not x_auth_request_email:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED, 
            detail="Unauthorized: Identity context missing from authentication proxy."
        )

    user_message = payload.get("message")
    thread_id = payload.get("thread_id")
    
    # Session isolation
    secured_thread_key = f"{x_auth_request_email}_{thread_id}"

    return StreamingResponse(
        langgraph_stream_generator(user_message, secured_thread_key),
        media_type="text/event-stream"
    )
```

---

## Phase 2: Traefik Proxy Tweaks (Agent Infrastructure)

1. **Disable Response Buffering:**
   Ensure Traefik or any underlying network compression layer does not buffer responses on your agent infrastructure.
2. **Isolate CORS Responsibilities:**
   Let FastAPI handle the CORS preflight requests completely. Ensure no competing CORS rules are enabled in Traefik's middlewares for the agent app.

---

## Phase 3: Material for MkDocs Frontend Integration

*Goal: Render a floating UI container adhering cleanly to Material design elements.*

### Final Frontend Script (`docs/js/assistant.js`):

```javascript
document.addEventListener("DOMContentLoaded", function () {
    // Dynamic UI Construction using native MkDocs Material Styling Classes
    const widget = document.createElement("div");
    widget.id = "ai-assistant-widget";
    widget.innerHTML = `
        <button id="ai-assistant-toggle" class="md-button md-button--primary chat-btn">
            <span class="md-icon">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M20 2H4c-1.1 0-2 .9-2 2v18l4-4h14c1.1 0 2-.9 2-2V4c0-1.1-.9-2-2-2m0 14H5.2L4 17.2V4h16z"/></svg>
            </span>
            Ask AI
        </button>
        <div id="ai-assistant-window" class="chat-window hidden md-typeset">
            <div class="chat-header">
                <h3>Docs AI Assistant</h3>
                <button id="ai-assistant-close" title="Close">
                    <span class="md-icon">
                        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M19 6.41 17.59 5 12 10.59 6.41 5 5 6.41 10.59 12 5 17.59 6.41 19 12 13.41 17.59 19 19 17.59 13.41 12z"/></svg>
                    </span>
                </button>
            </div>
            <div id="chat-history" class="chat-history"></div>
            <div class="chat-input-area">
                <input type="text" id="chat-input" class="md-input" placeholder="Type your question...">
                <button id="chat-send" class="md-button md-button--primary">Send</button>
            </div>
        </div>
    `;
    document.body.appendChild(widget);

    const toggleBtn = document.getElementById("ai-assistant-toggle");
    const closeBtn = document.getElementById("ai-assistant-close");
    const chatWindow = document.getElementById("ai-assistant-window");
    const sendBtn = document.getElementById("chat-send");
    const chatInput = document.getElementById("chat-input");
    const chatHistory = document.getElementById("chat-history");

    toggleBtn.addEventListener("click", () => chatWindow.classList.toggle("hidden"));
    closeBtn.addEventListener("click", () => chatWindow.classList.add("hidden"));

    async function sendMessage() {
        const text = chatInput.value.trim();
        if (!text) return;

        appendMessage("User", text);
        chatInput.value = "";

        const assistantMessageElement = createAssistantPlaceholder();

        try {
            const AGENT_API_URL = "https://your-agent-backend-domain.com/chat/stream";

            const response = await fetch(AGENT_API_URL, {
                method: "POST",
                headers: { "Content-Type": "application/json" },
                credentials: "include", 
                body: JSON.stringify({ 
                    message: text,
                    thread_id: getOrCreateThreadId()
                })
            });

            if (!response.ok) throw new Error("Unauthorized or Network Error");

            const reader = response.body.getReader();
            const decoder = new TextDecoder("utf-8");
            let buffer = "";

            while (true) {
                const { value, done } = await reader.read();
                if (done) break;

                buffer += decoder.decode(value, { stream: true });
                const lines = buffer.split("\\n");
                buffer = lines.pop(); 

                for (const line of lines) {
                    const cleanedLine = line.trim();
                    if (!cleanedLine.startsWith("data: ")) continue;

                    try {
                        const parsed = JSON.parse(cleanedLine.substring(6));
                        if (parsed.text) {
                            assistantMessageElement.innerHTML += parsed.text;
                            chatHistory.scrollTop = chatHistory.scrollHeight;
                        } else if (parsed.error) {
                            assistantMessageElement.innerHTML += `<br>⚠️ Error: ${parsed.error}`;
                        }
                    } catch (e) {
                        console.error("Chunk parsing error", e);
                    }
                }
            }
        } catch (error) {
            assistantMessageElement.innerText = "Connection failed. Please ensure you are logged in.";
        }
    }

    function getOrCreateThreadId() {
        let threadId = sessionStorage.getItem("chat_thread_id");
        if (!threadId) {
            threadId = crypto.randomUUID();
            sessionStorage.setItem("chat_thread_id", threadId);
        }
        return threadId;
    }

    function appendMessage(sender, text) {
        const msg = document.createElement("div");
        msg.className = `message ${sender.toLowerCase()}`;
        msg.innerHTML = `<strong>${sender}:</strong> <span>${text}</span>`;
        chatHistory.appendChild(msg);
        chatHistory.scrollTop = chatHistory.scrollHeight;
    }

    function createAssistantPlaceholder() {
        const msg = document.createElement("div");
        msg.className = "message assistant";
        msg.innerHTML = `<strong>Assistant:</strong> <span class="stream-payload"></span>`;
        chatHistory.appendChild(msg);
        chatHistory.scrollTop = chatHistory.scrollHeight;
        return msg.querySelector(".stream-payload");
    }

    sendBtn.addEventListener("click", sendMessage);
    chatInput.addEventListener("keypress", (e) => { if (e.key === "Enter") sendMessage(); });
});
```

### Final Native CSS Theme Integration (`docs/css/assistant.css`):

```css
/* Container Placement */
#ai-assistant-widget {
    position: fixed;
    bottom: 24px;
    right: 24px;
    z-index: 100;
}

/* Floating Action Button Integration */
.chat-btn {
    border-radius: 24px !important;
    padding: 10px 20px !important;
    display: inline-flex;
    align-items: center;
    gap: 8px;
    box-shadow: var(--md-shadow-z2);
}
.chat-btn .md-icon svg {
    fill: currentColor;
    width: 20px;
    height: 20px;
}

/* Chat Window - Fully Integrated with Material CSS Variables */
.chat-window {
    position: fixed;
    bottom: 85px;
    right: 24px;
    width: 360px;
    height: 520px;
    background: var(--md-default-bg-color); /* Matches Light/Dark state background */
    border-radius: 8px;
    box-shadow: var(--md-shadow-z3);
    display: flex;
    flex-direction: column;
    overflow: hidden;
    border: 1px solid var(--md-default-fg-color--lightest);
    transition: opacity 0.15s ease-in-out;
}
.chat-window.hidden { display: none; }

/* Header utilizes primary brand palette colors */
.chat-header {
    background: var(--md-primary-fg-color);
    color: var(--md-primary-bg-color);
    padding: 12px 16px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}
.chat-header h3 { 
    margin: 0 !important; 
    font-size: 16px !important; 
    color: var(--md-primary-bg-color) !important; 
    font-weight: 700;
}
#ai-assistant-close { 
    background: none; 
    border: none; 
    color: var(--md-primary-bg-color); 
    cursor: pointer; 
    padding: 0;
}
#ai-assistant-close .md-icon svg { fill: currentColor; width: 20px; height: 20px; }

/* Chat Space Variables Sync */
.chat-history {
    flex: 1;
    padding: 16px;
    overflow-y: auto;
    background: var(--md-code-bg-color); /* Soft background contrasting main text layout */
    color: var(--md-default-fg-color);
}
.message { 
    margin-bottom: 14px; 
    font-size: 14px; 
    line-height: 1.6; 
}
.message strong { color: var(--md-default-fg-color--light); }
.message.user span { color: var(--md-accent-fg-color); font-weight: 500; }

/* Footer and Inputs Sync */
.chat-input-area { 
    display: flex; 
    gap: 8px;
    border-top: 1px solid var(--md-default-fg-color--lightest); 
    padding: 12px; 
    background: var(--md-default-bg-color); 
}
#chat-input { 
    flex: 1; 
    margin-top: 0 !important;
    background: var(--md-default-bg-color);
    color: var(--md-default-fg-color);
}
#chat-send { margin: 0 !important; height: 100%; }
```

### MkDocs Configuration Configuration (`mkdocs.yml`):

```yaml
site_name: Corporate Documentation
theme:
  name: material # Crucial for referencing CSS variable overrides

extra_css:
  - css/assistant.css

extra_javascript:
  - js/assistant.js
```

---

## Phase 4: Verification & Live Testing

1. **Verify Dark Mode Support:** Switch the documentation theme from Light to Dark mode using the toggle in the top-right header. Verify that the assistant window background, border, input field, and font instantly invert their color states natively.
2. **Preflight Testing:** Check the browser console to confirm the cross-origin options request completes via HTTP status `200 OK`.
3. **Validate Session Cleanup:** Verify that duplicating or refreshing the documentation tab preserves the message string, while completely closing and reopening the tab initialises a brand-new clean state.
"""

print(f"Total length: {len(plan_content)} characters")
