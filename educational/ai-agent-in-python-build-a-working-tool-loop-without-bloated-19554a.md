# AI agent in Python: Build a working tool loop without bloated frameworks

_Stop wrestling with massive agent abstractions. Built a zero-dependency loop in 30 lines last night._

## Scroll-stopping hooks

**Hook 1.** LangChain spent 40 minutes throwing schema errors at 1am, so I deleted it and wrote an agent loop in 30 lines of raw Python.

**Hook 2.** Most people don't need a massive framework to build an AI agent—they just need a while loop, a tool dictionary, and the OpenAI API.

**Hook 3.** I wasted hours debugging hidden prompt templates before realizing a Python agent is literally just LLM function calling inside an execution loop.

**Hook 4.** Stop over-engineering your first AI agent. If your code requires 5 abstraction layers just to search a database, you're doing it wrong.

**Hook 5.** Built a working Python agent last night that actually executes local system tools without hallucinatory garbage. Here is the bare-bones pattern.

## 7 tips that actually move the needle

### Tip 1. Use explicit JSON schemas via pydantic for tool definitions instead of raw dicts
_Why it matters:_ It prevents model schema mismatches before the API payload even leaves your machine.

```
class SearchInput(BaseModel):
    query: str = Field(description='Search query string')
```

### Tip 2. Map function strings directly to Python callables using a dispatch dictionary
_Why it matters:_ Eliminates messy nested `if/elif` blocks when the model requests a tool execution.

```
TOOL_MAP = {'get_weather': get_weather, 'run_query': run_query}
```

### Tip 3. Set `max_turns` in your while loop to prevent runaway API billing cycles
_Why it matters:_ An unconstrained agent loop will happily exhaust your API credits if it gets stuck.

```
while turns < 5 and response.choices[0].finish_reason == 'tool_calls':
```

### Tip 4. Append tool results directly to the `messages` list with `role: 'tool'`
_Why it matters:_ The API requires the exact `tool_call_id` in context to resolve the pending call.

```
messages.append({'role': 'tool', 'tool_call_id': call.id, 'content': str(result)})
```

### Tip 5. Use `instructor` or standard `openai` SDK instead of heavy agent orchestration frameworks
_Why it matters:_ Fewer abstraction layers mean far easier debugging when the LLM produces bad output.

```
pip install openai pydantic
```

### Tip 6. Log raw system prompts and model responses to a local `.log` file using `rich` or standard logging
_Why it matters:_ You can't fix agent loops without inspecting the exact turn-by-turn context array.

```python
import logging; logging.basicConfig(level=logging.INFO)
```

### Tip 7. Inject explicit failure instructions into the system prompt for tool errors
_Why it matters:_ Tells the model to stop repeating the exact same broken tool parameters when a function raises an exception.

```
system = 'If a tool returns an error, modify your inputs instead of re-trying the exact same call.'
```

## Step-by-step procedure

### 1. Step 1: Install the native OpenAI client
Keep dependencies lightweight so you can actually trace what your code is doing.

```python
pip install openai pydantic
```

### 2. Step 2: Define your executable Python functions and schemas
Write standard Python functions and define their schema so the LLM knows how to call them.

```python
def get_system_time() -> str:
    from datetime import datetime
    return datetime.now().strftime('%Y-%m-%d %H:%M:%S')
```

### 3. Step 3: Register tools in a lookup table
Create a simple dictionary mapping string names to real Python functions.

```
tools = [{'type': 'function', 'function': {'name': 'get_system_time', 'description': 'Returns current time'}}]
tool_map = {'get_system_time': get_system_time}
```

### 4. Step 4: Build the execution loop
Send messages to the model, check for function calls, execute them locally, and append responses back into conversation history.

```
messages = [{'role': 'user', 'content': 'What time is it right now?'}]
response = client.chat.completions.create(model='gpt-4o-mini', messages=messages, tools=tools)
```

### 5. Step 5: Process tool calls and return output
Iterate through requested tool calls, fire local functions, feed outputs back to the model, and print final text response.

```python
for call in response.choices[0].message.tool_calls:
    res = tool_map[call.function.name]()
    messages.append(response.choices[0].message)
    messages.append({'role': 'tool', 'tool_call_id': call.id, 'content': res})
final = client.chat.completions.create(model='gpt-4o-mini', messages=messages)
print(final.choices[0].message.content)
```

### 6. Step 6: Run and verify the agent output
Execute your script—it should inspect the time tool, execute it locally, and return the correct time without guessing.

```
python agent.py
```

## The mistake almost everyone makes

> ⚠️  Forgetting to append the original model message containing `tool_calls` back to the `messages` array before appending the `tool` result message—the OpenAI API will reject the request with a 400 validation error if the call sequence isn't matched.

## X / Twitter thread (copy-paste ready)

**1/** Building your first AI agent doesn't require learning a 50k-star framework. You can write the core loop in raw Python under 5 minutes.

**2/** Most agent frameworks wrap function calling in so many layers that basic debugging becomes a nightmare at 1am.

**3/** 1/ First, define your actual Python functions locally and list them in a dictionary map so you can run them by string name.

**4/** 2/ Define the JSON tool schemas and pass them directly to the native `openai` client tools parameter.

**5/** 3/ Run a standard `while` loop that checks if the model response contains `tool_calls`. If it does, run the function and append the result.

**6/** No black magic—just a loop, a dispatch map, and function calls. Build it raw first so you actually understand what your stack is doing.

## LinkedIn version

It was 1am last night, and I was staring at a massive, unreadable stack trace coming from deep inside an agent framework. All I wanted was a script that checked local database records and sent a summary email.

After 45 minutes of fighting internal prompt abstractions, I deleted the package, opened a fresh script, and built the loop manually.

Turns out, a functional AI agent in Python is just three core pieces: an LLM API call, a dispatch dictionary mapping string names to real Python functions, and a simple execution loop.

When the model decides it needs external data, it returns a tool call request. Your code catches it, executes your local function, appends the output back into the message array, and asks the model to finalize its answer. That's it.

Before pulling in heavy agent libraries that hide prompt history and bloat dependency trees, try building the raw tool loop yourself with standard Python and the official SDK. You'll actually be able to trace errors when things break.

python ai softwareengineering webdevelopment automation

_Tags: python, aiagents, automation, backend_

---
*By Suman Giri — built with the CoderFact engine.*