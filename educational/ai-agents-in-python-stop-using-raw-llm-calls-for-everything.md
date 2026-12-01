# AI Agents in Python: Stop using raw LLM calls for everything

_Build a loop-based Python agent in 20 lines without bloated frameworks._

## Scroll-stopping hooks

**Hook 1.** I spent 3 hours last night trying to get LangChain to parse a basic JSON output before realizing I could build the whole agent loop in 15 lines of raw Python.

**Hook 2.** Most developers building 'AI agents' are just writing 500 lines of boilerplate around a while loop and an API call.

**Hook 3.** Stop reaching for massive agent frameworks when a simple decision loop and a dictionary of tool functions will do the job faster.

**Hook 4.** Your first AI agent shouldn't require installing 40 sub-dependencies—it just needs an LLM, a system prompt, and a python function execution loop.

**Hook 5.** If your AI agent breaks every time a tool returns an unexpected string format, your loop is missing a proper execution pattern.

## 7 tips that actually move the needle

### Tip 1. Use pydantic for strict tool argument validation
_Why it matters:_ LLMs constantly hallucinate bad types, and pydantic catches missing fields before your code executes.

```python
from pydantic import BaseModel
class SearchArgs(BaseModel):
    query: str
```

### Tip 2. Bind native Python functions directly with google-genai or openai SDKs
_Why it matters:_ Native tool calling handles schema generation automatically without manual JSON parsing.

```python
def get_user(id: int) -> dict: return {"id": id}
client.models.generate_content(model="gemini-2.5-flash", contents=prompt, config={'tools': [get_user]})
```

### Tip 3. Implement a hard iteration cap in your control loop
_Why it matters:_ Uncapped agent loops can get stuck in infinite retry loops and drain your API credits overnight.

```
MAX_TURNS = 5
for _ in range(MAX_TURNS):
    res = run_agent_step()
    if res.done: break
```

### Tip 4. Log raw system/user message arrays using rich.inspect
_Why it matters:_ Debugging agent behavior requires seeing the exact message history sent on every single loop turn.

```python
from rich import inspect
inspect(messages, title="Current Agent Context")
```

### Tip 5. Separate the system prompt instructions from tool definitions
_Why it matters:_ Mixing runtime tools into the prompt text leads to prompt injection vulnerabilities and duplicate tool calls.

```
sys_prompt = "You are a CLI helper. Use available tools to answer requests."
```

### Tip 6. Return structured error strings from failed tool calls back to the model
_Why it matters:_ Throwing a raw Python exception crashes the loop, but returning the trace allows the agent to self-correct.

```
try:
    res = run_tool()
except Exception as e:
    return f"Tool execution failed: {str(e)}"
```

### Tip 7. Use python-dotenv to isolate workspace configuration
_Why it matters:_ It keeps your API keys out of your code and lets you swap environment configurations instantly.

```python
from dotenv import load_dotenv
import os
load_dotenv()
key = os.getenv("GEMINI_API_KEY")
```

## Step-by-step procedure

### 1. Set up your Python environment and dependencies
Create a virtual environment and install the minimal client library needed for structured tool calling.

```python
python -m venv .venv && source .venv/bin/activate
pip install google-genai pydantic python-dotenv
```

### 2. Define your local tools as standard Python functions
Write pure functions with explicit type hints and clear docstrings so the model understands their purpose.

```python
def fetch_weather(city: str) -> str:
    """Fetches current weather for a given city."""
    return f"Sunny, 24°C in {city}"
```

### 3. Initialize the API client and define the execution state
Load your API key and set up the initial message history state array.

```python
import os
from google import genai
client = genai.Client(api_key=os.getenv("GEMINI_API_KEY"))
tools = [fetch_weather]
chat = client.chats.create(model="gemini-2.5-flash", config=dict(tools=tools))
```

### 4. Build the continuous reasoning loop
Send the user message, check if the model requests a function call, execute it, and feed the response back.

```python
response = chat.send_message("What's the weather in Kolkata right now?")
for function_call in response.function_calls:
    if function_call.name == "fetch_weather":
        result = fetch_weather(**function_call.args)
        final_res = chat.send_message(result)
        print(final_res.text)
```

### 5. Verify execution and output
Run your agent script from the terminal and confirm it executes the local tool before outputting the final answer.

```
python agent.py
# Output: The current weather in Kolkata is sunny and 24°C.
```

## The mistake almost everyone makes

> ⚠️  Relying on prompt engineering to force JSON format instead of using native function calling SDKs—fix it by passing real Python functions directly into the model client tools configuration.

## X / Twitter thread (copy-paste ready)

**1/** Building your first AI agent in Python doesn't require complex frameworks—just a basic loop.

**2/** Last night I tried debugging a massive agent library for 2 hours before throwing it out and writing a 20-line raw loop.

**3/** First, define your tools as basic Python functions with proper docstrings so the model knows what they do.

**4/** Second, initialize your client SDK using native tool options instead of parsing raw JSON strings from markdown blocks.

**5/** Third, handle tool execution errors gracefully inside your loop so the agent can self-correct instead of crashing.

**6/** Check out the step-by-step code guide above to build your own lightweight Python agent today.

## LinkedIn version

I stayed up until 1 AM last night fighting with an agent framework dependency chain. All I wanted was a simple script to check a database and notify a webhook. Instead, I was deep inside stack traces for imports I never requested.

So I blew away the `.venv` folder and started from scratch using raw Python.

Turns out an AI agent isn't magic. It's just an LLM sitting inside a loop that decides when to call your local functions. Once you hand the model a tool dictionary and wrap the execution in a standard loop, everything clears up.

If you're looking to build your first agent, skip the abstraction layers. Learn how tool invocation works under the hood using native SDKs first. You'll save hours of debugging time and actually understand why your agent makes certain decisions.

Here is a simple blueprint to build your first agent in Python without the overhead.

#python #ai #softwaredevelopment #automation #coding

_Tags: python, tutorial, ai, developer_

---
*By Suman Giri — built with the CoderFact engine.*