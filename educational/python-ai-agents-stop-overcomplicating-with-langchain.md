# Python AI Agents: Stop Overcomplicating With LangChain

_You don't need a heavy framework to build an agent—just a while-loop and tool calls._

## Scroll-stopping hooks

**Hook 1.** I spent four hours debugging LangChain abstractions at midnight before realizing an AI agent is literally just a while-loop with tool calling.

**Hook 2.** Most tutorials make AI agents sound like rocket science. It is a 40-line Python script that loops until the model stops returning function calls.

**Hook 3.** Stop pip installing 500MB frameworks to build an agent that only reads your local SQLite database.

**Hook 4.** The best AI agent I wrote this month uses zero agent libraries—just raw OpenAI client calls and a Python dictionary.

**Hook 5.** If your AI agent breaks every time a minor library updates, you built on the wrong layer of abstraction.

## 7 tips that actually move the needle

### Tip 1. Bind native Python functions using pydantic for strict schema validation
_Why it matters:_ It prevents runtime crashes by validating model arguments before execution.

```python
from pydantic import BaseModel
class QueryArgs(BaseModel):
    sql: str
```

### Tip 2. Use litellm instead of official SDKs to switch models with one string change
_Why it matters:_ You avoid vendor lock-in when testing between local Ollama and hosted models.

```python
from litellm import completion
res = completion(model='ollama/llama3', messages=msgs)
```

### Tip 3. Store tool handlers directly in a dictionary lookup keyed by function name
_Why it matters:_ It kills nasty if-elif chains when routing tool calls.

```
TOOL_MAP = {'fetch_weather': fetch_weather, 'run_sql': run_sql}
res = TOOL_MAP[call.function.name](**args)
```

### Tip 4. Inject an explicit iteration limit into your execution loop
_Why it matters:_ Unchecked agents will burn your API budget if they get stuck in recursive call loops.

```
for _ in range(5):
    if not response.tool_calls: break
```

### Tip 5. Use rich.console to print real-time agent thoughts and arguments in your terminal
_Why it matters:_ Debugging agent state without visual styling at 1am is pure misery.

```python
from rich.console import Console
Console().log(f'[yellow]Calling {call.function.name}[/]')
```

### Tip 6. Pass error messages back as tool outputs instead of raising exceptions
_Why it matters:_ Letting the model see the traceback allows it to self-correct its arguments automatically.

```
except Exception as e:
    return f'Error: {str(e)}. Try a different query.'
```

### Tip 7. Log full input/output payloads with logfire for fast tracing
_Why it matters:_ It gives you instant insight into token counts and execution latency without complex setup.

```python
import logfire
logfire.configure()
logfire.instrument_openai()
```

## Step-by-step procedure

### 1. Define a plain Python tool
Write the actual function your agent will run. Keep it deterministic and type-annotated.

```python
def get_order_status(order_id: str) -> str:
    return f'Order {order_id} is shipped.'
```

### 2. Map the tool to an OpenAI-compatible schema
Provide clear JSON schemas with descriptions so the model knows when and how to call it.

```
tools = [{'type': 'function', 'function': {'name': 'get_order_status', 'description': 'Get shipping status', 'parameters': {'type': 'object', 'properties': {'order_id': {'type': 'string'}}, 'required': ['order_id']}}}]
```

### 3. Set up the message state and conversation history
Initialize an empty list that carries the user intent and stores both tool calls and outputs.

```
messages = [{'role': 'user', 'content': 'Where is order #992?'}]
```

### 4. Write the execution loop
Call the model, inspect the response, execute the requested tool, and append the tool result back into history.

```
response = client.chat.completions.create(model='gpt-4o-mini', messages=messages, tools=tools)
msg = response.choices[0].message
messages.append(msg)
if msg.tool_calls:
    for call in msg.tool_calls:
        result = get_order_status(order_id='992')
        messages.append({'role': 'tool', 'tool_call_id': call.id, 'content': result})
```

### 5. Run final inference to get the verified answer
Send the updated message history containing the tool result back to the model to generate the final human-readable string.

```python
final = client.chat.completions.create(model='gpt-4o-mini', messages=messages)
print(final.choices[0].message.content)
```

## The mistake almost everyone makes

> ⚠️  Forgetting to append the assistant's intermediate message containing `tool_calls` before appending the `tool` role message. The API will reject the request if the tool response doesn't directly follow the message requesting it.

## X / Twitter thread (copy-paste ready)

**1/** Building your first Python AI agent doesn't require complex frameworks—just a clean loop.

**2/** Wasted hours last night untangling third-party agent layers before ripping them out for raw SDK calls.

**3/** 1. Define plain Python functions and map their names directly to a dictionary for simple routing.

**4/** 2. Pass real exception strings back to the model as tool results so it can self-correct instead of crashing.

**5/** 3. Cap your while-loop at 5 iterations so a hallucinated loop doesn't drain your API credits.

**6/** Strip out the boilerplate. You'll understand your agent's execution path a whole lot better.

## LinkedIn version

It was 1:30 AM when I finally scrapped my third agent library of the night.

I just wanted an automated script for CoderFact that pulled data from our SQLite database and drafted a report. Instead, I spent two hours wading through broken abstractions, conflicting dependencies, and cryptic tracebacks. The library was doing everything except what I actually needed.

So I threw it away and wrote a simple while-loop using vanilla Python. 

Here's what an agent really is under the hood: you pass a user prompt and a list of tool signatures to an LLM. If the model responds with a tool call, you parse the arguments, execute your local Python function, and append the result back to the message history. Then you call the model again. That is the whole pattern—no custom orchestration layer required.

Building this from scratch using raw SDK calls demystifies how function calling works and makes debugging instant. When things fail, you're looking at your own clean code instead of someone else's five-layer-deep wrapper.

#python #automation #ai #softwareengineering

_Tags: python, aiagents, automation, devtools_

---
*By Suman Giri — built with the CoderFact engine.*