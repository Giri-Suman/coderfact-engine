# AI Agents in Python: Stop using raw API calls for multi-step tasks

_How to wire up a simple while loop, tool binding, and JSON parsing without getting lost in framework abstraction._

## Scroll-stopping hooks

**Hook 1.** Spent until 2 AM trying to get a simple Python script to use a search API dynamically. Turns out you don't need LangChain—just a basic while loop and tool definitions.

**Hook 2.** Most 'AI agent' tutorials hide the actual logic behind 5 layers of library abstractions. Here is what an agent loop actually looks like in 20 lines of vanilla Python.

**Hook 3.** If your LLM call breaks the moment it needs to check real-time data, you don't need a bigger model. You need tool calling.

**Hook 4.** I was building an automation workflow for CoderFact last night and realized 90% of agent frameworks are just bloated wrappers around JSON schemas.

**Hook 5.** Stop prompt engineering your way around stale training data. Give your Python script a tool map and let the model execute it.

## 7 tips that actually move the needle

### Tip 1. Use pydantic to define your tool arguments instead of manual dict validation
_Why it matters:_ It forces the LLM to return strictly typed inputs that pass right into your Python functions.

```python
from pydantic import BaseModel
class SearchQuery(BaseModel):
    query: str
```

### Tip 2. Bind tools natively using the official `openai` or `anthropic` SDKs
_Why it matters:_ Native tool calling handles JSON schema conversion automatically without third-party dependencies.

```
client.chat.completions.create(
    model='gpt-4o-mini', messages=msgs, tools=my_tools
)
```

### Tip 3. Implement an explicit execution loop with a hard max-iteration limit
_Why it matters:_ Without a hard ceiling, a confused model will loop endlessly and drain your API credits.

```
for _ in range(5):
    response = call_llm(messages)
    if not response.tool_calls: break
```

### Tip 4. Return tool execution output back to the model as a `tool` role message
_Why it matters:_ The model needs to see the result of the function it just called to formulate its next answer.

```
messages.append({"role": "tool", "tool_call_id": call.id, "content": str(result)})
```

### Tip 5. Use duckduckgo_search for zero-auth web access during local dev
_Why it matters:_ It lets you test live search capabilities without setting up Google API keys or billing.

```python
from duckduckgo_search import DDGS
results = DDGS().text('python news', max_results=2)
```

### Tip 6. Log raw system messages and tool payloads to console using `rich`
_Why it matters:_ Agent loops are invisible by default; inspectable logs save hours of debugging invisible LLM hallucination.

```python
from rich import print
print('[bold blue]Tool Call:[/bold blue]', tool_call.function.name)
```

### Tip 7. Set temperature to 0.0 when agents execute deterministic functions
_Why it matters:_ You want strict schema adherence and consistent tool arguments, not creative formatting.

```
client.chat.completions.create(model='gpt-4o-mini', temperature=0.0, ...)
```

## Step-by-step procedure

### 1. Step 1: Define your execution functions
Write regular Python functions that perform your tasks, like searching the web or calculating numbers.

```python
def get_weather(location: str) -> str:
    return f'22°C and clear in {location}'
```

### 2. Step 2: Declare the JSON schema for your tools
Map your Python function signatures into the JSON format expected by the model's tool calling API.

```
tools = [{
    'type': 'function',
    'function': {
        'name': 'get_weather',
        'description': 'Get current weather for a location',
        'parameters': {
            'type': 'object',
            'properties': {'location': {'type': 'string'}},
            'required': ['location']
        }
    }
}]
```

### 3. Step 3: Build the main conversation state
Initialize your messages array with a clear system prompt defining what the agent can do.

```
messages = [{'role': 'system', 'content': 'You are a helpful assistant. Use tools when needed.'},
{'role': 'user', 'content': 'What is the weather in Kolkata right now?'}]
```

### 4. Step 4: Create the execution loop
Call the LLM API, check if it wants to invoke a tool, execute the Python function if requested, and feed the result back.

```
response = client.chat.completions.create(model='gpt-4o-mini', messages=messages, tools=tools)
msg = response.choices[0].message
if msg.tool_calls:
    messages.append(msg)
    # handle function dispatch here
```

### 5. Step 5: Process the tool response and complete
Pass the function execution payload back to the model so it can render the final user response.

```
tool_result = get_weather('Kolkata')
messages.append({'role': 'tool', 'tool_call_id': msg.tool_calls[0].id, 'content': tool_result})
final_res = client.chat.completions.create(model='gpt-4o-mini', messages=messages)
```

### 6. Step 6: Run and print the final output
Print `final_res.choices[0].message.content` to verify the model synthesized the external data correctly.

```python
print(final_res.choices[0].message.content)
```

## The mistake almost everyone makes

> ⚠️  Appending tool output as a generic 'user' message instead of using the designated 'tool' message role with a matching `tool_call_id`. The API will reject the request or cause the model to forget context. Always match the `tool_call_id` strictly.

## X / Twitter thread (copy-paste ready)

**1/** Most 'build an AI agent' tutorials overcomplicate things with massive frameworks.

**2/** Last night at 1am while hacking on a tool for CoderFact, I stripped away the fluff. An agent is literally just an API loop + tool definitions.

**3/** 1/ Define your standard Python function and construct its JSON tool schema.

**4/** 2/ Send your message array to the model along with the tool schema array.

**5/** 3/ If `message.tool_calls` exists, execute your Python code, push the result back into `messages` with role='tool', and call the model again.

**6/** That is it. No complex framework layers needed to start. Keep it simple and debuggable.

## LinkedIn version

It was 1 AM last night, and I was getting annoyed. I wanted to build a straightforward automation script for CoderFact that fetches dynamic site metadata and parses it with an LLM.

Every tutorial I pulled up pointed to bloated agent frameworks with massive dependency graphs and buried stack traces. I didn't want 15 imported packages—I just wanted a script that could check an API when it needed to.

So I went back to basics. An 'AI Agent' isn't magic. It's an infinite while loop, a message list, and a dispatch map that executes local Python code when the LLM emits a tool payload.

Once you wire up native tool calling directly through the standard SDK, everything clicks. You define your function, pass its JSON schema to the prompt, run the local function when called, and hand the string result back to the model.

Stop overengineering your automation stack before you even hit production. Start with a 30-line script, master the message passing lifecycle, and only add frameworks when your state tree actually demands it.

#python #ai #automation #webdevelopment #softwareengineering

_Tags: python, aiagents, automation, llm_

---
*By Suman Giri — built with the CoderFact engine.*