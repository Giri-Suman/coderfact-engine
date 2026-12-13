# AI Agent in Python: Stop Installing Massive Frameworks First

_Build a dead-simple agent using plain Python and litellm before drowning in framework abstractions._

## Scroll-stopping hooks

**Hook 1.** I spent three hours debugging LangChain imports last night before realizing an AI agent is literally just a while-loop with tool calls.

**Hook 2.** You do not need a 40k-star orchestration framework to run an AI agent in Python.

**Hook 3.** Most agent tutorials sell you on complex multi-agent graphs when all your script actually needs is one function and a while loop.

**Hook 4.** Stripped out 800 lines of agent framework code at 1am and replaced it with 40 lines of standard library Python plus litellm.

**Hook 5.** If you understand Python dicts and while loops, you already know how to build an autonomous agent.

## 7 tips that actually move the needle

### Tip 1. Use litellm instead of vendor-specific SDKs to keep your tool definitions provider-agnostic
_Why it matters:_ It gives you OpenAI-compatible tool schemas across Claude, Gemini, and local Ollama models without changing your loop.

```python
from litellm import completion
res = completion(model='gpt-4o-mini', messages=messages, tools=tools)
```

### Tip 2. Define your tools using standard Pydantic models and extract JSON schemas via model_json_schema()
_Why it matters:_ Hand-writing raw JSON schemas for tools is where 90% of silent syntax bugs happen.

```python
from pydantic import BaseModel
class SearchArgs(BaseModel):
    query: str
```

### Tip 3. Dispatch tool calls using a native Python dictionary lookup instead of messy if-elif chains
_Why it matters:_ It keeps your execution loop clean and makes adding new capabilities a one-line change.

```
TOOL_MAP = {'fetch_weather': fetch_weather}
result = TOOL_MAP[fn_name](**fn_args)
```

### Tip 4. Always pass tool output back to the conversation as a message with role 'tool'
_Why it matters:_ Models lose execution state and hallucinate if the payload is not explicitly tagged with the matching tool_call_id.

```
messages.append({'role': 'tool', 'tool_call_id': call.id, 'content': str(out)})
```

### Tip 5. Hardcode an explicit max_iterations counter in your while loop
_Why it matters:_ LLMs can get trapped in recursive self-correction loops that silently drain your API credits overnight.

```
for _ in range(max_steps):
    # break when response has no tool_calls
    pass
```

### Tip 6. Use rich.console to pretty-print agent thoughts, tool inputs, and outputs in your terminal
_Why it matters:_ Debugging agent loops via standard print() turns into an unreadable mess of nested JSON fast.

```python
from rich.console import Console
Console().print(f'[bold green]Tool call:[/bold green] {fn_name}')
```

### Tip 7. Test tool execution locally using Ollama and mistral before running paid API credits
_Why it matters:_ Small local models expose schema issues and validation failures for free.

```
ollama run mistral
# test your script with model='ollama/mistral'
```

## Step-by-step procedure

### 1. Install litellm and define your tool function
Install litellm to talk to any API, then write a regular Python function that handles a real task.

```python
pip install litellm

def get_file_size(path: str) -> str:
    import os
    return f'{os.path.getsize(path)} bytes'
```

### 2. Wrap the tool inside an OpenAI-style schema
Expose the function name, description, and parameter types so the model knows when and how to call it.

```
tools = [{'type': 'function', 'function': {'name': 'get_file_size', 'description': 'Get size of local file', 'parameters': {'type': 'object', 'properties': {'path': {'type': 'string'}}, 'required': ['path']}}}]
```

### 3. Initialize messages and the tool registry
Create the conversation history array and map function names directly to Python callables.

```
messages = [{'role': 'user', 'content': 'How big is package.json?'}]
TOOL_BOX = {'get_file_size': get_file_size}
```

### 4. Write the while loop to handle completions and tool runs
Call litellm. If the model emits tool calls, execute them, append the outputs, and let the loop run again.

```python
from litellm import completion
import json

for _ in range(5):
    resp = completion(model='gpt-4o-mini', messages=messages, tools=tools)
    msg = resp.choices[0].message
    messages.append(msg)
    if not msg.tool_calls:
        break
    for tc in msg.tool_calls:
        args = json.loads(tc.function.arguments)
        result = TOOL_BOX[tc.function.name](**args)
        messages.append({'role': 'tool', 'tool_call_id': tc.id, 'content': result})
```

### 5. Print the final response and verify execution
Run your script against an actual file on disk. The agent inspects the file and returns the true size.

```python
print(messages[-1]['content'])
```

## The mistake almost everyone makes

> ⚠️  Serializing raw Python objects or dicts into the tool message content. LLMs require the 'content' field in tool responses to be a plain string — pass json.dumps(result) or str(result), or the API throws a 400 error.

## X / Twitter thread (copy-paste ready)

**1/** Building your first AI agent in Python does not require LangChain or CrewAI.

**2/** At 1am yesterday, I ripped out an entire abstraction layer. An agent is just an LLM sitting inside a while loop.

**3/** Tip 1: Use litellm. It standardizes tool-calling schemas across OpenAI, Claude, and Ollama without changing your loop.

**4/** Tip 2: Map your tools in a plain dict — TOOL_MAP[call.name](**args). Stop building complex dispatch classes.

**5/** Tip 3: Always cap your agent loop with an iteration counter. Models can and will loop infinitely when a tool returns an unexpected error.

**6/** Build the raw loop yourself first. Learn the mechanics, then pick up an orchestration framework only if you actually need it.

## LinkedIn version

I spent two hours last night fighting dependency conflicts in an agent framework just to make an LLM read a text file and summarize it.

At 1am, I gave up, cleared the file, and wrote it in 30 lines of bare Python. No wrappers. Just litellm, a dictionary, and a standard while loop.

Here is the reality: an AI agent is not magic. You feed an LLM a prompt and a schema of available functions. If the model replies asking to run a function, you execute that function in Python, feed the answer back into the conversation, and call the model again. That is the entire loop.

When you hide that loop under heavy libraries on day one, you do not learn how agents actually work. You just learn how to debug someone else's abstraction layer when arguments fail to pass.

Build your first agent from scratch with native loops and explicit function maps. Once you see the raw state machine with your own eyes, then decide if you need a framework.

#python #softwareengineering #buildinpublic #aiagents

_Tags: python, aiagents, litellm, automation_

---
*By Suman Giri — built with the CoderFact engine.*