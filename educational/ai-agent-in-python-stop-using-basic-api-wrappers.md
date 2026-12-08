# AI Agent in Python: Stop using basic API wrappers

_Spent till 1am figuring out why my agent kept looping. Here is the actual boilerplate that works._

## Scroll-stopping hooks

**Hook 1.** Most Python AI agents are just bloated while-loops that burn API credits when your LLM gets confused.

**Hook 2.** I spent three hours last night fixing an agent that gave itself an infinite tool-calling loop over a missing JSON key.

**Hook 3.** Stop using massive frameworks to build a simple Python agent — you only need 40 lines of pure standard library and `openai`.

**Hook 4.** Building an AI agent isn't about giving an LLM access to your database. It is about catching its stupid assumptions before they execute.

**Hook 5.** Your first Python agent shouldn't be autonomous. Give it a hard execution limit or watch your API bill hit three figures overnight.

## 7 tips that actually move the needle

### Tip 1. Use pydantic-ai or strict function schemas instead of freeform string parsing
_Why it matters:_ LLMs hallucinate trailing commas and key names if you rely on raw prompt output.

```python
from pydantic import BaseModel
class Action(BaseModel):
    tool_name: str; query: str
```

### Tip 2. Enforce a max_iterations counter inside your main loop
_Why it matters:_ Without a hard stop, an off-rail LLM will call the same failing function forever.

```
for _ in range(5):
    res = run_agent(msg)
    if res.done: break
```

### Tip 3. Log raw LLM tool calls using standard python `logging`
_Why it matters:_ You cannot debug agent context drift by staring at the final string response.

```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

### Tip 4. Pass structured tool outputs directly back as `tool` role messages
_Why it matters:_ Appending raw execution text to the user prompt corrupts the conversation schema.

```
messages.append({"role": "tool", "tool_call_id": call.id, "content": result})
```

### Tip 5. Wrap custom local tool functions with `tenacity` retries
_Why it matters:_ Network hiccups during a tool execution cause the agent to assume the tool fails logically.

```python
from tenacity import retry, stop_after_attempt
@retry(stop=stop_after_attempt(3))
def fetch_db(): pass
```

### Tip 6. Keep system instructions scoped to tool definitions only
_Why it matters:_ Overloading system prompts with persona rules makes the model ignore schema parameters.

```
SYSTEM = "You only output valid tool calls. Do not chat."
```

### Tip 7. Use `rich` for terminal step printing while developing locally
_Why it matters:_ You need visual distinction between model thought, tool call, and system output.

```python
from rich import print
print(f"[bold blue]Tool Called:[/bold blue] {tool_name}")
```

## Step-by-step procedure

### 1. Define exact Python functions with type hints
Create the local functions your agent will run. Type hints are non-negotiable here because they generate your tool specs.

```python
def search_coderfact_db(query: str) -> str:
    return f"Found 3 records for {query}"
```

### 2. Map functions to OpenAI tool definitions
Format your tool metadata so the API understands parameter requirements explicitly.

```
tools = [{
    "type": "function",
    "function": {
        "name": "search_coderfact_db",
        "description": "Search internal tech articles",
        "parameters": {
            "type": "object",
            "properties": {"query": {"type": "string"}},
            "required": ["query"]
        }
    }
}]
```

### 3. Set up the control loop with state tracking
Maintain an array of system, user, and assistant messages to preserve conversation memory across iterations.

```
messages = [{"role": "user", "content": "Find articles on Python agents"}]
```

### 4. Process model tool calls conditionally
Check if `response.choices[0].message.tool_calls` exists. If yes, map the tool name to your local Python execution map.

```
if msg.tool_calls:
    for call in msg.tool_calls:
        res = search_coderfact_db(call.function.arguments)
        messages.append({"role": "tool", "tool_call_id": call.id, "content": res})
```

### 5. Execute second pass for final user summary
Send the updated message history back to the model so it can process the tool execution payload into plain text.

```
final_resp = client.chat.completions.create(model="gpt-4o-mini", messages=messages)
```

### 6. Verify execution in your terminal
Run your script. Confirm the agent called the function, grabbed the data, and printed the expected terminal response without spinning endlessly.

```
python agent.py
```

## The mistake almost everyone makes

> ⚠️  Passing raw JSON string arguments from the API directly into Python functions without parsing. Fix it by passing `json.loads(tool_call.function.arguments)` into your target function.

## X / Twitter thread (copy-paste ready)

**1/** Most custom AI agents in Python fail because of unhandled function call loops. Here is the architecture that fixes it.

**2/** Last night at 1am I was staring at a script that burned through 50k tokens calling the same broken database search over and over.

**3/** 1. Stop using string parsing. Use structural schema definitions via Pydantic or native tool call schemas.

**4/** 2. Add a hard stop count. A simple `for _ in range(5)` loop prevents your script from running forever on bad outputs.

**5/** 3. Append execution results using the official `tool` message role instead of shoving raw output into user system messages.

**6/** Keep it simple: 40 lines of clean Python beats a massive, black-box agent framework every time.

## LinkedIn version

It was 1am in Kolkata, and my terminal was spamming the exact same API error every 400 milliseconds. My quick 'simple Python agent' had lost its mind in a function execution loop and was actively burning API credits.

The culprit wasn't complex. I had built a standard loop that asked the model for an action, ran the function, and passed the output back. But when the function returned an empty array, the LLM panicked and called the same tool again — with the exact same arguments.

Most tutorials show you abstract framework code that hides this execution logic. They make agent creation look like magic, but under the hood, it's just state management and control flow. If you don't handle state boundaries cleanly, things break fast.

You don't need a heavy framework to build a working agent. You need raw standard library Python, explicit tool mapping, strict parameter definitions, and a loop that knows when to give up.

Once I added explicit iteration limits and corrected how the tool results were appended to the message history, the script stabilized immediately. Building tools for CoderFact taught me this quick lesson: explicit control loops always beat magic abstractions.

python
ai
automation
backend

_Tags: python, aiagents, openai, automation_

---
*By Suman Giri — built with the CoderFact engine.*